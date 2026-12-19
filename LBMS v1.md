# LBMS — End-to-End Data Flow, Traced from Code

*Prepared 12 Nov 2026 from the current code in `f:\Limit_Breach_Monitoring_System` (`backend/lbms`, `backend/migrations`, `frontend/src`). The live state was read with read-only queries: the local `lbms` MySQL session was set to `READ ONLY`, and Redis was read with GET/SCAN/INFO only. Nothing was modified.*

**Labels used throughout**

| Label | Meaning |
|---|---|
| **IMPLEMENTED** | Verified in the current code |
| **PARTIAL** | Some of it exists; the complete behaviour is missing |
| **NOT IMPLEMENTED** | No implementation found |
| **AUDIT** | A finding from the 30 Oct audit (F-xx); its current status is given |
| **DECISION** | Cannot be settled without your business decision |
| **NEW** | A risk found during this trace that the audit did not list |

References use the form `file:line → function → logic`. All paths are relative to `backend/lbms/` unless they start with `backend/` or `frontend/`.

> **Two facts that change your examples before anything else**
> 1. **There is no `SUCCESS` status.** Only `Status = 'COMPLETED'` counts. `QUALIFYING_STATUSES` is not set in `.env`, so the default `("COMPLETED",)` applies (`config.py:259`). A row with Status `SUCCESS` is excluded from every rule. In the examples below, read "SUCCESS" as `COMPLETED`.
> 2. **The live Rule Book is not the seeded one.** Rule 8 (*Minimum KYC – daily debit*) is **deleted**, so **no Minimum-KYC daily debit limit is monitored**. Rule 2 (*Add Money daily – Completed KYC*, ₹50,000) is **inactive**. Rule 17 was raised to ₹50,000. User-created rule 31 flags any single transaction of ₹1,00,000 or more. The full list is in §8.1.

---

## 1. Executive overview

LBMS **does not copy transactions**. Every hour it reads the source `Transaction` table **one business day at a time**. Each read is a single SQL `GROUP BY WalletID` query that computes, per wallet, the count, sum, largest amount and highest balance of the rows each rule group qualifies. These per-wallet **day aggregates** are stored in MySQL (`limit_day_aggregate`), replacing whatever was there for that day ("recompute and replace"). Rule results are computed from these aggregates:

- **DAILY** = that day's sum.
- **MONTHLY** = the sum of the month's days.
- **SINGLE_TRANSACTION** = the month's largest single amount.
- **AT_A_TIME** = the month's highest post-transaction balance.

Each result is compared with the rule's limit using `>` or `>=`. A result over the limit opens a **breach** record in MySQL. **A breach stays OPEN until a person resolves it**; the engine never closes one. After each successful run, MySQL is copied into a **Redis read model**, and the portal reads its pages from there. Redis is a copy; **MySQL is the source of truth for everything LBMS derives**, and the source replica is the source of truth for the transactions themselves.

LBMS is **monitoring-only**. Source sessions are read-only (`source/repository.py:1`). No code path writes to the source, blocks a transaction or changes one (`engine/evaluate.py:3-4`).

---

## 2. Architecture

```mermaid
flowchart LR
  subgraph SRC["Source replica (MySQL, READ ONLY)"]
    T[("omnicard_workspace.Transaction\n~116M rows")]
    C[("Customer_view\nWalletID → KycStatus")]
  end
  subgraph APP["LBMS process (one Python app: FastAPI + background threads)"]
    SCH["Scheduler thread\nmonitoring/scheduler.py\n(MySQL GET_LOCK, 5 s tick)"]
    PIPE["Pipeline.run_cycle\nmonitoring/pipeline.py"]
    PLAN["Planner\nmonitoring/planner.py"]
    SQ["SourceQueries / SourceRepository\nsource/*.py"]
    KYC["KycResolver + DailyKycRefresh\nmonitoring/kyc.py"]
    ENG["Engine combine / evaluate\nengine/evaluate.py"]
    BR["Breach lifecycle\nmonitoring/breaches.py"]
    RM["ReadModel publisher\nreadmodel.py"]
    WS["WalletSummary mirror\nwallet_summary.py"]
    API["FastAPI routes\napi/routes_*.py, main.py"]
    RB["RuleService\nrules/service.py"]
  end
  subgraph LDB["Local LBMS MySQL (authoritative for derived data)"]
    RULES[("limit_rule_master\n+ audit, rulebook_state")]
    AGG[("limit_day_aggregate\nlimit_agg_checkpoint\nlimit_eval_pending")]
    KC[("limit_wallet_kyc")]
    RES[("limit_eval_result")]
    BRE[("limit_breach\n_event / _transaction")]
    RUN[("limit_eval_run, ingest_error,\nalert, job_state, outbox")]
  end
  subgraph RED["Redis (copy for speed; not authoritative)"]
    R1["lbms:rm:*  read model"]
    R2["lbms:wallet:*  usage counters"]
    R3["lbms:portal:*  response cache"]
  end
  UI["React portal\nfrontend/src"]

  SCH --> PIPE --> PLAN
  PIPE --> SQ --> T
  KYC --> C
  PIPE --> AGG
  PIPE --> WS --> R2
  PIPE --> KYC --> KC
  PIPE --> ENG --> RES
  ENG --> BR --> BRE
  BR -- evidence --> SQ
  SCH -- after_cycle --> RM --> R1
  RB --> RULES
  API --> R1 & R2 & R3
  API -- "charts, metrics, runs, history" --> LDB
  API -- "live drill-down" --> T
  UI --> API
```

### 2.1 Components and source of truth

| Component | Where | Responsibility | Source of truth for |
|---|---|---|---|
| Source `Transaction` table | replica `omnicard_workspace.Transaction` (`.env` `TRANSACTION_TABLE`) | Raw transactions | **Transactions** (amount, status, category, balance) |
| `Customer_view` | replica (`CUSTOMER_TABLE`) | Read **only** for `KycStatus` by `WalletID` (`monitoring/kyc.py:3-6`) | **Current KYC status** |
| Local LBMS DB | `lbms` schema (`LBMS_DB_*`) | Every derived table | **Rules, aggregates, results, breaches, runs, KYC cache** |
| Rule Book | `limit_rule_master` (one row per rule, JSON `conditions`; migration 005) | Rule definitions, version, active flag | **Rules** |
| Scheduler | `monitoring/scheduler.py` `Scheduler.run` | Decides what runs when; holds a MySQL named lock so only one evaluator runs | — |
| Planner | `monitoring/planner.py` `plan_days`, `plan_catch_up` | Chooses which business days to (re)read | — |
| Ingestion + aggregation | `source/queries.py` `day_aggregation`; `monitoring/pipeline.py` `aggregate_day` | One SQL pass per day → per-wallet totals per rule group | — |
| KYC | `monitoring/kyc.py` | Caches `KycStatus` → `MINIMUM` / `COMPLETED` / `UNMAPPED` | — |
| Engine | `engine/evaluate.py` `combine`, `evaluate` | Measured value, PASS/BREACHED | — |
| Breach lifecycle | `monitoring/breaches.py`, `monitoring/resolution.py`, `monitoring/bulk.py`, `monitoring/purge.py` | Open breaches, update their figures, capture evidence, resolve, delete | — |
| Redis read model | `readmodel.py` (`lbms:rm`) | The portal's copy of current-month results and all breaches | Nothing (a copy) |
| Redis wallet summary | `wallet_summary.py` (`lbms:wallet`) | Per-wallet day and month-to-date counters | Nothing (a copy of `limit_day_aggregate`) |
| Redis portal cache | `cache.py` (`lbms:portal`) | Cached JSON for historical views and the drill-down | Nothing |
| API | `api/routes_monitoring.py`, `api/routes_rules.py`, `main.py` | HTTP JSON under `/lbms/api` | — |
| Portal | `frontend/src` (React, Vite) | Pages | — |

---

## 3. Complete data-flow diagram

```mermaid
flowchart TD
  A["Transaction rows in the replica"] -->|"hourly, at business-hour slots\nscheduler._due → run_cycle"| B["Planner picks business days\n(today; yesterday until closed; missing days;\nlast 3 days at 02:00 reconcile; catch-up slices)"]
  B --> C["SQL per day, ≤4 rule groups per query:\nWHERE TransactionDate in [day 00:00, next day 00:00) IST\nAND Status IN ('COMPLETED')\nAND WalletID NOT NULL / ''\nGROUP BY WalletID\nper group: SUM(CASE cond THEN 1), SUM(amount), MAX(amount), MAX(balance)"]
  C --> D["aggregate_day: compare with stored rows;\nDELETE+INSERT only changed wallets in limit_day_aggregate;\nINSERT limit_eval_pending; REPLACE limit_agg_checkpoint\n(one MySQL transaction)"]
  D --> E["WalletSummary.sync → Redis lbms:wallet:g<gen>:<wallet>:<YYYY-MM>\n(incremental, or a full rebuild if Redis is behind)"]
  D --> F["KYC refresh for changed wallets (new or stale only)\n+ daily full KYC refresh after 02:00"]
  F --> G["Evaluation tasks: (rule, period, changed wallets)\nor the whole period for a new rule version"]
  G --> H["Measures = SUM/MAX of day aggregates over the period\n(Redis wallet summary if trusted, else MySQL)"]
  H --> I["Per wallet: KYC in scope? → combine() → evaluate()\nPASS / BREACHED"]
  I --> J["One MySQL transaction:\nre-check rule version FOR SHARE;\nreplace limit_eval_result rows;\nsync_breaches: INSERT new OPEN breach / refresh figures + events"]
  J --> K["capture_transactions: copy evidence rows from the source\ninto limit_breach_transaction (≤100 breaches per run)"]
  K --> L["after_cycle → ReadModel.publish\nincremental patch of changed wallets, breach delta since watermark;\nfull new generation on a new day / rule change / >5000 wallets"]
  L --> M["Redis lbms:rm:active → generation g<N>"]
  M --> N["API: summary, wallets, wallet detail, breaches, breach drawer (Redis)\nbreach-stats charts, metrics, runs, history (MySQL)\ntransaction drill-down (live source, cached)"]
  N --> O["Portal pages"]
```

---

## 4. One transaction from source to portal

**Example (hypothetical values):** Wallet `W12345`, ₹2,500, `DEBIT`, category `Purchase`, KYC `MINIMUM`, Status `SUCCESS`.

| #   | Step                     | What the code actually does                                                                                                                                                                                                                                                                                                                                                                                                                                      | Where                                                                                         |
| --- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 1   | **Fetched**              | It is **never fetched as a row** in normal ingestion. Its business day (00:00–24:00 IST) is aggregated by one query that returns **one row per wallet**, not per transaction.                                                                                                                                                                                                                                                                                    | `source/queries.py:67-99` `day_aggregation`; `source/repository.py:80-101` `aggregate_window` |
| 2   | **Columns used**         | `WalletID`, `TransactionDate`, `Status`, the condition columns of active rules (`TransactionType`, `TransactionCategory`, `OriginalTransactionDate`, `PayMode`, …), and the measure (`Amount`, or `RunningBalance` for balance rules). Drill-down and evidence reads use `DETAIL_COLUMNS` (`TransactionID, TransactionDate, TransactionType, TransactionCategory, Status, Amount, TotalTrxnAmount, RunningBalance, AvlAmount, CardID, OriginalTransactionDate`). | `rules/fields.py:78-79`, `:90-91`                                                             |
| 3   | **Wallet identity**      | `t.WalletID` is the group key. NULL or `''` is excluded in SQL. IDs longer than 64 characters are skipped with a log warning. No customer ID is used (migration 004).                                                                                                                                                                                                                                                                                            | `queries.py:95`; `pipeline.py:54,200-202`                                                     |
| 4   | **Type and status**      | `Status` must be in `QUALIFYING_STATUSES` (`COMPLETED`). **`SUCCESS` is not, so this row counts nowhere.** Treating it as `COMPLETED`: `TransactionType` is not interpreted globally; each rule tests it in its own conditions (`TransactionType = 'DEBIT'`).                                                                                                                                                                                                    | `queries.py:55-56,94`; `config.py:259`                                                        |
| 5   | **Category**             | Only rule conditions use it. `Purchase` is in **no** live rule's IN-list, so it qualifies only for rules that do not restrict the category to a list: rule 10 (DEBIT, `NOT IN ('Internal Transfer')`), rule 6 (balance, no conditions) and rule 31 (any transaction, no conditions).                                                                                                                                                                             | live `limit_rule_master`                                                                      |
| 6   | **KYC**                  | After aggregation, `KycResolver.refresh` looks up wallets that are new or stale: `SELECT WalletID, KycStatus FROM Customer_view WHERE WalletID IN (…)`. Raw `MINIMUM` maps to category `MINIMUM` (`KYC_MAPPING` default), and the result is cached in `limit_wallet_kyc`.                                                                                                                                                                                        | `kyc.py:58-89`; `queries.py:133-136`                                                          |
| 7   | **Included or excluded** | Included in rule groups S3, S4 and S11 (see §8.2). Excluded from QR, transfer, top-up and W2W groups because its category does not match.                                                                                                                                                                                                                                                                                                                        | `rules/model.py:336-367` `compile_groups`                                                     |
| 8   | **Aggregated**           | For `(signature S3, biz_date, W12345)`: `txn_count += 1`, `amount_sum += 2500.00`, `max_amount = max(…, 2500.00)`. This is not done incrementally: the whole day is re-summed, so the stored row is replaced with the new totals.                                                                                                                                                                                                                                | `pipeline.py:186-243` `aggregate_day`                                                         |
| 9   | **Redis**                | `WalletSummary._apply` rewrites the wallet's month hash `lbms:wallet:g5:W12345:2026-11` for that rule group: field `<sig16>:12` (the day) and `<sig16>:M` (the month roll-up).                                                                                                                                                                                                                                                                                   | `wallet_summary.py:307-338`                                                                   |
| 10  | **Rule evaluation**      | The wallet is in `limit_eval_pending` for S3, so rule 10 (MONTHLY) is re-evaluated for November. measured = sum of all November day aggregates; then `evaluate()` compares measured `> 10,000`.                                                                                                                                                                                                                                                                  | `pipeline.py:644-671`, `:321-383`; `engine/evaluate.py:71-108`                                |
| 11  | **Breach**               | If BREACHED and no breach exists for `(rule 10, version 1, W12345, 2026-11-01)`: a new OPEN breach plus a `DETECTED` event. If one exists: its figures are updated (`VALUE_CHANGED`). If PASS: nothing is created, and an existing breach only gets its figures updated.                                                                                                                                                                                         | `breaches.py:153-228` `sync_breaches`                                                         |
| 12  | **To the dashboard**     | `after_cycle` → `ReadModel.publish(touched)` rewrites `lbms:rm:g<gen>:wallet:W12345` and the sorted-set indexes, plus changed breaches. `PortalCache.touch_wallets` invalidates the cached drill-down.                                                                                                                                                                                                                                                           | `main.py:117-130`; `readmodel.py:667-692`, `:322-406`                                         |
| 13  | **Portal**               | Wallet detail reads `GET /api/monitoring/wallets/W12345` (results and breaches from Redis) and `/summary` (today and month counters from `lbms:wallet`, with `rule_figures` for usage, remaining and breach amount).                                                                                                                                                                                                                                             | `readmodel.py:1102-1171`; `engine/evaluate.py:111-135`                                        |

What the hypothetical transaction would show on the portal (Minimum KYC, assuming no other activity):

| Rule | Usage shown | Limit | Status |
|---|---:|---:|---|
| 10 *Minimum KYC – monthly debit* | ₹2,500 month-to-date | ₹10,000 | PASS; remaining ₹7,500; utilization 25% |
| 6 *Minimum KYC – balance at a time* | highest `RunningBalance` this month (depends on the source balance) | ₹10,000 | depends |
| 31 *more than 100000* | largest single amount this month = ₹2,500 | ₹1,00,000 (`>=`) | PASS |

**Daily debit:** no live rule caps Minimum-KYC daily debit (rule 8 is deleted). The group S3 still holds the day figure, because rule 3 (*Completed KYC – daily debit*, NO_LIMIT) shares it. The wallet page groups rules by group, and this wallet's card is rule 10 (MONTHLY), so it shows month-to-date usage. The day figure is kept in `s.today`, but **no daily debit limit is evaluated**.

---

## 5. Source transaction filtering and classification

### 5.1 The actual SQL

`SourceQueries.day_aggregation` (`source/queries.py:67-99`), for a batch of up to 4 rule groups (`SIGNATURES_PER_QUERY`, `source/repository.py:27`):

```sql
SELECT t.`WalletID` AS wallet_id,
  SUM(CASE WHEN <cond_i> THEN 1 ELSE 0 END)                                AS c{i},  -- qualifying count
  SUM(CASE WHEN <cond_i> THEN <measure> END)                               AS s{i},  -- sum (AMOUNT groups)
  SUM(CASE WHEN <cond_i> AND <measure> IS NULL THEN 1 ELSE 0 END)          AS v{i},  -- invalid amounts
  MAX(CASE WHEN <cond_i> THEN <measure> END)                               AS m{i},  -- largest amount
  -- or, for BALANCE groups:  MAX(CASE WHEN <cond_i> THEN t.`RunningBalance` END) AS b{i}
FROM `omnicard_workspace`.`Transaction` t FORCE INDEX (`trxdate`)
WHERE t.`TransactionDate` >= %s AND t.`TransactionDate` < %s      -- business day, half-open, IST wall time
  AND t.`Status` IN (%s)                                            -- ('COMPLETED')
  AND t.`WalletID` IS NOT NULL AND t.`WalletID` <> ''
GROUP BY t.`WalletID`
HAVING c0 + c1 + ... > 0
```

`<measure>` for `Amount` (`queries.py:59-65`). The `Amount` column is VARCHAR, so it is validated before it is cast:

```sql
(CASE WHEN TRIM(t.`Amount`) REGEXP '^[0-9]{1,17}([.][0-9]{0,2})?$'
      THEN CAST(TRIM(t.`Amount`) AS DECIMAL(19,2)) END)
```

`<cond_i>` is compiled from the rule's condition groups (`rules/model.py:336-367`): conditions inside a group are ANDed, groups are ORed, and a rule with no condition groups compiles to `1=1` (every qualifying-status row). `!=` and `NOT IN` keep NULLs: `(col IS NULL OR col NOT IN (…))`.

### 5.2 Inclusion and exclusion rules

| Question | Actual behaviour | Predicate / code | Label |
|---|---|---|---|
| Which tables are read | `Transaction` (aggregation, evidence, drill-down, editor value lists); `Customer_view` (KYC only) | `queries.py:49-50` | IMPLEMENTED |
| All transaction types, or some | Only rows that match at least one active rule group (`HAVING … > 0`); each rule decides its own types | `queries.py:97` | IMPLEMENTED |
| Qualifying status | Only `COMPLETED`. FAILED, PENDING, CANCELED, REJECTED, INITIATED and others are never counted | ``t.`Status` IN ('COMPLETED')``; `config.py:259` | IMPLEMENTED |
| CREDIT vs DEBIT | Not classified globally. A rule pins it with `TransactionType = 'CREDIT'/'DEBIT'`. The UI's "direction" comes from `RuleDefinition.direction` (BALANCE for AT_A_TIME, else the pinned type, else ALL) | `rules/model.py:87-106` | IMPLEMENTED |
| Added Money | Credit-limit rules count **only** `TransactionCategory IN ('Added Money','Added Money - Card Network')`. Other credits (Upi Receive, Pay to Friend received, cashback, FASTag Add Money, …) do not count | migration 011; live rules 2, 4, 7, 9 | IMPLEMENTED |
| *Added Money – Card Network* | **Included**, matched as the exact string `Added Money - Card Network` with an ASCII hyphen. Matching ignores case (collation), but a source value with an en-dash `–` would **not** match | migration 011 line 25 | IMPLEMENTED (exact-string caveat) |
| Refunds / reversals | Credit rules exclude rows where `OriginalTransactionDate IS NOT NULL` ("reversals and refunds"). **Debit rules count gross**: a refund does not reduce debit usage. When a debit is reversed, the source flips the debit's own Status to FAILED, so it drops out the next time its day is re-read | migrations 003, 012; `rules/fields.py:45-47` | IMPLEMENTED; netting refunds = DECISION (audit Q9) |
| Failed | Excluded by the status filter | as above | IMPLEMENTED |
| Pending | Excluded until it becomes COMPLETED; counted when its day is next re-read (today: hourly; days 1–3 back: the 02:00 reconcile; older: only `python -m lbms.admin backfill`) | `planner.py:72-112` | IMPLEMENTED; lookback 3 days = DECISION taken 30 Oct (`docs/ASSUMPTIONS.md` 3b) |
| Internal Transfer | Excluded from the seeded DEBIT rules (`NOT IN ('Internal Transfer')`); payment rules list their own categories | live rules 3, 10 | IMPLEMENTED |
| Duplicates (re-reading) | Cannot be double-counted by LBMS: every read **replaces** the day's per-wallet totals; there is no append | `pipeline.py:224-233` | IMPLEMENTED |
| Duplicates in the source (same `TransactionID` twice) | **Not detected.** The aggregation sums rows and never looks at `TransactionID`; it relies on the source being unique | — | NOT IMPLEMENTED (NEW) |
| Missing or invalid WalletID | NULL / `''` excluded in SQL; length > 64 skipped and logged | `queries.py:95`; `pipeline.py:200-212` | IMPLEMENTED (skips are only logged: NEW risk) |
| Wallet missing from `Customer_view`, or unknown KycStatus | Category `UNMAPPED`: aggregated but **no rule is evaluated** (2 such wallets live) | `kyc.py:32-35`; `pipeline.py:335-339` | IMPLEMENTED |
| Invalid amount text | Excluded from the sum, counted in `invalid_amount_count`, flagged in results; never treated as 0 | `queries.py:21-24,82` | IMPLEMENTED |
| Which timestamp | **`TransactionDate`** only. `UpdatedOn` and creation dates are not used. Business day = IST calendar day, read as `[00:00, next 00:00)` in source wall time | `queries.py:93`; `engine/periods.py:65-71` | IMPLEMENTED |

---

## 6. Aggregation and calculation formulas

Stored per `(signature, biz_date, wallet_id)` in `limit_day_aggregate` (migration 002):
`txn_count`, `amount_sum`, `invalid_amount_count`, `max_amount`, `max_balance`.
A period's figures are `SUM(txn_count)`, `SUM(amount_sum)`, `SUM(invalid)`, `MAX(max_amount)`, `MAX(max_balance)` over its days (`pipeline.py:258-272` `_measures`; Redis twin `wallet_summary.py:67-78` `rollup`).

**How values are computed:** every value is **recomputed from source data per day** (the whole day is re-summed), and periods are **recomputed from day aggregates**. Nothing is a running counter added to transaction by transaction.

| Value | Formula | Code | Fields | Worked example |
|---|---|---|---|---|
| Daily usage (DAILY rules) | Σ valid `Amount` of qualifying rows in the business day | `combine` `engine/evaluate.py:80-81` | `amount_sum` (one day) → `limit_eval_result.measured_value` | Added Money ₹4,000 + ₹5,000 → **₹9,000** |
| Monthly usage (MONTHLY) | Σ of the month's daily `amount_sum` up to today | same; `_measures` | `SUM(amount_sum)` | ₹9,000 on the 12th + ₹3,000 on the 3rd → **₹12,000** |
| Qualifying credit total | Not a separate figure. It is the usage of a CREDIT-pinned rule group (e.g. S2: Added Money) | — | — | — |
| Qualifying debit total | Same, for a DEBIT group (e.g. S3: DEBIT excluding Internal Transfer) | — | — | — |
| A credit/debit rupee total on the portal | **NOT IMPLEMENTED.** No page shows a wallet's total credit or total debit independently of rules; the credit/debit split exists only in breach counts (`by_direction`) | — | — | — |
| Single transaction (SINGLE_TRANSACTION) | max valid `Amount` of a qualifying row **in the business month** (one result per wallet per month) | `evaluate.py:82-84` | `MAX(max_amount)` | QR ₹300, ₹650, ₹200 → **₹650** |
| Balance at a time (AT_A_TIME) | max `RunningBalance` (or `AvlAmount`) **after** any qualifying row in the month. Per-card balance; the maximum is taken across the wallet's rows, **not** the sum of its cards | `evaluate.py:85-89`; `rules/fields.py:71-74` | `MAX(max_balance)` | balances after each row 4,000 / 1,000 / 6,000 / 2,000 → **₹6,000** |
| Transaction count | number of qualifying COMPLETED rows (invalid amounts included) | `combine` `:77` | `txn_count` | 2 credits → 2 |
| Breached? | `measured > limit` (operator `>`) or `measured >= limit` (`>=`) | `is_breached` `evaluate.py:95-97` | `breach_operator` | ₹9,000 > ₹10,000? No → PASS |
| Remaining (results, lists) | `max(limit − measured, 0)` | `evaluate` `:105` | `limit_eval_result.remaining_amount` | 10,000 − 9,000 = **₹1,000**; at ₹12,000 → **₹0** |
| Remaining (wallet usage cards) | `limit − usage`, **negative when over** | `rule_figures` `:133` | `/wallets/{id}/summary` `remaining` | at ₹12,000 → **−₹2,000** (NEW: two definitions) |
| Utilization % | `measured × 100 / limit`, rounded half-up to 0.01; NULL when the limit is 0 | `evaluate` `:106` | `utilization_pct` | 9,000/10,000 → **90.00%** |
| Breach amount | `GREATEST(value − limit, 0)`, a MySQL generated column | migration 008; `breaches.py:41-45` | `breach_amount_latest`, `breach_amount_peak`, event `breach_amount` | ₹12,000 vs ₹10,000 → **₹2,000** |
| Breach amount for a `>=` rule exactly at the limit | breached, but breach amount **₹0** | same | — | rule 31 at ₹1,00,000 → BREACHED, amount 0 (NEW) |
| Peak value | max of every breached measurement of that breach | `_refresh` `breaches.py:258` | `peak_measured_value` | 11,000 then 12,000 then 9,000 (after a reversal) → peak **12,000**, latest **9,000** |
| Running wallet balance | **NOT computed by LBMS.** The source's `RunningBalance` is read as stored (only max per day / month is kept) | — | — | — |

Money is `Decimal` everywhere and quantized to 0.01 with ROUND_HALF_UP (`evaluate.py:92`).

---

## 7. Redis architecture and key reference

Three independent key families, all with **MySQL as the source of truth**. Redis 6380, db 0; `maxmemory` 1 GB with `noeviction`; about 542 MB used; about 174k LBMS keys (live probe).

### 7.1 Key reference (real names from the code)

| Redis key / pattern | Data stored | Updated by | Read by | Purpose |
|---|---|---|---|---|
| `lbms:rm:active` | `{"gen","rev","model","business_date","month_start","published_at","run_id","rulebook_revision"}` | `ReadModel.activate` `readmodel.py:615`, `_incremental` `:690`, `republish_breaches` `:243` | every read-model request (`_state` `:696`) | Which generation the portal reads |
| `lbms:rm:gen` | generation counter (INCR) | `_full`, `new_generation` | publisher | Generation numbers |
| `lbms:rm:g<gen>:wallet:<wallet>` | JSON list of the wallet's **current-month** results | `_write_wallet` `:504` | `wallets`, `wallet_detail`, `report` | Rule results per wallet |
| `lbms:rm:g<gen>:kyc` | hash wallet → KYC row | `_write_kyc` `:524` | `wallet_detail`, `wallet_summary` | KYC display |
| `lbms:rm:g<gen>:lex` | zset of wallets (score 0) | `_write_wallet` | prefix search `_prefix_key` `:790` | Wallet search |
| `lbms:rm:g<gen>:parts` | set of `"<start>\|<end>"` result periods | `_write_wallet` | `_result_keys` | Period selection |
| `lbms:rm:g<gen>:x:<start>\|<end>:<rule>:<kyc>:s` / `:u` / `:e` / `:i` | zsets of wallets: severity, utilization, evaluated-at, has-invalid | `_write_wallet` | `summary`, `wallets` (`ZUNIONSTORE`, `ZCOUNT`) | Counts, sorting, filtering inside Redis |
| `lbms:rm:g<gen>:breachrows` | hash breach_id → list row | `_breach_full` `:430`, `_breach_delta` `:322` | `breaches`, `wallet_detail` | Breach lists |
| `lbms:rm:g<gen>:b:all`, `b:occurred`, `b:resolved` | zsets scored by −detected / −occurred / −resolved time | same | `_breach_set` `:890` | Date filters, order |
| `lbms:rm:g<gen>:b:state:<OPEN\|RESOLVED>`, `b:rule:<id>`, `b:kyc:<k>`, `b:tf:<tf>`, `b:period:<s\|e>` | sets of breach members | same | `_breach_set` | Breach filters |
| `lbms:rm:g<gen>:b:w:<wallet>`, `b:wlex` | per-wallet breach zset; prefix-search zset | same | `wallet_detail`, breach search | Wallet's breaches |
| `lbms:rm:g<gen>:b:keys`, `breachcap`, `b:synced` | index key list; evidence capture stamps; breach watermark | same | publisher | Delta bookkeeping |
| `lbms:rm:g<gen>:breach:<id>` | `{breach, events, transaction_count, rule}` | same | `breach_detail` `:1191` | Breach drawer |
| `lbms:rm:g<gen>:breachtx:<id>` | evidence transactions | same | `breach_transactions` `:1207` | Drawer evidence tab |
| `lbms:rm:g<gen>:rules`, `meta`, `built` | rule snapshot; `{"unmapped_kyc"}`; rule versions the generation was built for | `_small_docs`, `build_generation` | summary, "evaluating" flags | Rules on the portal |
| `lbms:rm:status`, `lbms:rm:runs` | freshness checks, last runs | `store_status` `:200` (after every run) | `/api/monitoring/freshness`, summary | Header status |
| `lbms:rm:full_needed` | flag | `mark_full` (Rule Book change, failed publish) | `needs_rebuild` | Forces a full rebuild |
| `lbms:rm:publish_lock` | token, EX 900 | `publish`, `republish_breaches` | — | One publisher at a time |
| `lbms:rm:tmp:<hash>` | query intermediates, EX 120 | readers | readers | Paging and filter work |
| `lbms:wallet:active` | `{"gen","from_month","synced_run"}` | `WalletSummary.activate`, `sync` | `measures`, `wallet` | Trust rule (below) |
| `lbms:wallet:gen` | counter | `build_generation` | — | — |
| `lbms:wallet:g<gen>:<wallet>:<YYYY-MM>` | hash: `<sig16>:<DD>` = `"count\|sum\|invalid\|max_amount\|max_balance"` per day; `<sig16>:M` month roll-up; `updated_at` | `_apply` `wallet_summary.py:307`, `build_generation` `:226` | engine `measures` `:342`; portal `wallet` `:391` | Day and month usage counters |
| `lbms:portal:version`, `:seq` | cache version | `PortalCache.bump/_next_version` | `get_or_compute` | Invalidate all cached views |
| `lbms:portal:v<ver>:<date>:<view>:<sha1>` | final JSON response, EX 7200 | `get_or_compute` `cache.py:196` | historical summary/wallets (`_history`), transaction drill-down | Response cache |
| `lbms:portal:wv:<wallet>` | per-wallet version (INCR), EX 14400 | `touch_wallets` `cache.py:138` (after each sync) | drill-down cache key | Invalidate a wallet's drill-down |

### 7.2 What Redis holds, and for how long

- **Granularity:** per wallet per month (`lbms:wallet`); per wallet for current-month results, per breach, and per (period, rule, KYC) index (`lbms:rm`); per view and parameters (`lbms:portal`).
- **Content:** aggregates (day and month), rule results, breach records with events and evidence, and dashboard documents. **Never raw transactions**, except evidence copies and cached drill-down responses.
- **Expiry:**
  - Wallet hashes expire 40 days after their month ends (`WALLET_SUMMARY_RETENTION_DAYS`, `wallet_summary.py:160-161`).
  - Portal views expire after 2 h, wallet versions after 4 h, read-model temp keys after 120 s and the publish lock after 900 s.
  - **Read-model data never expires**; old generations are deleted on activation (`_drop_generations` `readmodel.py:534`).

### 7.3 How counters are updated and rebuilt

- **Incremental:**
  - `WalletSummary.sync` (`wallet_summary.py:191-219`) runs once per cycle. For each changed `(rule group, day)` it re-reads those wallets' month from MySQL and rewrites the hash in a `MULTI` (`_apply`).
  - `ReadModel._incremental` rewrites only the touched wallets' docs and indexes. `_breach_delta` rewrites only breaches changed since the `b:synced` watermark (minus 5 min of overlap), in one `MULTI`.
- **Full rebuild:**
  - The read model builds a **new generation** `g<N+1>` alongside the live one, sets `active` to it, then deletes the old one. This happens on: the first publish; a new business day; `full_needed` (a Rule Book change, or a failed publish); a key-layout change (`MODEL_VERSION`); more than 5,000 touched wallets.
  - The wallet summary rebuilds a new generation when `active.synced_run` is older than the newest run that wrote checkpoints.
- **Stale-data detection:**
  - Wallet summary: the engine trusts Redis only while `synced_run ≥ MAX(run_id) FROM limit_agg_checkpoint` (`trusted` `:182`); otherwise it reads MySQL. The portal reads it **untrusted** (`trusted_only=False`), so after a failed sync it shows older counters and returns `counters_current: false` (`readmodel.py:1160-1161`).
  - Read model: `published_at` and `run_id` are shown as "data as of". The freshness checks warn when the last publish is older than `2 × interval + 10 min` (`freshness.py:130,301`).
- **Avoiding partially published data:**
  - IMPLEMENTED for full builds (generation swap) and for breach deltas (`MULTI`).
  - **PARTIAL for incremental wallet patches:** `_incremental` writes through a non-transactional pipeline in chunks of 1,000 commands, so a reader can briefly see some wallets updated and others not. The code acknowledges this at `readmodel.py:1071` (NEW).
- **Consistency:**
  - MySQL commits first; Redis is copied afterwards.
  - User resolutions write a `limit_portal_outbox` marker in the same MySQL transaction. The marker is removed only after Redis is refreshed, and a refresh is retried on every 5 s tick (`main.py:137-151`, `readmodel.py:252-265`).
  - Deleted breaches leave `limit_breach_removal` rows, which the delta uses to remove them from Redis.
- **Redis unavailable:**
  - Read-model pages (summary, wallets, wallet detail, breaches, drawer) return **503**, "The data cache (Redis) is unreachable" (`readmodel.py:90,718-722`).
  - Charts (`breach-stats`), metrics, runs, history and past evaluations still work, because they read MySQL.
  - The engine falls back to MySQL for its measures (`wallet_summary.py:345-376`).
  - The portal cache bypasses Redis and computes from MySQL.
- **Redis cleared:**
  - Within about 5 s, `tick → recover_if_missing` sees that `active` or core keys are missing and rebuilds the read model from MySQL (`readmodel.py:172-191`; `main.py:145`). Until it finishes, pages answer 503 "being prepared".
  - The wallet summary rebuilds at the next cycle (`synced_run` is behind or `active` is gone).

---

## 8. Rule Book and evaluation

### 8.1 Live Rule Book (read-only query, 12 Nov 2026)

| ID | Name | KYC | Timeframe | Limit | Op | Active | Ver | Conditions (all also need Status = COMPLETED) |
|---:|---|---|---|---:|:-:|:-:|:-:|---|
| 1 | Completed KYC – balance at a time | COMPLETED | AT_A_TIME (RunningBalance) | 2,00,000 | > | ✔ | 2 | CREDIT, OriginalTransactionDate IS NULL |
| 2 | Add Money daily – Completed KYC | COMPLETED | DAILY | 50,000 | > | ✘ inactive | 3 | CREDIT, not reversal, Added Money / Added Money - Card Network |
| 3 | Completed KYC – daily debit | COMPLETED | DAILY | NO_LIMIT | > | ✔ (not evaluated) | 1 | DEBIT, NOT IN Internal Transfer |
| 4 | Completed KYC – monthly credit | COMPLETED | MONTHLY | NO_LIMIT | > | ✔ (not evaluated) | 2 | CREDIT, not reversal, Added Money(+CN) |
| 5 | Completed KYC – monthly debit | — | — | — | — | deleted | | |
| 6 | Minimum KYC – balance at a time | MINIMUM | AT_A_TIME (RunningBalance) | 10,000 | > | ✔ | 1 | none (every COMPLETED row) |
| 7 | Minimum KYC – daily credit | MINIMUM | DAILY | 10,000 | > | ✔ | 2 | CREDIT, not reversal, Added Money(+CN) |
| 8 | Minimum KYC – daily debit | — | — | — | — | **deleted** | | |
| 9 | Minimum KYC – monthly credit | MINIMUM | MONTHLY | 10,000 | > | ✔ | 2 | CREDIT, not reversal, Added Money(+CN) |
| 10 | Minimum KYC – monthly debit | MINIMUM | MONTHLY | 10,000 | > | ✔ | 1 | DEBIT, NOT IN Internal Transfer |
| 16 | Add Money per-txn – Completed | COMPLETED | SINGLE_TRANSACTION | 20,000 | > | ✔ | 1 | CREDIT, not reversal, Added Money(+CN), PayMode != upi |
| 17 | QR Payment daily – Completed | COMPLETED | DAILY | 50,000 | > | ✔ | 2 | DEBIT, QR Payment / Upi Pay |
| 18 | QR Payment daily – Min | MINIMUM | DAILY | 500 | > | ✔ | 1 | DEBIT, QR Payment / Upi Pay |
| 19 | QR Payment monthly – Completed | COMPLETED | MONTHLY | 20,000 | > | ✔ | 1 | DEBIT, QR Payment / Upi Pay |
| 20 | QR Payment monthly – Min | MINIMUM | MONTHLY | 5,000 | > | ✔ | 1 | same |
| 21 | QR Payment per-txn – Completed | — | — | — | — | deleted (3,034 breaches purged) | | |
| 22 | QR Payment per-txn – Min | MINIMUM | SINGLE_TRANSACTION | 500 | > | ✔ | 1 | DEBIT, QR Payment / Upi Pay |
| 23 | Money Transfer per-txn – max KYC | COMPLETED | SINGLE_TRANSACTION | 10,000 | > | ✔ | 1 | DEBIT, Money Transfer / Withdraw Balance |
| 24 | Money Transfer per-txn – min KYC | MINIMUM | SINGLE_TRANSACTION | 100 | > | ✔ | 1 | same |
| 25 | Add Money per-txn – Completed (UPI) | COMPLETED | SINGLE_TRANSACTION | 5,000 | > | ✔ | 1 | CREDIT, not reversal, Added Money, PayMode = upi |
| 26 | UPI merchant payment cap | BOTH | SINGLE_TRANSACTION | 1,00,000 | > | ✔ | 1 | DEBIT, Upi Pay |
| 27 | Per-wallet daily transfer limit | BOTH | DAILY | 20,000 | > | ✔ | 1 | DEBIT, Pay to Friend |
| 31 | more than 100000 (user-created) | BOTH | SINGLE_TRANSACTION | 1,00,000 | **>=** | ✔ | 1 | none (any COMPLETED row, credit or debit) |

**BUSINESS DECISION points visible in this table:**
- No Minimum-KYC daily debit limit is active (rule 8 is deleted).
- No Completed-KYC daily top-up limit is active (rule 2 is inactive).
- The Completed-KYC balance rule (1) considers only the balance after CREDIT rows, while the Minimum one (6) considers every row.

### 8.2 Rule groups ("signatures")

Rules with the same conditions, measure and kind share one set of day aggregates. Each set is keyed by `signature = sha256({kind, measure, canonical groups, statuses})` (`rules/model.py:307-317`). The 11 live groups (matches `COUNT(DISTINCT signature) = 11`):

| Group | Kind / measure | Conditions | Rules |
|---|---|---|---|
| S1 | BALANCE / RunningBalance | CREDIT, not reversal | 1 |
| S2 | AMOUNT / Amount | CREDIT, not reversal, Added Money(+CN) | 4, 7, 9 (2 inactive) |
| S3 | AMOUNT | DEBIT, NOT IN Internal Transfer | 3, 10 |
| S4 | BALANCE | none | 6 |
| S5 | AMOUNT | top-up, non-UPI | 16 |
| S6 | AMOUNT | DEBIT QR / Upi Pay | 17, 18, 19, 20, 22 |
| S7 | AMOUNT | DEBIT Money Transfer / Withdraw Balance | 23, 24 |
| S8 | AMOUNT | UPI top-up | 25 |
| S9 | AMOUNT | DEBIT Upi Pay | 26 |
| S10 | AMOUNT | DEBIT Pay to Friend | 27 |
| S11 | AMOUNT | none | 31 |

### 8.3 How evaluation works

| Topic | Behaviour | Where | Label |
|---|---|---|---|
| Storage | One row per rule in `limit_rule_master`, with JSON `conditions` `[[{field, operator, values}]]`, `kyc_scope`, `timeframe`, `limit_type`, `limit_amount`, `measure_field`, `breach_operator`, `is_active`, `version`, `deleted_at`. DB CHECKs tie the limit to its type and the measure to the timeframe | migrations 001, 005, 008 | IMPLEMENTED |
| Loading | `load_rules(cur, active_only=True)` at the start of each cycle | `rules/repository.py:39`; `pipeline.py:114` | IMPLEMENTED |
| Validation | Allow-listed fields only (`rules/fields.py`); operators per field; FIXED needs a limit ≥ 0 with 2 decimals; measure allowed per timeframe; at most 10 groups × 20 conditions; DUPLICATE blocked and OVERLAP needs acknowledgement | `rules/model.py:157-289,482-508` | IMPLEMENTED |
| KYC applicability | `kyc_scope == 'BOTH'` or equal to the wallet's **current** cached category; UNMAPPED wallets are never evaluated | `rules/model.py:80-81`; `pipeline.py:334-342` | IMPLEMENTED; current vs at-transaction KYC = DECISION (audit Q4) |
| Timeframe → period | DAILY → business day; MONTHLY, SINGLE_TRANSACTION and AT_A_TIME → business month | `rules/model.py:76-78`; `engine/periods.py:39-44` | IMPLEMENTED |
| Credit, debit, balance | Differ only by conditions (type pinned) and measure (Amount vs RunningBalance/AvlAmount) | §5 | IMPLEMENTED |
| `>` vs `>=` | `is_breached`: `>=` breaches at exactly the limit, `>` does not; a limit of 0 with `>` breaches on any positive value | `engine/evaluate.py:95-97` | IMPLEMENTED |
| Multiple conditions | AND within a group, OR across groups, compiled to SQL | `rules/model.py:355-367` | IMPLEMENTED |
| NO_LIMIT | Aggregated (its group may be shared) but **never evaluated**: no results, no breaches | `pipeline.py:647-652` | IMPLEMENTED |
| Inactive | Not loaded; deactivation deletes the current-month results; breaches stay, and each open one gets a `RULE_CHANGED` event | `rules/service.py:154-167,231-232` | IMPLEMENTED |
| Versions | `version += 1` only when the canonical evaluable definition changes (order of conditions or values and letter case are ignored) | `rules/service.py:215-218`; `rules/model.py:511-514` | IMPLEMENTED (audit F-03 part fixed) |
| After a change | One MySQL transaction: audit row, `limit_rulebook_state.revision += 1`, outbox marker. The scheduler starts a **RULES** job within about 5 s; it re-reads the needed days of the **current month**, re-evaluates whole periods, deletes that month's older-version breaches (open **and** resolved) and creates the new version's | `rules/service.py:144-152`; `scheduler.py:172-182`; `pipeline.py:287-303,358-361` | IMPLEMENTED (business decision 4 Nov, migration 017) |
| Historical re-evaluation | **Only the current business month.** Earlier months keep their results and breaches, labelled with the old version | `breaches.py:13-16`; `pipeline.py:358` | IMPLEMENTED |
| Reactivation | Deletes `limit_rule_eval_state`, so the rule is evaluated from scratch for the month | `service.py:235-236,259-260` | IMPLEMENTED |
| Deletion | Soft delete of the rule row plus a `limit_rule_purge` job; the purge worker hard-deletes **all** its breaches and results in batches on each tick | `service.py:268-285`; `monitoring/purge.py` | IMPLEMENTED |

### 8.4 Three (four) real examples

Wallet values are hypothetical; the rules are live. All rows are `COMPLETED`.

**A. Rule 7 — Minimum KYC daily credit, ₹10,000, `>`**

| Time IST | Type | Category | Amount | Counts? |
|---|---|---|---:|---|
| 09:00 | CREDIT | Added Money | 6,000 | ✔ |
| 11:00 | CREDIT | Upi Receive | 3,000 | ✘ not Added Money |
| 15:00 | CREDIT | Added Money - Card Network | 5,000 | ✔ |
| 16:00 | CREDIT | Added Money (reversal: OriginalTransactionDate set) | 2,000 | ✘ reversal |

- Measured = 6,000 + 5,000 = **₹11,000**. 11,000 > 10,000 → **BREACHED**.
- Breach record: `(rule 7, v2, wallet, day)`, state OPEN, `breach_amount_latest` ₹1,000, utilization 110%.
- Evidence: both rows with running totals 6,000 → 11,000; the 15:00 row is flagged as the breaching transaction.

**B. Rule 22 — QR per-transaction, Minimum KYC, ₹500, `>`**

- QR Payment ₹300, Upi Pay ₹650, QR Payment ₹500 in the month.
- Measured = max = **₹650** → **BREACHED**. One breach for the **month**, not one per transaction.
- Evidence keeps only rows over the limit: the ₹650 row. The ₹500 row is not over (`>`).

**C. Rule 6 — Minimum KYC balance at a time, ₹10,000, `>`**

- RunningBalance after each COMPLETED row this month: 4,000, 1,000, 9,500, 10,000.
- Measured = **₹10,000**; 10,000 > 10,000 is false → **PASS**, no breach.
- If the next credit leaves the balance at ₹10,000.01 → BREACHED.

**D. Rule 31 — any single transaction, `>=` ₹1,00,000**

- A ₹1,00,000 debit → **BREACHED** (at the limit counts for `>=`), but `breach_amount_latest` = GREATEST(100000 − 100000, 0) = **₹0**.

Any breach above is a **monitoring record only**; the transaction was not stopped or changed.

---

## 9. Breach lifecycle

```mermaid
stateDiagram-v2
  [*] --> OPEN: evaluation BREACHED, no breach for (rule, version, wallet, period)\nINSERT + DETECTED event
  OPEN --> OPEN: later evaluations\nVALUE_CHANGED (figures only), SCOPE_CHANGED (KYC left/returned)
  OPEN --> RESOLVED: user resolves (single or bulk)\nreason + user + time, RESOLVED event, evidence frozen
  RESOLVED --> RESOLVED: value changes later\nchanged_after_resolution_at + VALUE_CHANGED (never reopened)
  OPEN --> [*]: rule edited (new version) → current-month row DELETED\nrule deleted → purged
  RESOLVED --> [*]: same deletions
```

| Question | Behaviour | Where | Label |
|---|---|---|---|
| Trigger | `evaluation.status == 'BREACHED'` for a wallet in a (rule, period) evaluation | `breaches.py:189-210` | IMPLEMENTED |
| Identity | `breach_key = sha256("rule_id\|rule_version\|wallet_id\|period_start")`, `UNIQUE` | `rules/model.py:320-324`; migration 017 | IMPLEMENTED |
| Repeated evaluations | Same key → update the **same** row (`detection_count += 1`, `last_detected_at`); never a second row for the same version | `_refresh` `breaches.py:251-277` | IMPLEMENTED |
| Latest value | `latest_measured_value` is replaced on each evaluation (also when now PASS, or 0 when no qualifying rows remain); `peak_measured_value` keeps the maximum | `:212,222-227` | IMPLEMENTED |
| Breach amount | generated `breach_amount_latest/peak = GREATEST(value − limit_amount, 0)`, where the limit is a snapshot taken at detection | migration 008 | IMPLEMENTED |
| Evidence | `capture_transactions`: for OPEN breaches whose value changed since the last capture, up to 100 breaches per run (`MAX_BREACH_CAPTURES_PER_CYCLE`). DAILY/MONTHLY: every qualifying row of the period (≤ 50,000) with running totals; keeps ≤ 500 rows around the first crossing row. SINGLE/AT_A_TIME: only rows over the limit (≤ 500). Sets `breaching_transaction_id/at` | `breaches.py:296-408` | IMPLEMENTED |
| Events | `limit_breach_event`: DETECTED, VALUE_CHANGED, RESOLVED, RULE_CHANGED, SCOPE_CHANGED (live counts 9,615 / 27,571 / 168 / 0 / 304) | `_event` `:41` | IMPLEMENTED |
| Wallet no longer qualifies (value drops) | Figures update; note "stays open until resolved by a user". **Never auto-resolved** | `_refresh` `:270-276`; `maintain` returns (0, 0) `:280-284` | IMPLEMENTED |
| Wallet leaves KYC scope | Figures kept, `out_of_scope_since` set, one SCOPE_CHANGED event | `_left_scope` `:231-239` | IMPLEMENTED (audit F-02 fixed) |
| Rule changes (new version) | RULES job: current-month breaches of older versions are **hard-deleted** (including RESOLVED ones), marked in `limit_breach_removal`, and the new version raises its own. Earlier months untouched | `remove_superseded` `:141-150` | IMPLEMENTED (decision of 4 Nov) |
| Rule deactivated | Breaches stay; each open one gets a RULE_CHANGED event | `service.py:159-164` | IMPLEMENTED |
| Manual resolution | `POST /api/breaches/{id}/resolve` with a mandatory reason (≤ 1000 chars). Row locked `FOR UPDATE`; sets `state=RESOLVED, resolution_reason='MANUAL', resolution_note, resolved_by (session user), resolved_at`; freezes evidence; RESOLVED event; outbox marker. A second attempt gets 409 | `resolution.py:53-91` | IMPLEMENTED |
| Bulk resolution | Job plus items with an idempotency key; each breach is resolved individually by the same code | `monitoring/bulk.py`; migration 016 | IMPLEMENTED |
| Who can resolve | Roles `admin` and `user` (not `viewer`) | migration 019 | IMPLEMENTED |
| Resolved on the portal | Breaches page "Resolved" tab (Redis `b:state:RESOLVED`), drawer shows reason, user and time; Overview "Resolved in period" counts by `resolved_at` (MySQL) | `readmodel.py:1173-1189`; `dashboard.py:570` | IMPLEMENTED |
| "New" vs "ongoing" | Not stored: OPEN and first detected < 24 h ago (`NEW_BREACH_WINDOW_HOURS`) | `readmodel.py:896-900` | IMPLEMENTED |
| During a Redis rebuild | Breaches are untouched in MySQL; the rebuild re-copies all of them | `_breach_full` | IMPLEMENTED |
| Auto-resolution when usage falls | **NOT IMPLEMENTED, by design** (migration 010) | — | — |

---

## 10. Scheduler and ingestion

| Topic | Behaviour (actual settings) | Where |
|---|---|---|
| Loop | Thread wakes every 5 s, takes MySQL `GET_LOCK('lbms:evaluator:lbms')` (one evaluator), and asks `_due()` | `scheduler.py:30,122-147,235-260` |
| Priority | 1) manual request (`limit_eval_request`) → 2) Rule Book change (RULES) → 3) history backlog → 4) daily RECONCILE after 02:00 IST → 5) hourly INCREMENTAL | `scheduler.py:163-215` |
| Frequency | INCREMENTAL on the clock: business midnight + n × `MONITOR_INTERVAL_SECONDS` (3600) = **every full hour IST** (live runs start at hh:00 IST and take about 2 min) | `cycle_slot` `:59-66` |
| What is read each run | **Today, whole day** (start of day → now) for every rule group; plus days that ended since their last read ("close"), never-read days ("missing"), up to `MAX_DAYS_PER_CYCLE` = 8, newest first | `planner.py:72-112` |
| Daily reconcile | 02:00 IST (`RECONCILE_AT`): also re-reads the last **3** days (`RECONCILE_LOOKBACK_DAYS`), runs `consistency_sweep` (results vs aggregates), purges data older than 100 days, refreshes the editor's value lists | `pipeline.py:468-523,748-750` |
| Checkpoint | `limit_agg_checkpoint(signature, biz_date)`: `aggregated_at`, `day_closed` (read after the day ended), `covered_until` (partial catch-up read) | `pipeline.py:238-241` |
| Previous month | `ingest_start` = first day of the previous month; signatures already read there keep being closed and reconciled after a month change | `pipeline.py:107-112`; `planner.py:60-69` (audit F-01 fixed in code; first real test is the 30 Nov → 1 Dec rollover) |
| Catch-up | If the unread gap > interval + slice, read **one slice** per run, oldest first, evaluate and publish it, then run again immediately. `.env` sets `CATCH_UP_SLICE_MINUTES=1440`, so a **slice is up to one business day** (the docs say one hour, which is the code default) | `planner.py:115-176`; `pipeline.py:553-566` |
| Missing or delayed data | No row-level detection. A day is complete once read after it ended; late rows are picked up by the next read of their day (today hourly; previous 3 days at 02:00; older only by `admin backfill`) | — |
| Duplicates | Recompute-and-replace of day totals; `limit_eval_pending` markers ensure that changes are evaluated once even after a crash | `pipeline.py:234-237,448-466` |
| KYC refresh | Changed wallets every run (only new wallets or those older than 24 h, `KYC_REFRESH_SECONDS`); **all** cached wallets once per day after 02:00 (`KYC_DAILY_REFRESH_AT`), also during catch-up. A failure keeps the old KYC and retries after 30 min | `kyc.py:58-211`; `pipeline.py:616-623` |
| Failures | Source connection drops are retried twice (2 s, 10 s). A failed day is written to `limit_ingest_error`. Failed runs back off 5 → 10 → 20 → 40 → 60 min (manual requests still run) | `source/repository.py:61-74`; `pipeline.py:146-163`; `scheduler.py:36-50,200-202` |
| App stopped for hours or days | On start: RUNNING runs are marked ABANDONED, their requests re-queued; catch-up refills the gap slice by slice (one day per slice with the current `.env`); the daily KYC refresh runs if overdue | `scheduler.py:149-159` |
| Redis rebuild | Startup (`first_publish`); after each successful run (`after_cycle`); each tick if keys are missing (`recover_if_missing`); full rebuild on a new day or rule change | `main.py:117-163` |

### 10.1 Timeline example (hypothetical transactions; real schedule)

| Time IST | Event |
|---|---|
| 12:10 | `W12345` adds ₹6,000 (Added Money, COMPLETED) |
| 12:40 | adds ₹5,000 (Added Money, COMPLETED) |
| 13:00:00 | Scheduler slot → INCREMENTAL run N. Planner: today. One source query per 4 groups over 00:00–now |
| 13:00:20 | `limit_day_aggregate` S2/today/W12345 replaced: count 2, sum ₹11,000; pending marker written |
| 13:00:25 | Redis `lbms:wallet:…:2026-11` field `<S2>:12` and `<S2>:M` rewritten |
| 13:00:30 | KYC: W12345 cached as MINIMUM (fresh) |
| 13:01 | Rule 7 day period re-evaluated for W12345: 11,000 > 10,000 → result BREACHED; breach OPEN + DETECTED (same transaction); rule 9 month: 11,000 > 10,000 → another breach |
| 13:01:30 | Evidence captured from the source: the 12:40 row is the breaching transaction |
| 13:02 | Run SUCCEEDED → `ReadModel.publish(touched)` → `lbms:rm:active.rev+1`, wallet doc and breach rows updated |
| 13:02+ | Portal (on refresh) shows the wallet BREACHED for rule 7 and rule 9, in "Recent breaches", and in Overview open breaches |

Worst-case delay from transaction to portal is about 60 min plus the run time (about 2 min), plus however long the user waits to press Refresh: most pages do **not** poll (only freshness polls every 30 s).

---

## 11. How portal numbers are produced

All endpoints are under `/lbms/api`. Routes are in `api/routes_monitoring.py` unless noted.

| Portal item                                                            | Frontend                                                | API                                                                              | Backend                                                                      | Store                                                                               | Calculation                                                                                                                                             |
| ---------------------------------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Wallets evaluated** ("total wallets monitored")                      | `pages/Overview.tsx` `summary.customers.total/breached` | `GET /monitoring/summary`                                                        | `ReadModel.summary` `readmodel.py:982`                                       | Redis `x:…:s` zsets                                                                 | ZCARD of the union of index sets for selected periods (default: periods containing today). Counts wallets **with at least one result**, not all wallets |
| Rules count                                                            | Overview `summary.active_rules`                         | same                                                                             | `:1050`                                                                      | `g:rules`                                                                           | active, non-deleted rules (includes NO_LIMIT)                                                                                                           |
| Rule ledger                                                            | Overview `summary.rules[]`                              | same                                                                             | `:1009-1039`                                                                 | Redis                                                                               | per rule: wallets PASS/BREACHED; `evaluating` while a new version is not yet published                                                                  |
| **Open breaches KPI**                                                  | Overview `stats.open_now`                               | `GET /monitoring/breach-stats`                                                   | `MonitoringQueries.breach_stats` `dashboard.py:505`                          | **MySQL** `limit_breach`                                                            | `COUNT(*) WHERE state <> 'RESOLVED'` (excluding rules being purged)                                                                                     |
| Occurred / resolved in period, trend charts, by rule / KYC / direction | Overview charts                                         | same                                                                             | same `:547-605`                                                              | MySQL                                                                               | per business day; "occurred" = breaching transaction time, else the DAILY day, else detection time; ≤ 90 days                                           |
| Breaches list, open/resolved tabs                                      | `pages/Breaches.tsx`                                    | `GET /breaches`                                                                  | `ReadModel.breaches` `:1173`                                                 | Redis                                                                               | ZINTERSTORE of filter sets; date basis detected / occurred / resolved                                                                                   |
| Breach detail drawer                                                   | `components/BreachDrawer.tsx`                           | `GET /breaches/{id}`, `/transactions`                                            | `:1191,1207`                                                                 | Redis `breach:<id>`, `breachtx:<id>`                                                | as stored; reason sentence built in the browser                                                                                                         |
| Detection and resolution info                                          | drawer                                                  | same                                                                             | —                                                                            | —                                                                                   | `first_detected_at`, `last_detected_at`, `detection_count`, `resolved_by`, `resolution_note`, `resolved_at`, `events[]`                                 |
| Wallet search and list                                                 | `pages/Wallets.tsx`                                     | `GET /monitoring/wallets?q=`                                                     | `ReadModel.wallets` `:1060`                                                  | Redis `lex` (prefix, case variants)                                                 | worst status, highest utilization, rules breached                                                                                                       |
| Wallet results                                                         | `pages/WalletDetail.tsx`                                | `GET /monitoring/wallets/{id}`                                                   | `:1102`                                                                      | Redis                                                                               | current-month results + ≤ 100 breaches                                                                                                                  |
| **Daily and monthly usage**, balance at a time                         | WalletDetail usage cards                                | `GET /monitoring/wallets/{id}/summary`                                           | `ReadModel.wallet_summary` `:1135` → `WalletSummary.wallet` → `rule_figures` | Redis `lbms:wallet`                                                                 | DAILY reads today's field; others read `:M`. `usage`, `remaining` (may be negative), `breach_amount`, `status`                                          |
| Credit / debit totals                                                  | —                                                       | —                                                                                | —                                                                            | —                                                                                   | **NOT IMPLEMENTED** as a figure (only as rule usage and breach counts by direction)                                                                     |
| Transaction drill-down                                                 | WalletDetail                                            | `GET /monitoring/wallets/{id}/transactions?rule_id&period_start&qualifying_only` | `dashboard.py:379`                                                           | **live source** query by WalletID (index `findByWalletId`), cached in `lbms:portal` | per row: qualifies?, measure, running total, breaching?, `excluded_because`                                                                             |
| Past evaluations                                                       | WalletDetail                                            | `GET /monitoring/wallets/{id}/evaluations`                                       | `dashboard.py:607`                                                           | MySQL                                                                               | earlier months                                                                                                                                          |
| Date ranges before this month                                          | Overview / Wallets                                      | summary / wallets                                                                | `_historical` → `_history` `routes_monitoring.py:63-100`                     | MySQL (cached in `lbms:portal`)                                                     | same formulas as SQL                                                                                                                                    |
| Freshness / ingestion health                                           | `app/FreshnessIndicator.tsx`, `pages/Health.tsx`        | `/monitoring/freshness`, `/metrics`, `/health`, `/alerts`, `/runs`               | `freshness.py:256`, `metrics.py:79`, `main.py:287`                           | Redis `lbms:rm:status` + MySQL                                                      | lag = oldest "read until" point across active rule groups (`metrics.read_until`)                                                                        |

Refresh: freshness polls every 30 s; rules 60 s; alerts 60 s. Overview, Wallets, Wallet detail and Breaches refresh **only** when the user presses Refresh or a Rule Book change invalidates them (`frontend/src/lib/useApi.ts`, `app/session.tsx:96-108`).

### 11.1 Why the portal can differ from a direct SQL query on the source

1. **Status:** only `COMPLETED` counts; a raw query with `Status IN ('SUCCESS', …)` or no status filter differs.
2. **Rule conditions:** credit = Added Money / Added Money - Card Network only, excluding reversals; debit excludes Internal Transfer; categories are rule-specific.
3. **Business day:** IST `[00:00, 00:00)` on `TransactionDate`; a query on `UpdatedOn`, on UTC dates, or with `BETWEEN … 23:59:59` differs at the edges.
4. **Latency:** up to one hour (plus run time) behind; longer after an outage or during catch-up.
5. **Late changes:** status flips older than 3 days are not re-read without `admin backfill`.
6. **KYC:** the wallet's **current** KYC applies to the whole period; the source at transaction time may differ.
7. **Invalid `Amount` text** is excluded (but counted); SQL `CAST` would turn it into 0 or a partial number.
8. **Balance** = the highest single post-transaction balance of any card, not the sum across cards.
9. **Two "open breaches" numbers:** Overview reads MySQL; the Breaches page reads Redis. They differ until the next publish.
10. **Redis untrusted read** on wallet usage after a failed sync (`counters_current: false`).
11. **Drill-down cache:** up to 2 h old if a sync did not touch the wallet. It is invalidated per wallet after each sync (audit F-13 fixed).
12. **No refresh polling:** the page shows what was loaded when it was opened.

---

## 12. Worked numerical example (your table)

Wallet: Minimum KYC. All rows on one business day; **"SUCCESS" read as `COMPLETED`** (otherwise **nothing** counts, and every figure below is ₹0 / no result). Assume no other activity this month, and an opening balance of ₹0 so `RunningBalance` is 4,000 → 1,000 → 6,000 → 2,000.

| Time | Type | Category | Amount | Status | Qualifies for |
|---|---|---|---:|---|---|
| 09:00 | CREDIT | Added Money | 4,000 | COMPLETED | S2 (rules 7, 9), S4 (rule 6), S11 (rule 31) |
| 09:10 | DEBIT | Purchase | 3,000 | COMPLETED | S3 (rule 10), S4, S11 |
| 10:00 | CREDIT | Added Money | 5,000 | COMPLETED | S2, S4, S11 |
| 11:00 | DEBIT | Purchase | 4,000 | COMPLETED | S3, S4, S11 |
| 12:00 | DEBIT | Purchase | 2,000 | **FAILED** | **none**: excluded by `Status IN ('COMPLETED')` |

`Purchase` matches no QR, transfer or W2W rule, so rules 18, 20, 22, 24, 26 and 27 have no qualifying row and produce **no result** for this wallet. They are not shown as 0.

| Figure | Value | Rule | Limit | Result |
|---|---:|---|---:|---|
| Daily credit (Added Money) | 4,000 + 5,000 = **₹9,000** | 7 | 10,000 `>` | PASS; remaining ₹1,000; 90% |
| Daily debit | 3,000 + 4,000 = **₹7,000** (held in S3's day field) | — (rule 8 deleted) | — | **not evaluated** |
| Monthly credit | **₹9,000** | 9 | 10,000 | PASS; 90% |
| Monthly debit | **₹7,000** | 10 | 10,000 | PASS; remaining ₹3,000; 70% |
| Balance at a time | max(4,000, 1,000, 6,000, 2,000) = **₹6,000** | 6 | 10,000 | PASS |
| Largest single transaction | **₹5,000** | 31 | 1,00,000 `>=` | PASS |

**Breaches:** none. **Dashboard:** the wallet appears in Wallets with status PASS, 5 rules evaluated (6, 7, 9, 10, 31), and highest utilization 90%. Usage cards show the figures above.

*If one more Added Money ₹2,000 (COMPLETED) arrived at 13:00:* daily credit = ₹11,000 > ₹10,000 → **breach on rule 7** (day period, breach amount ₹1,000, breaching transaction = the 13:00 row). Monthly credit = ₹11,000 → **breach on rule 9** (month period). Balance = 2,000 + 2,000 = ₹4,000 → still PASS. Two OPEN breach records would exist after the next hourly run, and they stay OPEN even if a later reversal brings usage back under ₹10,000.

---

## 13. Database structure and relationships

```mermaid
erDiagram
  limit_rule_master ||--o{ limit_rule_audit : "rule_id (FK)"
  limit_rule_master ||--o| limit_rule_eval_state : "rule_id (FK, cascade)"
  limit_rule_master ||--o{ limit_breach : "rule_id (FK)"
  limit_rule_master ||--o| limit_rule_purge : "rule_id (FK)"
  limit_rule_master }o..o{ limit_signature : "computed signature (no FK)"
  limit_signature ||..o{ limit_day_aggregate : "signature (no FK)"
  limit_signature ||..o{ limit_agg_checkpoint : "signature (no FK)"
  limit_signature ||..o{ limit_eval_pending : "signature (no FK)"
  limit_rule_master ||..o{ limit_eval_result : "rule_id (no FK)"
  limit_wallet_kyc ||..o{ limit_eval_result : "wallet_id (no FK)"
  limit_breach ||--o{ limit_breach_event : "breach_id (FK, cascade)"
  limit_breach ||--o{ limit_breach_transaction : "breach_id (FK, cascade)"
  limit_breach ||..o| limit_breach_removal : "breach_id (after delete)"
  limit_resolution_job ||--o{ limit_resolution_job_item : "job_id (FK, cascade)"
  limit_resolution_job_item }o..|| limit_breach : "breach_id (no FK)"
  limit_eval_run ||..o{ limit_agg_checkpoint : "run_id"
  limit_eval_run ||..o{ limit_eval_result : "run_id"
  limit_eval_run ||..o{ limit_breach : "first/last_run_id"
  limit_eval_request }o..o| limit_eval_run : "run_id"
```

| Table | Stores | Primary key | Authoritative? | In Redis? |
|---|---|---|---|---|
| `limit_rule_master` | rules (JSON conditions), version, active, soft delete | `rule_id`; unique `rule_code`, `live_name` | ✔ | snapshot `g:rules` |
| `limit_rule_audit` | every change, REEVALUATE and PURGE | `audit_id` | ✔ | — |
| `limit_rulebook_state` | revision, evaluated/attempted revision | `id = 1` | ✔ | revision in `rm:active` |
| `limit_rule_eval_state` | version each rule's results reflect | `rule_id` | ✔ | `g:built` |
| `limit_signature` | rule-group definitions | `signature` | ✔ | — |
| `limit_day_aggregate` | per group/day/wallet totals (1.43 M rows) | `(signature, biz_date, wallet_id)` | ✔ | `lbms:wallet` hashes |
| `limit_agg_checkpoint` | what was read, when, how far | `(signature, biz_date)` | ✔ | — |
| `limit_eval_pending` | changes not yet evaluated | `(signature, biz_date, wallet_id)` | ✔ | — |
| `limit_wallet_kyc` | cached KYC | `wallet_id` | ✔ (copy of source) | `g:kyc` |
| `limit_eval_result` | latest result per rule/wallet/period (468 k) | `(rule_id, wallet_id, period_start)` | ✔ | current month in `g:wallet:*` |
| `limit_breach` | breaches (9,615) | `breach_id`; unique `breach_key` | ✔ | `breachrows`, `breach:<id>` |
| `limit_breach_event` | breach history | `event_id` | ✔ | inside `breach:<id>` |
| `limit_breach_transaction` | evidence rows | `(breach_id, transaction_id)` | ✔ | `breachtx:<id>` |
| `limit_breach_removal` | deleted breach ids (7 days) | `breach_id` | ✔ | used to unpublish |
| `limit_rule_purge` | rule-deletion jobs | `rule_id` | ✔ | — |
| `limit_resolution_job` / `_item` | bulk resolutions | `job_id` / `(job_id, breach_id)` | ✔ | — |
| `limit_eval_run` / `limit_eval_request` | runs / manual requests | `run_id` / `request_id` | ✔ | `rm:runs` |
| `limit_ingest_error` | failed source windows | `error_id` | ✔ | — |
| `limit_portal_outbox` | Redis refresh owed | `topic` | ✔ | — |
| `limit_alert` / `_event` | operational alerts | `alert_key` / `event_id` | ✔ | — |
| `limit_job_state` | daily KYC job | `job` | ✔ | — |
| `limit_field_value` | editor suggestions | `(field_name, field_value)` | ✔ | — |
| `limit_auth_user` | users and roles | `id` | ✔ | — |

**Migration history (what changed the schema):**

| # | Change |
|---|---|
| 001 | Rule Book |
| 002 | Monitoring tables |
| 003 | 10 seed rules |
| 004 | Wallet-only (customer_id dropped) |
| 005 | Conditions moved to a JSON column |
| 006 | Covering index |
| 007 | `covered_until` |
| 008 | PASS/BREACHED only, `breach_operator`, breach-amount columns, dead letters |
| 009 | Pending markers |
| 010 | Manual resolution only (OPEN/RESOLVED), outbox |
| 011 | Credit = Added Money only |
| 012 | 12 payment rules |
| 013 | Rule Book revision, RULES job |
| 014 | Breach incident identity, scope events, evidence freeze |
| 015 | Alerts |
| 016 | Bulk resolution |
| 017 | Breach per rule version, removal and purge |
| 018–019 | Local users, three roles |

---

## 14. Failure and recovery scenarios

| Failure | What happens | Portal impact | Recovery |
|---|---|---|---|
| Source replica down / slow | Connection errors retried twice; then the run fails, the day goes to `limit_ingest_error`, backoff starts | Last published data stays, with a header warning and an `ingestion_stale` alert after a while | Automatic when reachable; dead letter resolved |
| App stopped (PC off / sleep) | Nothing runs (single process) | Data ages; "No new data for a while" | On start: runs marked ABANDONED, catch-up per slice (1 day), KYC refresh if overdue |
| Crash between aggregate and evaluation | Aggregates and pending markers committed together | Briefly stale | Next run evaluates pending (migration 009) |
| Crash mid-evaluation | Each (rule, period) commits separately; pending kept until all are done | Some rules updated, others not | Next run; 02:00 consistency sweep repairs |
| Redis down | Engine uses MySQL; publish fails (`publish_failed`, alert) | **503** on summary, wallets, wallet detail, breaches, drawer; charts and metrics still work | When back: `synced_run` behind → rebuild; read model republished |
| Redis cleared | Detected on the next 5 s tick | 503 "being prepared" during the rebuild | `recover_if_missing` (audit F-15 fixed) |
| Redis full | `noeviction` → writes fail → publish fails | Old data stays | Free memory; next publish |
| Local MySQL down | Everything stops; scheduler loses its lock | Redis pages still render the last publish; resolutions fail | Automatic when back |
| Rule edited during a run | Version re-checked `FOR SHARE`; stale results discarded | — | RULES job |
| Resolution while Redis is down | MySQL commit + outbox marker | The resolve response says `portal_refreshed=false`; lists catch up later | Outbox drained each tick |
| Two app instances | Only the `GET_LOCK` holder evaluates; the Redis publish lock serialises publishers | — | — |
| Month rollover | Previous month still closed and reconciled (`ingest_start`) | The read model shows only the new month; earlier ranges served from MySQL | Untested in production until 1 Dec |

---

## 15. Audit findings mapped to the flow (status as of today's code)

### 15.1 Findings from the 30 Oct audit

| ID                                   | Where in the flow         | Status now                                                                                                                                                                                                                                | Evidence                                      |
| ------------------------------------ | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| F-01 month-end gap                   | Planner / pending / sweep | **Fixed in code**, not yet exercised (data starts 1 Nov)                                                                                                                                                                                  | `pipeline.py:107-112,538`; `planner.py:60-69` |
| F-02 zeroed figures on KYC change    | `sync_breaches`           | **Fixed** (304 SCOPE_CHANGED events live)                                                                                                                                                                                                 | `breaches.py:219-221,231-239`                 |
| F-03 duplicate breaches on rule edit | Rule change → breaches    | **Replaced by decision (017):** old-version current-month breaches are deleted and re-raised; canonical version comparison. Consequence: a breach Ops resolved this month is **deleted** and may reappear as a new OPEN one after an edit | `breaches.py:141-150`; `service.py:215-218`   |
| F-04 no bulk resolve                 | Resolution                | **Implemented** (016)                                                                                                                                                                                                                     | `monitoring/bulk.py`                          |
| F-05 no alerting, single host        | Operations                | **PARTIAL**: alerts exist (portal, `/api/health`, `/api/metrics`, log), **no outbound channel**; still one process on one PC (9 ABANDONED runs)                                                                                           | migration 015; `limit_eval_run`               |
| F-06 full breach republish           | Read model                | **Fixed** (watermark delta)                                                                                                                                                                                                               | `readmodel.py:322-406`                        |
| F-07 one permission                  | Auth                      | **Fixed** (admin / user / viewer)                                                                                                                                                                                                         | migration 019                                 |
| F-08 drawer stale after resolve      | Frontend                  | **Fixed** (uses the 200/409 body)                                                                                                                                                                                                         | `BreachDrawer.tsx:27,109-115`                 |
| F-09 empty past ranges               | Summary / wallets         | **Fixed** (MySQL history path)                                                                                                                                                                                                            | `routes_monitoring.py:63-100`                 |
| F-10 KYC hourly                      | KYC                       | **Fixed** (daily, plus new wallets); KYC semantics remain a **DECISION**                                                                                                                                                                  | `config.py:284-286`                           |
| F-13 drill-down lag                  | Portal cache              | **Fixed**                                                                                                                                                                                                                                 | `main.py:125`; `cache.py:138`                 |
| F-14 lag metric                      | Metrics                   | **Fixed**                                                                                                                                                                                                                                 | `metrics.py:48-76`                            |
| F-15 Redis cleared                   | Read model                | **Fixed**                                                                                                                                                                                                                                 | `readmodel.py:181-191`; `main.py:145`         |
| F-16 evidence overwritten            | Evidence                  | **Fixed** (`evidence_frozen_at`). 1,188 breaches have no `breaching_transaction_id`; cause **not traced** (capture backlog of 100 per run, or no crossing row)                                                                            | `breaches.py:347-408`                         |
| F-18 `/api/health` unauthenticated   | API                       | **Open**: no auth dependency; returns `source_problems` text, which can include connection error text                                                                                                                                     | `main.py:287-317`                             |
| F-19 dev mode exposure               | Auth                      | **Open**: `.env` `AUTH_MODE=dev`; guard checks `APP_HOST`, not the actual bind                                                                                                                                                            | `config.py:303-307`                           |
| F-20 unbounded drill-down            | API                       | **Open**: `limit` defaults to all rows, no maximum                                                                                                                                                                                        | `routes_monitoring.py:176-188`                |
| F-21 3-day lookback                  | Reconcile                 | **Accepted** business decision (30 Oct); changes later than 3 days are missed without a backfill                                                                                                                                          | `docs/ASSUMPTIONS.md` 3b                      |

### 15.2 New findings from this trace

| # | Where | Issue | Portal impact |
|---|---|---|---|
| N1 | Engine vs wallet summary | Two "remaining" definitions: clamped at 0 (`evaluate`) vs negative (`rule_figures`) | Lists show ₹0 remaining; wallet card shows −₹2,000 for the same breach |
| N2 | Breach amount | For `>=` rules, a breach exactly at the limit has breach amount ₹0 | Rule 31 breaches can show "₹0 over" |
| N3 | Open count | Overview KPI (MySQL) vs Breaches list (Redis) | Two numbers can disagree for up to one run |
| N4 | Read-model incremental publish | Not atomic across wallets | Brief mixed old/new rows during a publish |
| N5 | Source duplicates | No `TransactionID` de-duplication in aggregation; duplicate IDs would also fail the evidence insert on the PK (not caught → run fails) | Inflated usage / failed runs, **if** the source ever repeats an ID (not observed; PLAUSIBLE) |
| N6 | Long WalletID | > 64 characters silently skipped (log only) | Such wallets are never monitored; no alert |
| N7 | KYC | Current KYC applied to the whole period; a mid-month upgrade moves the whole month | Results flip between rule sets (**DECISION**) |
| N8 | Category strings | Exact `Added Money - Card Network` (ASCII hyphen) | A source variant with `–` would be missed |
| N9 | Rule coverage | No active Minimum-KYC daily debit limit (rule 8 deleted) or Completed-KYC daily top-up limit (rule 2 inactive) | Those limits are not monitored (**DECISION**) |
| N10 | AT_A_TIME | Max single-card balance, not the wallet total; rule 1 counts only balances after credits | Possible under-detection (**DECISION**, audit Q5) |
| N11 | Docs vs code | `docs/ARCHITECTURE.md:62` says reads fall back to MySQL when Redis is down (code: **503**); `docs/MONITORING_WORKFLOW.md:8` says catch-up is one hour per cycle (`.env`: 1440 min); `.env` keys `COUNTED_STATUS`, `EXCLUDED_CATEGORIES`, `CACHE_SECONDS`, … belong to the legacy `src/` app and are **ignored** by `backend/` | Misleading operations guidance |
| N12 | Performance | Every hourly run re-reads the **whole of today** for 11 groups (3 queries, about 12 s per 4 groups on a full day); a RULES job re-reads up to a month; capture is capped at 100 breaches per run | Run time grows with rule groups and through the day |
| N13 | Freshness | Most pages don't poll | Users may look at an hour-old page without knowing |

### 15.3 Timezone and month boundaries

Business day = IST; `TransactionDate` is naive IST (verified against the replica session, `engine/periods.py:3-8`); application timestamps are UTC. Windows are half-open, so a row at exactly 00:00:00.000000 belongs to the new day. Risk: if the replica's wall time ever stopped being IST, every window would shift.

---

## 16. Glossary

| Term | Meaning in LBMS |
|---|---|
| Business day / month | IST calendar day/month (`BUSINESS_TIMEZONE`), read as `[00:00, next 00:00)` on `TransactionDate` |
| Qualifying status | `QUALIFYING_STATUSES`, default `COMPLETED` |
| Signature / rule group | Hash of a rule's conditions + measure + kind + statuses; rules with the same signature share aggregates |
| Day aggregate | Per signature/day/wallet: count, sum, invalid count, max amount, max balance |
| Checkpoint | Record that a (signature, day) was read, when, and whether the day had ended |
| Catch-up slice | One block of missed time read per run after an outage (`CATCH_UP_SLICE_MINUTES`) |
| Reconcile | 02:00 run re-reading the last 3 days and checking results against aggregates |
| RULES job | Run started by a Rule Book change to re-evaluate the current month |
| Measured value | The number compared to the limit (sum, max amount or max balance) |
| Breach | Monitoring record for (rule, version, wallet, period) over the limit; OPEN until a user resolves it |
| Breach amount | `max(value − limit, 0)` |
| Evidence | Copied source rows behind a breach (`limit_breach_transaction`) |
| Read model | Redis copy of results and breaches the portal reads (`lbms:rm`) |
| Generation | One complete build of a Redis key set; switched atomically via `active` |
| Wallet summary | Redis day/month counters per wallet (`lbms:wallet`) |
| Outbox | MySQL marker meaning "Redis still needs this change" |
| UNMAPPED | Wallet whose KYC is missing or unknown; no rule applies |
| NO_LIMIT | Rule without a cap: aggregated, never evaluated |

---

## Answers to your ten questions

1. **Where does a transaction enter LBMS?** It never enters as a row. Its business day is summed per wallet by `SourceQueries.day_aggregation` and stored in `limit_day_aggregate` by `Pipeline.aggregate_day`.
2. **Counted vs ignored?** Only `COMPLETED` rows with a WalletID that match a rule's conditions (§5.2). Credit limits count only Added Money / Added Money - Card Network, without reversals. Debit limits count gross, excluding Internal Transfer.
3. **Daily and monthly usage?** DAILY = that day's `amount_sum`; MONTHLY = Σ of the month's days; per rule group, recomputed from the source each read.
4. **How are limits applied?** `measured > limit` (or `>=`) in `engine/evaluate.py`, for wallets whose current KYC is in the rule's scope.
5. **How does Redis store and update the numbers?** `lbms:wallet:g<gen>:<wallet>:<month>` hashes (day and month counters) and `lbms:rm:g<gen>:*` (results and breaches), rewritten from MySQL after each run. A new generation is built daily and on rule changes.
6. **How does the evaluator decide a breach?** Status BREACHED in `evaluate()`, then `sync_breaches` inserts or updates by `breach_key`.
7. **Where is the breach permanently stored?** MySQL `limit_breach` (+ `_event`, `_transaction`).
8. **How does it reach the portal?** `after_cycle → ReadModel.publish` → Redis → `/api/breaches`, `/api/monitoring/*` → React pages. Overview KPIs and charts read MySQL directly.
9. **Why can the portal differ from source data?** See §11.1: status, conditions, IST windows, hourly latency, 3-day lookback, current KYC, invalid amounts, cache and refresh.
10. **What happens on failures?** See §14. MySQL keeps everything; Redis is rebuilt; ingestion catches up after the app restarts. While Redis is down, the main pages return 503 rather than falling back.
