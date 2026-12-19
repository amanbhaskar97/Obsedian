# Running balance check: compare each successful debit with the last running balance of the same card

  

## Context

`RunningBalance` belongs to a card (CardID). One card belongs to exactly one wallet; a wallet can have many cards. For every successful debit we compare its amount with the **last running balance of the same card**.

  

The engine already groups a wallet's rows by card ([engine.py:328-339](backend/lbms/anomaly/engine.py#L328-L339)), which is correct given card → wallet is 1:1. Two things still don't match the requirement:

- rows with an empty CardID are lumped into one `None` "card" and compared with each other;

- when the buffer has no earlier row for the card, the balance is **derived** (own balance + amount) or a MISSING_BALANCE validation is written, instead of reading the real last balance.

  

Decisions confirmed with the user:

1. "Last row" = latest earlier row of the same CardID that has a RunningBalance (any status / type), unchanged.

2. Chain mismatch (`prev − amount ≠ own balance`) stays a data-validation record (INCONSISTENT_BALANCE), unchanged.

3. Empty CardID → **ignored** (not compared, no alert, no record).

4. No earlier row in the buffer → **look up the card's last balance in the source table**; if none there either → **ignored**.

  

## Changes

  

### 1. Empty CardID – ignored

- [engine.py:328-330](backend/lbms/anomaly/engine.py#L328-L330): only add rows with a non-empty `card_id` to `cards` (so card-less rows are never a "previous" row).

- [detectors.py `check_balance`](backend/lbms/anomaly/detectors.py#L130): right after the `balance_eligible` check, `if not t.card_id: return BalanceCheck(None, None, False)`.

- Engine counts these in `det["balance_skipped_no_card"]` (run log only).

  

### 2. No earlier row in the buffer → source lookup, else ignore

- `backend/lbms/source/queries.py`: new `last_card_balance(wallet_id, card_id, before, since)` using the same slim columns as `anomaly_window`:

  ```sql

  SELECT ... FROM <table> t<date_hint>

  WHERE t.TransactionDate >= %s AND t.TransactionDate < %s

    AND t.WalletID = %s AND t.CardID = %s AND t.RunningBalance IS NOT NULL

  ORDER BY t.TransactionDate DESC, t.TransactionID DESC LIMIT 1

  ```

  The `since` bound keeps it on the indexed TransactionDate range. `since = before − ANOMALY_BALANCE_LOOKBACK_DAYS` (new setting in `backend/lbms/config.py`, default 30).

- `backend/lbms/source/repository.py`: `last_card_balance(...)` wrapping `_fetch` (gets the existing retry handling).

- Engine `_detect_chunk`: for a pending eligible debit whose card has no buffered row with a balance earlier than it, call the source lookup (cached per card for the batch). Convert the row with `from_source(row, self.biz_date)` and pass it as `check_balance(t, card_rows, s, source_prev=...)` (replaces the unused `_unused` arg). `check_balance` stays pure.

- `check_balance` logic when there is no buffered `prev`:

  - `source_prev` given → used as `prev`. The same rules as today then apply: chain verified → VERIFIED_CHAIN; debit has no own balance → PREVIOUS_TRANSACTION; mismatch → INCONSISTENT_BALANCE. Add `"previous_from_source": True` to `details` and "(read from the source table)" to the explanation.

  - no `source_prev` → `BalanceCheck(None, None, False)`: ignored.

  - Remove the DERIVED_FROM_OWN_BALANCE branch and the MISSING_BALANCE validation from new runs. The enum values stay in DB / UI for old records.

- Same-timestamp (AMBIGUOUS_ORDER) handling is unchanged.

- Run log counters: `balance_source_lookups`, `balance_skipped_no_previous`.

  

### 3. Negative running balance check (new)

Rule: a card's RunningBalance must never be below 0. Decisions confirmed with the user:

- applies to **every row, any status** (credits, debits, failed, reversals) that has a RunningBalance < 0;

- raised as the **same alert type** (INSUFFICIENT_RUNNING_BALANCE) with an extra flag, not a new type;

- the **same skip rules** apply: empty CardID → ignored; no earlier balance for the card (buffer, then source) → ignored;

- severity is **always CRITICAL**.

  

Implementation:

- `detectors.py`: new pure function `check_negative(t, prev) -> bool`: `t.card_id and prev is not None and t.running_balance is not None and t.running_balance < 0`.

- `check_balance` returns one combined finding per transaction (the alert key is per transaction, so one alert per row):

  - eligible debit with a shortfall **and** a negative balance → one alert with both: `details.insufficient = True`, `details.negative_balance = True`; severity CRITICAL; the reason text has both sentences.

  - eligible debit with a shortfall only → as today (`details.negative_balance = False`).

  - any row with a negative balance only (including a debit whose chain didn't verify, a credit, a failed row or a reversal) → alert with `details.negative_balance = True`, `details.insufficient = False`, severity CRITICAL, metric `NEGATIVE_RUNNING_BALANCE`, observed = the negative balance, reason "The card's running balance after this transaction is ₹-X; a running balance cannot be negative. Previous balance ₹Y from transaction …".

  - An INCONSISTENT_BALANCE / AMBIGUOUS_ORDER validation record is still written as today. If that row is also negative, the negative alert is raised as well (it needs only the row's own balance plus the existence of an earlier one).

- `engine.py` `_detect_chunk`: the loop now evaluates every pending row with a non-empty CardID when `BALANCE` is enabled. Rows that are not `balance_eligible` run only the negative check. The same per-card source lookup (step 2) is used to establish "an earlier balance exists". New counter `det["negative_balance"]`.

- `alerts.py` `_balance_columns` ([alerts.py:172](backend/lbms/anomaly/alerts.py#L172)): handle a missing `shortfall` / `expected_balance_after` (negative-only alerts) by storing NULL. `actual_balance_after` holds the negative balance.

- Settings: add the boolean `check_negative_balance` (default true) to `_CONFIG_SCHEMA[BALANCE]` in [settings.py:29](backend/lbms/anomaly/settings.py#L29), so an admin can switch the negative check off without disabling the whole check.

- Frontend:

  - label/help in [runningBalance.ts:8-13](frontend/src/lib/runningBalance.ts#L8-L13) becomes "Insufficient or negative running balance" / "A successful debit was larger than the card's previous balance, or the card's running balance went below zero."

  - [RunningBalanceDrawer.tsx](frontend/src/components/RunningBalanceDrawer.tsx#L379): show a "Negative balance" badge and hide the shortfall row when `details.negative_balance` is true and `details.insufficient` is false.

  - add `negative_balance?` / `insufficient?` to the details type in [types.ts](frontend/src/api/types.ts#L688).

  - add the `check_negative_balance` toggle to the settings tab ([RunningBalance.tsx:578](frontend/src/pages/RunningBalance.tsx#L578)).

  

### 4. Docs

- Update the `check_balance` docstring and the README Running Balance line: "compared with the last running balance of the same card (from the buffer, else the source table); debits with no CardID or no earlier balance are ignored".

  

## Files

- `backend/lbms/anomaly/detectors.py`

- `backend/lbms/anomaly/engine.py`

- `backend/lbms/source/queries.py`, `backend/lbms/source/repository.py`

- `backend/lbms/config.py` (ANOMALY_BALANCE_LOOKBACK_DAYS)

- `backend/lbms/anomaly/alerts.py`, `backend/lbms/anomaly/settings.py`

- `frontend/src/lib/runningBalance.ts`, `frontend/src/components/RunningBalanceDrawer.tsx`, `frontend/src/api/types.ts`, `frontend/src/pages/RunningBalance.tsx`

- `README.md`

  

No migration needed: `anomaly_type` is a VARCHAR and the new flags live in the alert's `details` JSON.

  

## Verification

- Add `backend/tests/test_check_balance.py` (pure function, no DB). Cases:

  - two cards in one wallet: each debit uses its own card's last balance;

  - empty CardID → ignored;

  - no buffered row + `source_prev` chain OK and debit > balance → alert with `previous_from_source`;

  - `source_prev` mismatch → INCONSISTENT_BALANCE;

  - no earlier row anywhere → ignored;

  - debit equal to the balance → no alert;

  - credit / failed row with a negative balance and an earlier balance → CRITICAL alert, `negative_balance=True`, `insufficient=False`;

  - debit with a shortfall and a negative balance → one alert with both flags;

  - negative balance but empty CardID or no earlier balance → ignored;

  - `check_negative_balance=false` → no negative-only alerts.

- On the replica, run `EXPLAIN` on `last_card_balance` to confirm it uses the TransactionDate index.

- Trigger a RECONCILE run and check `running_balance_run.details.detection` (evaluated, source lookups, skipped counts). Spot-check alerts in `/lbms/runningbalance`: the previous transaction should be the latest earlier row of the same CardID.