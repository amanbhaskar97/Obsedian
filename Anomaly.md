# Behavioural Anomaly Detection for LBMS — Research and Architecture Study

*Status: research and design only. Nothing in this document is implemented. Prepared 2026-11-12.*

Labels used throughout:

- **IMPLEMENTED**: exists in the LBMS code today.
- **PROPOSED**: a design recommendation from this study.
- **NOT AVAILABLE**: the data or capability does not exist.

Every figure marked *(measured)* came from read-only, bounded queries run for this study (see Appendix A). Every figure marked *(estimate)* is a projection.

---

## 1. Executive summary

**What we found**

1. **LBMS keeps no per-transaction data.** The pipeline reduces each business day to one row per wallet and rule signature (`limit_day_aggregate`). That is enough for limits. It is not enough for intraday behaviour such as bursts, 30-minute velocity, hour of day or repeated amounts. Behavioural detection therefore needs one new, narrow per-transaction read of the same windows LBMS already reads.
2. **The data supports per-wallet behavioural profiling well.**
   - The source holds 43 months of history (since 2023-04-01, ~126 M rows).
   - Of the wallets active on a given day, about **87 % have at least 20 active days and 30 completed transactions in the previous 180 days** *(measured on a sample of 300, ±4 pp)*.
   - Amounts are valid on every row checked, timestamps carry microseconds, and categories are populated.
3. **Ordinary behaviour is very bursty, so fixed absolute rules for velocity would flood Ops.**
   - On a typical day, 1,426 wallets top up ≥ ₹1,000 and spend ≥ 80 % of it within an hour.
   - For the median wallet, 64 % of the day's spending happens in its busiest 30 minutes.
   - 168 wallets make three or more identical payments within 10 minutes.
   - A wallet has to be compared with **its own history**, not with population-wide thresholds.
4. **Truly extreme bursts are rare, so they are cheap to alert on.**
   - Only 1 wallet in ~24,800 reached 35 transactions in 10 minutes on the sample day.
   - 9 wallets reached 20.
5. **There are no labels.** All 168 manually resolved breaches carry the same placeholder note, and there are no investigation outcomes. Any approach must start **unsupervised** and collect labels through an Ops feedback workflow.
6. **Network or graph detection is not supported by the current data.**
   - Pay-to-Friend debits cannot be linked to the receiving wallet: 0 of 176 matched through `TrxnRefId`.
   - Payee identifiers (VPA, mobile, IP, geolocation) exist, but they are personal data that LBMS deliberately does not read today.
7. **Per-wallet queries against the replica are too slow for profiling.** They cost about 0.9 s per wallet, so 62 k wallets would take ≈ 16 h. Profiles must be built from day-range scans (≈ 3–9 s per day, ≈ 15–30 min for 180 days) and then maintained incrementally in local MySQL.

**What we recommend building first (PROPOSED)**

Build **Option 1, statistical behavioural monitoring**, as a separate *Anomaly* stage that runs after each successful limit cycle. It has five parts:

- **Narrow transaction feed.** A slim per-transaction extract of the same source windows, with its own checkpoint and dead letter, so a failure never touches limit monitoring.
- **Daily features.** A local `anomaly_wallet_day` feature table, back-filled for 180 days by day-range scans.
- **Nightly profiles.** Per-wallet robust profiles (median/MAD of log-amount, hour and category histograms, burst and velocity quantiles), rebuilt every night with cohort shrinkage for thin histories.
- **Eight explainable detectors.** Amount, burst frequency, velocity, timing, category novelty, dormancy reactivation, near-limit repetition and failed bursts. Each is calibrated to a population rarity scale where every 20 points means "10× rarer". They are combined into one score, and severities are set from **Ops' alert capacity**, not from arbitrary cut-offs.
- **Shadow mode first.** Then a minimal triage page, so feedback starts accumulating.

**Isolation Forest** comes later, as one additional, explainable "multi-factor" detector. It is added only after 6–8 weeks of shadow running and Ops feedback show where the statistical detectors fall short. Autoencoders, LSTMs and graph models are **not recommended** for the current data, volume and labelling situation (§6–7).

---

## 2. Existing LBMS architecture assessment

### 2.1 Components (IMPLEMENTED)

| Stage | Code | What it does | Relevance to anomaly detection |
|---|---|---|---|
| Source access | [source/queries.py](../../backend/lbms/source/queries.py), [source/repository.py](../../backend/lbms/source/repository.py) | Parameterized SQL against the read replica. Sessions are `READ ONLY` with `max_execution_time`. Index hints `trxdate` / `findByWalletId` | **Reuse**: the session settings, index hints and amount validation (`AMOUNT_PATTERN`, `parse_amount`) |
| Day aggregation | `SourceQueries.day_aggregation` ([queries.py:67](../../backend/lbms/source/queries.py#L67)), `Pipeline.aggregate_day` ([pipeline.py:186](../../backend/lbms/monitoring/pipeline.py#L186)) | One indexed range scan per business day, `GROUP BY WalletID`, giving count, sum, invalid count, max amount and max balance per signature | **Cannot be reused for intraday features**: timestamps are aggregated away. The *window planning* can be reused |
| Planning and catch-up | [monitoring/planner.py](../../backend/lbms/monitoring/planner.py), `limit_agg_checkpoint` | Which days to read: today, the reconcile lookback (3 days), back-fill, and hourly catch-up slices | **Reuse the pattern** with a separate checkpoint |
| Late changes | `RECONCILE_LOOKBACK_DAYS=3`, `RECONCILE_AT=02:00` ([config.py:276-279](../../backend/lbms/config.py#L276-L279)) | Re-reads the last 3 days nightly | Anomaly features must follow the same lookback |
| Evaluation | [engine/evaluate.py](../../backend/lbms/engine/evaluate.py), `Pipeline.evaluate_rule_period` ([pipeline.py:321](../../backend/lbms/monitoring/pipeline.py#L321)) | PASS / BREACHED on capped rules only | **Do not extend.** Anomalies are not PASS/BREACHED |
| Breaches | [monitoring/breaches.py](../../backend/lbms/monitoring/breaches.py), migrations [002](../../backend/migrations/002_monitoring.sql), [010](../../backend/migrations/010_manual_breach_resolution.sql), [017](../../backend/migrations/017_breach_per_rule_version.sql) | `limit_breach` (OPEN/RESOLVED), events, contributing transactions, deterministic `breach_key` | **Reuse the patterns**: deterministic key, event history, evidence snapshot (`capture_transactions`, [breaches.py:347](../../backend/lbms/monitoring/breaches.py#L347)) |
| Scheduler | [monitoring/scheduler.py](../../backend/lbms/monitoring/scheduler.py) | One evaluator thread holding the MySQL `GET_LOCK('lbms:evaluator:<db>')`. Hourly INCREMENTAL, daily RECONCILE at 02:00, backoff, abandoned-run recovery | **Mirror** it for a separate anomaly worker with its own lock |
| Publish hook | `after_cycle` in [main.py:117](../../backend/lbms/main.py#L117), `Scheduler(...)` [main.py:177](../../backend/lbms/main.py#L177) | Publishes the read model after each cycle | Natural **trigger point** for the anomaly stage |
| Redis wallet summary | [wallet_summary.py](../../backend/lbms/wallet_summary.py) | `lbms:wallet:g<gen>:<wallet>:<YYYY-MM>`, a mirror of day aggregates | Day-level only, so not useful for intraday detection |
| Redis read model | [readmodel.py](../../backend/lbms/readmodel.py) | `lbms:rm:g<gen>:…` breach rows, sorted-set indexes, generation switch, outbox | **Reuse the pattern** for an anomaly read model |
| Portal | [frontend/src/app/nav.ts](../../frontend/src/app/nav.ts) and pages | Overview, Breach Monitoring, Wallet Explorer, Rule Book, History, Health, Docs | Add an "Anomaly Monitoring" item and a wallet "Behaviour" tab |
| Roles | migration 019 | `admin` / `user` / `viewer` | Admin configures detectors, user triages, viewer reads |

### 2.2 Constraints the design must respect

- LBMS only monitors. Nothing may block, delay or modify transactions.
- The 10 + payment-limit rules and their breach semantics (including migration 017's "a new rule version deletes running-month breaches") must stay untouched.
- MySQL is the source of truth. Redis is a rebuildable read model, and every portal read already tolerates a Redis outage.
- The replica is shared production infrastructure. Every read must be bounded by `TransactionDate` and paced.
- **Privacy by design.** [ARCHITECTURE.md](../ARCHITECTURE.md) states: "Only WalletID identifies a customer; no customer/member IDs, names, phone numbers or PANs are read." `Customer_view` contains names, address, city and gender. **None of those are needed here and none should be read.**
- **Hosting.** The PoC runs on a Windows workstation ([ASSUMPTIONS.md](../ASSUMPTIONS.md) #3e). Nightly profile builds and back-fills only run while it is on.

### 2.3 Current load *(measured)*

| Item | Value |
|---|---|
| Hourly INCREMENTAL run (today's window) | 8–11 s source read, ~170 s total on average |
| RECONCILE run | ~300 s |
| Local `limit_day_aggregate` | 1.44 M rows for 12 days × 11 signatures, 301 MB data + 188 MB index |
| Redis | 544 MB used (peak 974 MB), 175 k keys: `lbms:rm` 88 k, `lbms:wallet` 62 k, `lbms:portal` 25 k |
| Breaches | 9,528 OPEN, 168 RESOLVED (all MANUAL, one identical test note) |

Redis memory is the tightest shared resource. The anomaly design keeps its Redis footprint to a few tens of MB (§12).

---

## 3. Available transaction data assessment

Inspected on the replica (`omnicard_workspace`) using a full closed business day, **2026-11-11 (92,751 rows)**, plus column metadata. Identifiers were hashed inside SQL, and only aggregates were kept.

### 3.1 Field inventory

| Field | Available? | Source | Data quality (sample day) | Anomaly-detection use |
|---|---|---|---|---|
| Wallet ID | Yes | `Transaction.WalletID` | 100 % filled; unique in `Customer_view` | Entity key for all profiles |
| Customer ID | Partly (not used) | `Transaction.CustomerId` | 76.1 % filled | **Not used**, by privacy design; WalletID suffices |
| Amount | Yes | `Amount` (VARCHAR) | 0 invalid values; validated by `AMOUNT_PATTERN` | Amount, velocity and near-limit detectors |
| Amount incl. fees | Yes | `TotalTrxnAmount` | Differs only for Cash Withdrawal / Money Transfer | Optional |
| Transaction type | Yes | `TransactionType` | CREDIT / DEBIT only | Direction-specific profiles |
| Category | Yes | `TransactionCategory` | ~45 distinct values. **Inconsistent labels**: `Other` vs `Others`; reversals appear as separate categories (`QR Payment Rev`) | Category profile and novelty. Needs a normalisation map |
| Status | Yes | `Status` | 13 values seen, including **`IN-PROGRESS` and `MANUAL`, which are not in the documented list** | Failure-burst and success-rate detectors |
| Timestamp | Yes | `TransactionDate` DATETIME(6), IST | Microsecond precision | Bursts, velocity, timing, intervals |
| Last update | Yes | `UpdatedOn` | 98.9 % filled; 1.9 % updated > 1 h later | Late-arrival handling |
| Reference | Yes | `TrxnRefId` 93.2 %, `ReqId` 94.5 % | `TrxnRefId` links refunds to originals, **not** P2F debit to credit (0/176) | Evidence; refund pairing |
| Reversal / refund marker | Yes | `OriginalTransactionDate` | 2.3 % filled | Exclude from spend; separate refund-rate feature |
| Merchant | Narrow | `TransactionMerchant` 1.2 %, `TerminalId` 1.2 % | Only card-network categories (Shopping, Travel, Food, Cash Withdrawal) | Limited |
| Payee (beneficiary) | Yes, personal data | `PayeeVirAddress` 83.6 % (100 % on QR / Upi Pay debits); `PayeeMobileNumber` 100 % on P2F debits | Good fill where relevant | Counterparty novelty and fan-in. **Needs a privacy decision**; store only keyed hashes |
| Payer | Yes, personal data | `PayerVirAddress` 85.6 % | — | Sources of incoming funds. Same decision |
| Recipient name | Yes, personal data | `RecipientName` 97.9 % | Names | **Do not use** |
| Channel / method | Partly | `PayMode` 39 %, `PaymentSource` 66 %, `PayChannel` 1.9 %, `Mode` 2.8 % | Sparse and mixed vocabularies | `PayMode=upi` already used by rules; otherwise low value |
| Device ID | **NOT AVAILABLE** | — | No column | — |
| IP address | Yes, personal data | `UserIP` 71.5 % (100 % on QR / UPI Pay / P2F debits, ~2 % on Upi Receive) | 43.8 k distinct per day | "New IP for wallet" signal. **Needs a privacy decision** |
| Location | Yes, personal data | `GeoLocation` 68.3 % | Format not inspected | Possible "location jump". **Needs a privacy decision**; format to be verified |
| Balance after | Yes | `RunningBalance` 95.7 % | NULL on failed/cancelled rows and FASTag cards; **per card** | Drain-to-zero / pass-through features |
| Balance before | Derivable | `RunningBalance ∓ Amount` (per card, verified in DATA_AND_JOINS.md) | Same caveats | Same |
| Card | Yes | `CardID` 100 % | 3.7 % of active wallets used 2–3 cards | Multi-card context |
| Enterprise | Partly | `EnterpriseId` 24 % (540 distinct) | — | **Cohort key**: corporate or benefit wallets behave differently |
| KYC | Yes | `Customer_view.KycStatus` (cached in `limit_wallet_kyc`) | Current value only; no history | Cohort key |
| Onboarding date | Yes | `Customer_view.OnboardingDate`, `Wallet_techview.CreationDate` | 100 % filled in sample | Wallet age (cold start) |
| Risk category | Yes | `Customer_view.RiskCategory` | LOW 71 %, HIGH 16 %, MEDIUM 13 % (sample of active wallets) | Cohort key or context (see the circularity caution in §13) |
| Freeze / reactivation | Yes | `Customer_view.FreezeDate`, `ReactivationDate` | 3.3 % of sampled active wallets have one | **Possible weak label** for back-testing (reason unknown) |
| Velocity-check flag | Yes, unclear | `IsVelocityCheckApplicable` | Mixed semantics: `TRUE`, NULL, `AddMoneyFailedCheckNotApplicable` | Ask the owning team. Suggests upstream velocity controls exist |
| User type | NOT AVAILABLE in practice | `Customer_view.UserType` | 100 % NULL in sample | — |
| Holiday calendar | **NOT AVAILABLE** | — | No table or config; `BusinessCalendar` ([engine/periods.py](../../backend/lbms/engine/periods.py)) handles time zone and days only | Would need a business-maintained table |
| Investigation labels | **NOT AVAILABLE** | — | 168 manual resolutions, all with the same placeholder note | Must be created by the new workflow |

### 3.2 Data-quality issues

| Issue | Evidence | Treatment (PROPOSED) |
|---|---|---|
| Category synonyms | `Other` (355) and `Others` (33); `* Rev` and `*-REV` variants | A versioned category normalisation map in the anomaly config |
| Undocumented statuses | `IN-PROGRESS`, `MANUAL` (1 each) | Count as "non-final"; neither success nor failure |
| Late updates | 1.9 % of COMPLETED rows had `UpdatedOn` > 1 h after the transaction (sample day). DATA_AND_JOINS.md found ~3.7 % > 1 day and up to 14 days on another sample | Hourly re-read overlap, the 3-day reconcile, and scores that can change with an event (§8.6) |
| Reversals flip the original's status | Original debit becomes FAILED and a `Rev` credit appears | Count only COMPLETED; never treat a reversal credit as income; FAILED reversals feed the failure detector only after a short delay |
| Balances are per card | `RunningBalance` NULL for FASTag cards | Balance features use the highest card balance, as the existing AT_A_TIME rules do |
| Duplicates | Impossible (`TransactionID` is the primary key); 61 legitimate multi-part refund groups per day | Upsert by `TransactionID` |
| Personal data mixed into the table | Names, VPAs, IP, mobile numbers | Select explicit columns only; hash or omit |

---

## 4. Data-quality and historical coverage report

| # | Question | Answer |
|---|---|---|
| 1 | Historical depth | `Transaction` spans **2023-04-01 → now** (43 months). ~126 M rows, 99 GB data + 110 GB index *(information_schema estimate)*. Local LBMS holds only **2026-11-01 → 11-12** after the 2026-11-04 wipe, and keeps 100 days by design (`RESULT_RETENTION_DAYS`) |
| 2 | Unique wallets | 62,052 wallets transacted 2026-11-01 → 11-12; 24,799 had a COMPLETED transaction on 2026-11-11. `Customer_view` has ~2.4 M customers (DATA_AND_JOINS.md). All-time distinct transacting wallets were **not measured**, because that needs a full scan |
| 3 | Daily and monthly volume | 88.5 k – 122 k rows/day in Oct–Nov 2026 (≈ 3.1–3.3 M/month). Sample day: 87,387 COMPLETED (61,330 debit, 26,057 credit). Mid-month one-day samples rose from ~82 k (Nov 2023) to ~100–119 k (2026) |
| 4 | Amount distribution (COMPLETED) | **Debit**: p50 ₹100, p75 ₹421, p90 ₹1,500, p95 ₹2,700, p99 ₹7,900, p99.9 ₹25,000, max ₹1,00,000. **Credit**: p50 ₹260, p90 ₹2,900, p99 ₹20,000, max ₹1,90,000. Heavily right-skewed, so **model log(amount)** |
| 5 | Frequency per wallet | Per active wallet-day: p50 2, p90 8, p99 16, p99.9 29, max 104. Over the prior 180 days (sample of active wallets): p50 250 transactions on 83 active days |
| 6 | Regular vs irregular | Over 1–11 Nov, 21 % of wallets were active on only 1 day, 5.7 % on all 11, and 23 % on ≥ 8 days |
| 7 | Variation between customers | Coefficient of variation of daily spend per wallet (≥ 6 active days): median 1.37, p90 2.06. Very volatile, so **daily-sum z-scores are unreliable; use quantiles and log scales** |
| 8 | Common categories | Debits: **QR Payment 85 %**, Upi Pay 7.8 %, Recharge 2 %, Convenience Fee 1.8 %. Credits: **Upi Receive 68 %**, Added Money 19 %, QR Payment Rev 5 %, FASTag Add Money 3.5 % |
| 9 | Temporal patterns | Peak 17:00–19:00. 00:00–05:00 holds 4.6 % (weekdays) to 5.5 % (weekends) of activity. **Hour 00 has a distinct spike** (18 k vs 11 k at 01:00), probably scheduled or system transactions. Sundays carry 8–12 % less volume. Seasonality cannot be established from single-day monthly samples (77 k–124 k) and needs a dedicated back-fill study |
| 10 | Baseline sufficiency | Of wallets active on a given day: 90 % have ≥ 10 active days and ≥ 20 transactions in the prior 180 days; **87 % have ≥ 20 days and ≥ 30 transactions**; 81 % have ≥ 30 days and ≥ 50 transactions (n = 300, 95 % CI ≈ ±4 pp). Wallet age: p10 61 days, median 628 days. **~10 % of active wallets need cohort-based (cold-start) handling** |

### 4.1 Behavioural facts that shape the design *(measured, 2026-11-11)*

| Observation | Value | Design consequence |
|---|---|---|
| Max completed transactions in any 10 minutes per wallet | p99 6, p99.9 15, max 40. 72 wallets ≥ 10, **9 ≥ 20, 1 ≥ 35** | Extreme bursts are rare, so a high-precision burst detector is cheap |
| Same in 60 minutes | p99 8, p99.9 21; 28 wallets ≥ 20 | — |
| Share of the day's debit in the busiest 30 minutes | p10 39 %, **median 64 %**, p90 97 % | "Most of the day's spend in 30 min" is normal. Compare with the wallet's own *daily* norm instead |
| Credit ≥ ₹1,000 then ≥ 80 % debited within 60 min | **1,426 wallets/day** | Top-up-then-pay is the prepaid norm. Flag pass-through only relative to the wallet's history or with other evidence |
| ≥ 3 identical-amount debits within 10 min | 168 wallets/day | Likely canteen, metro or repeated merchant payments, so a weak signal on its own |
| Wallets with any failed / rejected / exception | 1,862; 99 with ≥ 5, 16 with ≥ 10 | Failure bursts are a usable, low-volume signal |
| Activity only between 00:00 and 05:00 | 479 wallets (1,853 with any) | Night activity is common enough to require per-wallet timing profiles |
| QR / UPI debits ₹450–500 vs ₹500–550 | 2,182 vs 469 | **Confounded by round ₹500 payments.** Near-limit detection must exclude exact round values and apply only to wallets the rule covers (MINIMUM KYC) |
| Debit counterparties per wallet-day | p50 1, p99 10, max 49 | Fan-out is measurable if payee hashing is approved |
| Payees paid by ≥ 20 distinct wallets in a day | 36 (out of 47 k payees) | Mostly large merchants. Beneficiary fan-in needs a "newness" condition |
| Per-wallet history query on the replica | **~0.9 s per wallet** (`findByWalletId`, 180 days) | Never build profiles wallet by wallet from the source |
| One day's slim row fetch (12 columns) | **2.6 s** for 92.8 k rows | Day-range extract is cheap |

---

## 5. Types of anomalies we can detect

Detectors are listed with their data needs, using the exact fields from §3. "Ops value" and "complexity" are this study's judgements.

### A. Unusual transaction amount — **feasible now**

- **Detects:** a single transaction far above the wallet's own normal size for that direction and category group.
- **Data:** `Amount`, `TransactionType`, normalised category, wallet profile (log-amount median and MAD, p95, max).
- **Method:** robust z on the log scale, `z = (ln a − med_ln) / (1.4826 · max(MAD_ln, MAD_floor))`, plus the ratio to the wallet's 90-day maximum. Compare against similar wallets (cohort) when history is thin.
- **Example:** a wallet whose debits are ₹500–1,000 (median ₹700) pays ₹8,000, giving a robust z of 6.6 and a ratio of 11×.
- **False positives:** annual payments (insurance, fees, travel), festival purchases, first top-up after KYC upgrade.
- **Ops value:** high, and easy to explain. **Complexity:** low.

### B. Unusual transaction frequency (bursts) — **feasible now**

- **Detects:** more transactions in 1, 5, 10 or 60 minutes, or in a day, than the wallet's history supports.
- **Data:** timestamps of COMPLETED transactions (and separately all attempts); the profile's p99 of "max count in 10 min per active day" and its hourly rate.
- **Method:** sliding-window maximum count, compared with the wallet's historical quantile. Tail probability under a Poisson / negative-binomial model at the wallet's rate for that hour, with an absolute floor (for example ≥ 8 in 10 minutes) so that a wallet with a tiny rate is not flagged for 3 transactions.
- **Example:** 4 per day normally, then 35 in 10 minutes. Observed population frequency is ~1 wallet in 25 k per day.
- **False positives:** bulk merchant collections, metro or toll sequences, app retries (when counting attempts).
- **Ops value:** high. **Complexity:** low.

### C. Unusual spending velocity — **feasible now**

- **Detects:** money moved in a short window that is large *relative to the wallet's normal daily or monthly volume*.
- **Data:** COMPLETED debit amounts with timestamps; profile quantiles of daily debit and of "max 30-minute debit".
- **Method:** rolling 30- and 60-minute sums. `velocity_ratio = sum_30m / max(p95_daily_debit, floor)`. Acceleration: the share of the trailing 30-day spend that occurred in the last 24 h, compared with the wallet's own historical distribution of that share.
- **Example:** normally ₹2,000 per day, then ₹15,000 in 30 minutes, a ratio of 7.1.
- **False positives:** monthly bill-pay day, rent, salary-day spending (the absolute 30-minute share is *not* used; see §4.1).
- **Ops value:** high. **Complexity:** low–medium.

### D. Unusual timing — **feasible, with care**

- **Detects:** activity at hours the wallet almost never uses.
- **Data:** a 24-bin hour histogram per wallet (smoothed and circular), plus weekday/weekend split.
- **Method:** a Dirichlet-smoothed probability of the hour, blending wallet and cohort counts with ±1 h circular smoothing. Surprise = −log₂ P(hour). Scored only when the wallet has ≥ 30 transactions of history. Holidays: **NOT AVAILABLE** until a calendar table exists; weekday/weekend is used instead.
- **Example:** 0 of 140 transactions between 00:00 and 05:00 in 90 days, then a transaction at 02:10.
- **False positives:** the system-driven hour-00 spike, travel, shift workers. **Timing alone should never exceed MEDIUM**; it acts as a corroborating signal.
- **Ops value:** medium. **Complexity:** low.

### E. Unusual category — **feasible now**

- **Detects:** a category the wallet has not used, or a sharp change in category mix.
- **Data:** normalised category counts per wallet over the lookback.
- **Method:** smoothed `P(category | wallet)` for novelty. Jensen–Shannon divergence between the last-7-day and the 90-day category mix for drift. A business-maintained list of **sensitive categories** (for example Money Transfer, Withdraw Balance, Cash Withdrawal, Pay to Friend) raises the score.
- **Example:** after months of QR payments only, three Withdraw Balance debits in one day.
- **False positives:** new product launches, which make many wallets "new" to a category on the same day. A population-novelty guard handles this (§9.6).
- **Ops value:** medium–high. **Complexity:** low.

### F. Unusual transaction patterns

| Pattern | Feasible? | Method (PROPOSED) | Main false positive |
|---|---|---|---|
| Similar amounts in quick succession | Yes | ≥ k debits within ±2 % of each other in 10 min, relative to the wallet's history of such runs | Canteen or metro (168 wallets/day) |
| Repeated just below configured limits | Yes, reading the Rule Book read-only | Count of qualifying transactions in `[0.9·L, L]` for SINGLE_TRANSACTION rules covering the wallet's KYC, excluding exact round values, over 24 h and 7 days, versus the wallet's history | Round-number payments |
| Rapid debit after large credit | Yes | Pass-through ratio (debited ÷ credited within 60 min) compared with **the wallet's own** historical ratio, combined with credit size versus profile | Normal top-up-and-pay (1,426/day) |
| Unusual credit/debit ratio | Yes | Weekly money-in ÷ money-out versus the wallet's history (log ratio, robust z) | Savings behaviour |
| Repeated failed transactions | Yes | Failures in 30 min versus history; failure rate today versus 90-day rate | Bank or UPI outages (population-wide spike guard) |
| Sudden change in success rate | Yes | Beta-binomial test of today's failure rate against the wallet's prior | As above |
| Unusual sequences of types | Partly | Category-transition novelty (first-order Markov); a long-term candidate | High noise |
| Activity after long inactivity | Yes | `days_since_last_active ≥ 90` (configurable) **and** first-day volume ≥ the wallet's historical p90 or the cohort p95 | Returning seasonal users |
| More counterparties or beneficiaries | **Only with a privacy decision** | Distinct new payee hashes per day versus history | Shopping sprees |

### G. Collective and network anomalies — **not recommended now**

- **Wallet-to-wallet graph: NOT AVAILABLE.** P2F debits do not share `TrxnRefId` with their credit (0/176). Linking them through `PayeeMobileNumber` would need mobile-to-wallet resolution from customer PII, which conflicts with LBMS's privacy design.
- **Common beneficiary (fan-in): possible later**, if hashing `PayeeVirAddress` is approved. It would flag a payee that is *new* to ≥ N wallets within 24 h, excluding established merchants. This detects many wallets newly paying the same VPA, a mule-collection pattern.
- **Wallet clusters behaving similarly:** feasible as a by-product of features (for example many young wallets with identical top-up-and-drain patterns in the same hour). Requires Phase 4 ML and Ops capacity.

Graph-based detection (for example GNNs on transaction graphs, cf. Weber et al. 2019) is **not recommended**: relationships cannot be mapped reliably from the available data.

---

## 6. Financial anomaly-detection research

### 6.1 What the literature establishes (research evidence)

- **Profiling against the entity's own history works, and aggregation features carry most of the signal.**
  - Bolton & Hand's review (2002) frames behavioural fraud detection as "break-point" and "peer-group" analysis: compare an account with its own past and with similar accounts.
  - Whitrow et al. (2009) showed that transaction aggregation over time windows improves detection over single-transaction features.
  - Bahnsen et al. (2016) added periodic (time-of-day) features modelled with a von Mises distribution, because time of day is circular.
- **Robust statistics beat mean ± k·σ for outliers.** Leys et al. (2013) recommend median ± 2.5–3 MAD because the standard deviation is itself inflated by outliers. This matters here: daily spend has a median CV of 1.37.
- **EWMA and CUSUM control charts** (Roberts 1959; Page 1954; Lucas & Saccucci 1990) are standard for detecting shifts in a monitored rate. They suit "behaviour change while within limits".
- **Unsupervised ML.**
  - Isolation Forest (Liu, Ting & Zhou 2008) isolates anomalies with random splits in O(n log n), with small memory use.
  - Random Cut Forest (Guha et al. 2016) is a streaming variant.
  - LOF (Breunig et al. 2000) is density-based and scales poorly beyond ~10⁵ points without approximate neighbours.
  - One-Class SVM (Schölkopf et al. 2001) is kernel-based, sensitive to scaling and hyper-parameters, and roughly O(n²) in training.
- **Deep methods.**
  - Autoencoders and LSTM-based detectors (Malhotra et al. 2015; reviewed in Pang et al. 2021 and Ruff et al. 2021) model complex sequences.
  - In fraud they are most effective when *supervised* sequence models are trained on labels (Jurgovsky et al. 2018).
- **The fraud-specific surveys** (Hilal et al. 2022; Lucas & Jurgovsky 2020) agree on three points. Labels are scarce and delayed. Class imbalance makes accuracy meaningless. Concept drift requires continual updating (Dal Pozzolo et al. 2014; 2018).
- **Evaluation.**
  - Precision-recall analysis is preferred to ROC on imbalanced data (Saito & Rehmsmeier 2015).
  - Practitioner work measures **precision@k**, with k equal to investigators' daily capacity (Le Borgne et al. 2022).
  - Unsupervised detectors are hard to compare without ground truth (Campos et al. 2016).

**Caveat.** Published accuracy figures (for example Isolation Forest AUCs on the public European credit-card dataset) come from different data, label definitions and fraud rates. **They are not a predictor of LBMS performance** and are deliberately not quoted as such.

### 6.2 Regulatory context (to confirm with Compliance)

LBMS monitors RBI-regulated prepaid wallets. RBI's Master Direction on Prepaid Payment Instruments (27 Aug 2021) requires a fraud risk-management framework. A draft replacement Master Direction was published in 2026 (comments were due May 2026). Secondary commentary mentions risk-based transaction monitoring and velocity checks. **This study has not verified the exact current wording.** Compliance should confirm whether anomaly findings feed any regulatory reporting process (for example STR to FIU-IND). If they do, the retention and audit requirements in §11 may need to be stricter.

---

## 7. Comparison of algorithms

| Method | Data required | Advantages | Limitations | Training | Inference cost | Suitability for LBMS |
|---|---|---|---|---|---|---|
| Moving average / rolling baseline | Per-wallet daily series | Trivial, explainable | Mean is outlier-sensitive; ignores volatility | None | O(1) per wallet | Use as a feature, not a detector |
| Z-score (mean/SD) | Same | Familiar | Inflated by outliers; assumes symmetry. Spend is log-normal-ish with CV ≈ 1.4 | None | O(1) | **Avoid**; use the robust version |
| **Median / MAD (log scale)** | Per-wallet amounts (histogram) | Robust, explainable ("8× the usual") | Needs about 20+ observations; MAD can be 0 for constant payers, so a floor is required | None (profile build) | O(1) | **Core of Phase 2** |
| Percentile thresholds | Per-wallet or population distributions | No distribution assumption | Needs history for extreme percentiles | None | O(1) | **Core**: for burst and velocity quantiles and score calibration |
| **EWMA / CUSUM** | Daily series | Detects gradual shifts and level changes | Lag; tuning λ | None | O(1) incremental | **Core** for "pattern changed within limits" (D8) |
| Rolling-window counts and sums | Timestamped transactions | Captures bursts and velocity | Needs per-transaction data (new feed) | None | O(n) per wallet-day | **Core** |
| Isolation Forest | Feature vectors (wallet-day) | Multivariate, fast, low memory. Explainable via path depth or TreeSHAP | Axis-parallel bias; scores not calibrated; needs feature engineering | Periodic (seconds) | ~µs per row | **Phase 4**, as one detector |
| Local Outlier Factor | Feature vectors | Local density | O(n²) without approximate neighbours; unstable in high dimensions | Per batch | High | Not recommended |
| One-Class SVM | Feature vectors | Smooth boundary | Poor scaling; hyper-parameter sensitive; opaque | Expensive | Medium | Not recommended |
| Clustering-based (k-means / GMM distance) | Feature vectors | Peer-group discovery | Cluster count choice; unstable | Periodic | Low | Optional, for cohorts later |
| Random Cut Forest | Streams | Streaming updates | Mainly managed-service implementations (AWS); LBMS is hourly batch | Online | Low | Not needed (no streaming) |
| Autoencoder | Many features, lots of data | Non-linear | Opaque; needs ML infrastructure, tuning and monitoring; hard for Ops to trust | Heavy | Medium | Not justified now |
| LSTM sequence model | Long per-wallet sequences, ideally labels | Sequence patterns | Labels absent; costly; drift; opaque | Heavy (GPU helpful) | Medium–high | Not justified now |
| Graph / GNN | Reliable entity links | Rings and mules | **Links unavailable** (§5G) | Heavy | High | Not supported by data |

---

## 8. Recommended detection architecture

### 8.1 Options compared

| | Option 1: Statistical behavioural monitoring | Option 2: Unsupervised ML | Option 3: Hybrid |
|---|---|---|---|
| Architecture | Slim feed → wallet-day features → nightly profiles → 8 rule-like detectors → calibrated scores | Same features → Isolation Forest on wallet-day vectors → score | Option 1 plus IF as one extra detector; sequence models only where justified |
| Infrastructure | Existing Python, MySQL and Redis; no new services | Adds `scikit-learn` and a model artefact store (MySQL BLOB or file) | As Option 2 |
| Development effort *(estimate)* | 5–7 person-weeks backend, 3–4 portal | +3–4 person-weeks on top of the feature pipeline | Option 1 + 3–4 person-weeks |
| Benefits | Every alert explains itself in Ops' language; deterministic and testable; calibration by alert budget | Finds unusual *combinations* nobody wrote a detector for | Best coverage once labels exist |
| Limitations | Only catches what the detectors encode | Scores hard to explain; unstable without labels; needs drift monitoring | More moving parts |
| Scalability | O(wallets) per hour; seconds | Training in seconds at 25 k–5 M rows | Same |
| Redis / DB impact | ~1–2 GB MySQL (180 days of features); ~10–30 MB Redis | Plus model versions (KB–MB) | Same |
| Maintenance | Quarterly threshold review | Retraining, drift monitoring, version governance | Both |
| Fit for LBMS today | **High** | Medium, because there are no labels to validate it | **Target end-state** |

**Recommendation.** Start with **Option 1** and design the feature store so that **Option 3** is a one-detector addition. The reasons:

1. Without labels, ML scores cannot be validated, while statistical detectors can be validated by synthetic injection and Ops review (§15).
2. Ops must understand every alert without ML knowledge (§10).
3. Volume is modest (~25 k active wallets/day, ~90 k transactions/day), so simple methods are fast enough by orders of magnitude.

### 8.2 Detection timing (PROPOSED)

- **After ingestion, as a batch, once per limit cycle (hourly).** Real-time per-transaction detection is impossible because LBMS ingests hourly from a replica, and it is unnecessary because LBMS never enforces.
- Detection latency therefore equals the limit-monitoring latency (≤ ~1 h + ~3 min). The interval could drop later via `MONITOR_INTERVAL_SECONDS`.
- **Two detection grains:**
  - **Episode-level (intraday):** bursts, velocity, amount, timing, category and failures within a window. Run every hour over transactions new since the last run, plus a 2-hour overlap.
  - **Wallet-day / wallet-week level:** drift, dormancy reactivation, credit/debit ratio, near-limit repetition and IF. Run after the nightly reconcile, on closed days.

### 8.3 Placement relative to the existing pipeline

The existing day aggregation (`GROUP BY WalletID`) discards timestamps. Replacing it with a row fetch would change the limit path, which is **rejected** to protect limit monitoring. Instead, the anomaly worker:

- **reuses** `BusinessCalendar.source_window`, the read-only `SourceRepository` session, the index hint, amount validation, the dead-letter pattern, the run log and the scheduler-lock pattern;
- **adds one narrow read** of the same window: 12–14 columns, ≈ 2.6 s per full day *(measured)*, ≈ 0.2–0.5 s for an hourly increment. This is the only duplicated source access, and it is far cheaper than per-wallet lookups;
- **runs as a separate thread with its own MySQL named lock** (`lbms:anomaly:<db>`). It is woken by `after_cycle` after a *successful* limit cycle, and its failures are recorded in `anomaly_run` without ever affecting `limit_eval_run`.

```mermaid
flowchart TB
  subgraph SRC["Read replica (read-only)"]
    T[(Transaction<br/>trxdate index)]
    CV[(Customer_view<br/>KycStatus, OnboardingDate, RiskCategory only)]
  end
  subgraph LIMIT["IMPLEMENTED: limit monitoring (unchanged)"]
    P1[planner + aggregate_day<br/>GROUP BY wallet] --> A1[(limit_day_aggregate)]
    A1 --> E1[evaluate_rule_period] --> B1[(limit_breach …)]
    B1 --> RM1[readmodel lbms:rm]
  end
  subgraph ANOM["PROPOSED: anomaly stage (separate lock, separate failures)"]
    X1[slim extract<br/>same windows, own checkpoint] --> BUF[(anomaly_txn_buffer<br/>≈4 days)]
    BUF --> F1[wallet-day features] --> WD[(anomaly_wallet_day<br/>180 d)]
    WD --> PR[nightly profile build<br/>as-of D-1] --> PF[(anomaly_wallet_profile<br/>+ cohort priors)]
    BUF --> DET[detectors: episode + daily]
    PF --> DET
    DET --> SC[calibrate · combine · severity · reasons]
    SC --> FD[(anomaly_finding + detectors<br/>+ evidence + events)]
    FD --> RM2[readmodel lbms:an]
  end
  T --> P1
  T --> X1
  CV -. KYC cache reuse .-> F1
  B1 -. read-only link .-> SC
  RM1 --> API[FastAPI /api/monitoring/*]
  RM2 --> API2[FastAPI /api/anomaly/*]
  API --> UI[Portal]
  API2 --> UI
```

### 8.4 Back-fill (PROPOSED)

- Read 180 closed days with day-range scans of the slim columns: ≈ 180 × (3–9 s + 0.5 s pause), roughly **15–30 minutes of replica time**. Spread it over off-peak hours (00:30–06:00 IST, the quietest period in §4).
- Never use per-wallet back-fill: 62 k × 0.9 s ≈ 16 h.
- Feature rows are computed per day and written in one transaction per day. A checkpoint table, mirroring `limit_agg_checkpoint`, makes it resumable.

### 8.5 Duplicate prevention

- **Transactions:** upsert by `TransactionID` (the source primary key).
- **Findings:** deterministic `finding_key = sha256(detector_family | wallet_id | episode_anchor | detector_set_version)`. The anchor is the window start floored to 30 minutes for episode detectors, or the business date for daily detectors. This mirrors `breach_key`.
- **Overlapping windows:** an hourly re-run that sees the same burst extends or updates the same finding (event `SCORE_CHANGED`) instead of creating a new one.
- **Consolidation:** findings for the same wallet whose windows overlap or fall within 60 minutes of each other merge into one *case*: one row, several detector rows.

### 8.6 Late-arriving and changed transactions

- Each hourly run re-reads `[watermark − 2 h, now)`. The nightly run re-reads the last `RECONCILE_LOOKBACK_DAYS` (3) days, as limits do.
- A changed transaction recomputes that wallet's features for the affected day and re-scores open episodes.
- A finding is **never silently deleted.** If the evidence disappears (for example a debit is flipped to FAILED by a reversal), the score is recomputed and an `EVIDENCE_CHANGED` event is written. If the score drops below LOW, the finding gets the system status `WITHDRAWN`, visible in history and never applied to findings an Ops user has already actioned.

### 8.7 Profile rebuild and versioning

- Profiles are rebuilt nightly after the reconcile, **as of D−1** (strictly from days before the day being scored, so there is no leakage).
- A full rebuild runs from `anomaly_wallet_day` in local MySQL only (minutes). A feature-definition change triggers a re-back-fill of `anomaly_wallet_day`.
- Each finding stores `detector_set_version` and `profile_built_at`. Detector configuration lives in a versioned **Anomaly Rule Book** (§10) with an audit trail, like `limit_rule_audit`.

### 8.8 Redis failure

Anomaly detection never reads Redis for decisions: profiles are bulk-loaded from MySQL each run (~65–100 k rows, ≈ 50–100 MB in process). Only the read model lives in Redis. On an outage, publishing is retried through an outbox, as `limit_portal_outbox` does, and the portal shows the same banner and 503 behaviour as today.

---

## 9. Wallet behavioural profiling design

### 9.1 Lookback windows

| Window | Median active wallet would have *(from §4)* | Pros | Cons |
|---|---|---|---|
| 30 days | ~14 active days / ~40 transactions | Fast to adapt | Too thin for timing, category and tail quantiles |
| **90 days (recommended primary)** | ~40 active days / ~125 transactions | Enough for medians, MADs and hour histograms; adapts within a quarter | Misses annual seasonality |
| 180 days (fallback) | ~83 days / ~250 transactions | Needed for sparse wallets (p10: 12 active days in 180) | Slow to adapt |
| 13 months | — | Same-season comparison (festivals) | 2× storage; only when seasonality is proven |

**Recommendation:**

- Use a **90-day primary profile, weighted with a 30-day half-life**, so recent behaviour counts more. Fall back to **180 days** where the 90-day support is below minimums.
- Keep a separate **14-day short profile** for drift comparison.
- Validate this choice in Phase 2 back-tests: alert stability and synthetic-scenario recall for 30/90/180 days.

### 9.2 Profile metrics

All metrics are per wallet. "Per category" means per normalised category group (QR/UPI pay, bill/recharge, transfer-out, top-up, receive, other); there are about six groups, to keep support adequate.

| Metric | Calculation | Lookback | Per category? | Updated | Stored in | Missing history |
|---|---|---|---|---|---|---|
| Median and MAD of ln(amount), debit and credit | From merged 32-bin log-amount histograms (bin width ≈ 0.35 ln units, ₹1 → ₹10 lakh) | 90 d (180 d fallback) | Yes (groups) | Nightly | MySQL profile | Cohort prior, shrinkage weight `n/(n+20)` |
| p95 and max amount | Histogram quantile; exact max kept separately | 90 d | Yes | Nightly | MySQL | Cohort p95 |
| Typical daily debit / credit | Median and p95 of daily sums over **active** days, plus active-day rate | 90 d | No | Nightly | MySQL | Cohort |
| Typical daily count | Median and p95 of daily counts on active days | 90 d | No | Nightly | MySQL | Cohort |
| Short-window velocity | p95 and p99 of per-day "max count in 10 min" and "max debit in 30 / 60 min" | 90 d | No | Nightly | MySQL | Cohort |
| Hour-of-day distribution | 24-bin counts, circularly smoothed (±1 h), Dirichlet prior from cohort (α = 5) | 90 d | No | Nightly | MySQL (24 × SMALLINT) | Cohort distribution |
| Weekday / weekend share | Counts | 90 d | No | Nightly | MySQL | Cohort |
| Category distribution | Counts per normalised category, Dirichlet-smoothed | 90 d (+ 180 d novelty memory) | — | Nightly | MySQL JSON | Cohort |
| Transaction interval | Median and p90 of inter-transaction gaps on active days; days since last active | 90 d | No | Nightly; *last active* hourly | MySQL | — |
| Credit/debit ratio | Weekly money-in ÷ money-out (log), median and MAD | 90 d | No | Nightly | MySQL | Cohort |
| Pass-through ratio | Share of credits ≥ ₹1,000 that are ≥ 80 % spent within 60 min | 90 d | No | Nightly | MySQL | Cohort (high by default: the norm) |
| Failure rate | Failed ÷ attempts (beta prior) | 90 d | No | Nightly | MySQL | Cohort |
| Near-limit rate | Count in `[0.9L, L)` per applicable rule | 90 d | Per rule | Nightly | MySQL | 0 |
| EWMA of daily debit and count | λ = 0.1 (≈ 20-day memory), plus CUSUM statistic | Continuous | No | Daily | MySQL | Start at the cohort median |
| Support | Transactions, active days, first-seen date, wallet age | — | — | Nightly | MySQL | Drives **confidence** |

**Cohorts** (PROPOSED key: KYC × wallet-age band (< 60 d, 60–365 d, > 1 y) × EnterpriseId present × dominant category group) are computed nightly from the same table: about 50–100 rows. Whether `RiskCategory` belongs in the cohort key is an **open decision**. It is useful context, but using it would make "HIGH risk" wallets look normal against each other.

### 9.3 How profiles evolve

- **New wallets** (< 30 days, or fewer than 20 transactions): detectors use cohort-shrunk statistics. Severity is capped at MEDIUM unless the observation is extreme at *population* level, for example ≥ 20 transactions in 10 minutes. Wallet age comes from `Wallet_techview.CreationDate` / `OnboardingDate`.
- **Long inactivity:** the profile is frozen at last activity. Reactivation is itself a detector (D6). After reactivation, the first 14 days are scored against the frozen profile *and* the cohort, whichever is less surprising.
- **Changed patterns:** the 30-day half-life weighting absorbs a lasting change in about 4–8 weeks. EWMA/CUSUM flags the change once (D8) instead of firing amount alerts every day.
- **Seasonality:** a weekday/weekend split is built in. Festival seasons need a holiday table (**NOT AVAILABLE**; business to provide) or a 13-month profile. Defer until back-tests show seasonal false positives.
- **Legitimate sudden changes** (KYC upgrade to COMPLETED, an employer loading salary): an Ops "expected behaviour change" feedback triggers an immediate profile reset for that wallet, and the `KYC_CHANGED` signal from the existing KYC refresh shortens the half-life. Neither ever suppresses limit breaches.

---

## 10. Anomaly scoring methodology

### 10.1 Detector outputs

Each detector *i* produces a raw statistic *r* (for example a robust z or a velocity ratio), an *expected* value and an *observed* value (for the explanation), and a support count *n*.

### 10.2 Normalisation: calibrated rarity score

Raw statistics are not comparable (a z of 6 versus a ratio of 7). Each detector's raw statistic is mapped to its **population tail frequency** using the empirical CDF *F* of that detector over the trailing 28 days (recomputed nightly, stored as a quantile table):

$$ s_i = \min\Big(100,\; 20 \cdot \big(-\log_{10}(1 - F_i(r))\big)\Big) $$

| Score | Rarity of the raw value across all scored units |
|---|---|
| 20 | 1 in 10 |
| 40 | 1 in 100 |
| 60 | 1 in 1,000 |
| 80 | 1 in 10,000 (≈ 2–3 wallet-days per day at 25 k active wallets) |
| 100 | 1 in 100,000 or rarer |

Each 20 points is ten times rarer. This is meaningful to Ops ("seen about once in 10,000 wallet-days") and independent of the detector's units.

### 10.3 Combining scores

Correlated detectors (burst and velocity often fire together) must not be simply added. The combination is:

$$ C = \sum_i \max(0,\; s_i - 40) \qquad\text{(evidence beyond a 1-in-100 level)} $$

$$ S_{overall} = \text{calibrated}(C) \text{ on the same 0–100 rarity scale} $$

- Calibrating *C* against its own population distribution absorbs detector correlation empirically, with no hand-set weights.
- **Weights start equal.** Once ≥ 300 Ops-labelled findings exist, fit a regularised logistic regression on the detector scores, with monotonic positive coefficients. The fitted weights become the new combination, versioned and reviewed. They stay explainable because each weight is visible per detector.
- Isolation Forest (Phase 4) enters as just another *s_i* ("multi-factor").

### 10.4 Severity from alert budget, not fixed cut-offs

Thresholds are chosen from back-tests and shadow runs so that expected daily volumes match Ops capacity. Volumes below are **illustrative** and need Ops' figures (open decision B1).

| Severity | Rule (PROPOSED) | Daily target (example) | Treatment |
|---|---|---|---|
| CRITICAL | `S_overall ≥ t_crit` **and** ≥ 2 detectors ≥ 60 **and** confidence ≠ LOW | ≤ 5 | Top of the queue |
| HIGH | `S_overall ≥ t_high` | ≤ 20 | Queue |
| MEDIUM | `S_overall ≥ t_med` | ≤ 50 | Queue, lower priority |
| LOW | `S_overall ≥ t_low` | Unlimited | Not queued; visible on the wallet page |

`t_*` are the score quantiles that yield those volumes in the last 28 days of shadow runs. They are re-checked monthly (§13.5).

### 10.5 Confidence and uncertainty

- `support = min(txns_90d / 60, active_days_90d / 20, 1)`. Below 0.33 the confidence is LOW, below 0.66 MEDIUM, otherwise HIGH. Thin profiles use more cohort weight, which lowers surprise automatically.
- LOW confidence caps severity at MEDIUM, except for population-extreme events (S ≥ 95 on burst or velocity).
- Timing-only and category-only findings are capped at MEDIUM.

### 10.6 Guards against mass false positives

- **Population spike guard:** if a detector fires for > 5× its 28-day median count in an hour (for example a UPI outage causing failure bursts, or a new category launch), its findings are downgraded to LOW. An operational alert is raised instead, through the existing `limit_alert` mechanism.
- **Exclusions:** Internal Transfer, reversal and refund credits (`OriginalTransactionDate IS NOT NULL`) and Convenience Fee are excluded from spend features, consistent with [RULE_CALCULATIONS.md](../RULE_CALCULATIONS.md).

### 10.7 Worked example (hypothetical, anonymised wallet `W-•••-0001`)

**Profile (90 days, as of yesterday).** COMPLETED KYC, wallet age 2 years. 140 debits on 52 active days.

| Item | Value |
|---|---|
| Debit median | ₹700 (ln 6.551), MAD_ln 0.25, so σ_robust = 1.4826 × 0.25 = 0.371 |
| Largest debit | ₹1,800 |
| Daily debit | p95 ₹2,100 |
| Max transactions in 10 min | p99 3 |
| Max debit in 30 min | p99 ₹1,900 |
| Activity 00:00–05:00 | 0 of 140 transactions; smoothed P(hour 02) = 0.4 % |
| Categories | QR Payment 88 %, Recharge 12 %; no Money Transfer |

**Observation (02:10–02:20 today).** 35 COMPLETED debits totalling ₹15,000, including one ₹8,000 Money Transfer.

| Detector | Raw statistic | Expected → observed | Population rarity (illustrative) | Score |
|---|---|---|---|---|
| Frequency (10 min) | 35 vs p99 3; Poisson tail at λ = 4/day × 0.004 × 1/6 ≈ 0.0027 is < 10⁻⁹⁰ | ≤ 3 → 35 | 1 in ~25,000 wallet-days | **88** |
| Amount | z = (ln 8,000 − 6.551) / 0.371 = (8.987 − 6.551) / 0.371 = **6.57**; ratio 11.4× median, 4.4× max | ~₹700 → ₹8,000 | 1 in ~20,000 transactions | **86** |
| Velocity (30 min) | ₹15,000 / ₹2,100 = **7.1×** daily p95 | ≤ ₹1,900 → ₹15,000 | 1 in ~5,000 | **74** |
| Category | Money Transfer novel (0 / 140); sensitive list | 0 % → first use | 1 in ~500 | **54** |
| Timing | P(02:00) = 0.4 % | 0 of 140 at night → active 02:10 | 1 in ~300 | **50** |

$$ C = (88-40) + (86-40) + (74-40) + (54-40) + (50-40) = 48 + 46 + 34 + 14 + 10 = 152 $$

Suppose *C = 152* is rarer than 1 in 100,000 wallet-days in the shadow distribution. Then **S_overall = 100**, and with 4 detectors ≥ 50 and HIGH confidence the finding is **CRITICAL**.

The raw Poisson tail is not used as the score, because it ignores overdispersion and multiple testing. The population calibration does not.

**Reasons shown to Ops:**

1. 35 transactions in 10 minutes (02:10–02:20). This wallet's busiest 10 minutes in the last 90 days had 3.
2. ₹15,000 debited in 30 minutes, which is 7.1× its usual *whole-day* spend (95th percentile ₹2,100).
3. A single ₹8,000 debit is 11.4× its median debit (₹700) and 4.4× its largest debit in 90 days (₹1,800).
4. First "Money Transfer" in 90 days (a sensitive category).
5. Active at 02:10. None of its 140 transactions in the last 90 days happened between 00:00 and 05:00.

> *This is a statistical anomaly: the activity is unusual for this wallet. It is not a finding of fraud. Only an Ops investigation can determine that.*

---

## 11. Integration with the existing Rule Book

### 11.1 Three kinds of finding

| Kind | Source | Record | Lifecycle |
|---|---|---|---|
| Rule breach | Rule Book (IMPLEMENTED) | `limit_breach` | Unchanged: OPEN → RESOLVED by Ops; deleted only by rule-version or rule-delete semantics (migration 017) |
| Behavioural anomaly | Anomaly detectors (PROPOSED) | `anomaly_finding` | NEW → UNDER_REVIEW → CONFIRMED_SUSPICIOUS / FALSE_POSITIVE → CLOSED |
| Combined finding | A link between the two | `anomaly_finding_breach_link` | Each side keeps its own lifecycle; the link is informational |

A combined link is created when an anomaly's wallet has a breach whose period overlaps the anomaly window. The link is read-only on the breach side. Because migration 017 can hard-delete breaches, the link row cascades on breach delete and the finding records a `LINK_REMOVED` event.

### 11.2 Separate Anomaly Rule Book vs the existing Rule Book

| Criterion | Extend the existing Rule Book | **Separate Anomaly Rule Book (recommended)** |
|---|---|---|
| Semantics | Rules are limit + operator → PASS/BREACHED; anomalies are scores, quantiles and severities | Purpose-built: detector, scope, parameters, sensitivity, mode (OFF / SHADOW / LIVE) |
| Versioning side effects | A new rule version **deletes running-month breaches** (migration 017). Applying that to anomalies would wipe Ops investigations | Detector versions never delete findings; old findings keep their version |
| Risk to limit monitoring | Changes the `limit_rule_master` schema, signature hashing, `RULES` jobs and planner | None: separate tables and job |
| Ops understanding | Mixing the two blurs "a limit was crossed" vs "this is unusual" | A clear separation in the UI |
| Reuse | — | Reuse the UI patterns (editor, audit table, roles) and allow-listed fields |

**Recommendation: a separate Anomaly Rule Book.**

- Admins edit detector settings: enable, mode, scope (KYC / cohort), sensitive categories, absolute floors, and the per-severity alert budget. Every change is audited.
- Users triage. Viewers read.
- Detectors may *read* the Rule Book only to obtain limit values for the near-limit detector.

### 11.3 Hard safeguards (PROPOSED as invariants with tests)

1. No code path from the anomaly module writes to any `limit_*` table. Enforce with a dedicated MySQL user granted `SELECT` only on `limit_*` and DML only on `anomaly_*`.
2. Anomaly scores never alter limits, rule versions, breach state or breach evidence.
3. Resolving a breach never resolves an anomaly, and vice versa. Resolutions are not propagated.
4. Anomaly failures are recorded in `anomaly_run`. Limit cycles never wait for or depend on them.

---

## 12. Proposed database and Redis design

All tables are **PROPOSED** and use a new `anomaly_` prefix in the local `lbms` schema. Volumes are estimates from §4 (~25 k active wallets/day, ~90 k rows/day).

### 12.1 MySQL tables

| Table | Purpose | Key columns | PK / FK / indexes | Retention | Volume *(estimate)* | Raw or derived |
|---|---|---|---|---|---|---|
| `anomaly_txn_buffer` | Slim recent transactions for windows, late changes and evidence | `transaction_id`, `wallet_id`, `txn_at` DATETIME(6), `txn_type`, `category_norm`, `status`, `amount` DECIMAL(19,2), `card_hash`, `payee_hash` (if approved), `is_reversal`, `updated_on`, `read_run_id` | PK `transaction_id`; KEY (`wallet_id`, `txn_at`); KEY (`txn_at`) | `RECONCILE_LOOKBACK_DAYS` + 1 (4 days) | ~400 k rows, ~80–120 MB | Raw (minimal copy) |
| `anomaly_extract_checkpoint` | Which source windows were read, watermark, closed flag | `biz_date`, `covered_until`, `day_closed`, `rows`, `run_id` | PK `biz_date` | 400 days | ~400 rows | Metadata |
| `anomaly_wallet_day` | One row per wallet and business day of features | `wallet_id`, `biz_date`, debit/credit count and sum, max amounts, `failed_count`, `amt_hist_debit` BINARY(64), `amt_hist_credit`, `hour_hist` BINARY(48), `cat_counts` JSON, `max_cnt_10m`, `max_debit_30m`, `max_debit_60m`, `passthrough_*`, `near_limit_count`, `distinct_payees`, `feature_version`, `computed_at` | PK (`wallet_id`, `biz_date`); KEY (`biz_date`) | 180 days (extend to 400 if seasonality is proven) | ~25–30 k rows/day → ~5 M rows, **~1.0–1.5 GB** | Derived |
| `anomaly_wallet_profile` | Current profile per wallet, as of D−1 | `wallet_id`, `as_of`, `lookback_days`, `support_txns`, `support_days`, `last_active_date`, `cohort_key`, `stats` JSON (medians, MADs, quantiles, histograms, EWMA, CUSUM), `profile_version`, `built_at` | PK `wallet_id`; KEY `cohort_key` | Current only; history via `anomaly_profile_snapshot` for audited findings | ~65–100 k rows, ~150 MB | Derived |
| `anomaly_cohort_profile` | Cohort priors | `cohort_key`, `as_of`, `stats` JSON, `wallets` | PK (`cohort_key`, `as_of`) | 90 days | ~100/day | Derived |
| `anomaly_calibration` | Per-detector quantile tables for score calibration | `detector`, `detector_version`, `as_of`, `quantiles` JSON | PK (`detector`, `detector_version`, `as_of`) | 400 days | Small | Derived |
| `anomaly_detector_config` + `_audit` | The Anomaly Rule Book | `detector`, `version`, `mode`, `params` JSON, `budget`, `updated_by`; audit rows | PK (`detector`, `version`) | Forever | Tens of rows | Config |
| `anomaly_model` | ML model versions (Phase 4) | `model_id`, `kind`, `feature_version`, `trained_on_from/to`, `params`, `metrics` JSON, `artifact` LONGBLOB or path, `status` (SHADOW/ACTIVE/RETIRED), `approved_by` | PK `model_id` | Forever | < 100 rows | Metadata |
| `anomaly_finding` | One case per wallet episode or day | `finding_id`, `finding_key` UNIQUE, `wallet_id`, `kyc_category`, `grain` (EPISODE/DAY), `window_start/end`, `biz_date`, `overall_score`, `severity`, `confidence`, `mode` (SHADOW/LIVE), `status`, `assigned_to`, `detector_set_version`, `profile_as_of`, `reasons` JSON, `first_detected_at`, `last_scored_at`, `status_changed_at/by`, `outcome_code`, `updated_at` | PK `finding_id`; UNIQUE `finding_key`; KEY (`status`, `severity`, `first_detected_at`); KEY (`wallet_id`, `window_start`); KEY `updated_at` (delta publish) | **Business decision**; propose ≥ 5 years for CONFIRMED_SUSPICIOUS, 2 years otherwise | LIVE ~50–100/day queued + LOW ~300–800/day → ~150–300 k/year | Derived + workflow |
| `anomaly_finding_detector` | Per-detector contribution | `finding_id`, `detector`, `raw`, `score`, `expected` JSON, `observed` JSON, `support` | PK (`finding_id`, `detector`); FK → finding CASCADE | As finding | ~3× findings | Derived |
| `anomaly_finding_transaction` | Evidence snapshot (copied, frozen on Ops action), as `limit_breach_transaction` | `finding_id`, `transaction_id`, `txn_at`, `type`, `category`, `status`, `amount`, `contribution` | PK (`finding_id`, `transaction_id`) | As finding | ≤ 200 per finding | Raw copy |
| `anomaly_finding_event` | Lifecycle audit | `event_id`, `finding_id`, `event_type` (DETECTED, SCORE_CHANGED, EVIDENCE_CHANGED, STATUS_CHANGED, NOTE_ADDED, ASSIGNED, LINKED_BREACH, LINK_REMOVED, WITHDRAWN), `actor`, `payload` JSON, `created_at` | PK `event_id`; KEY (`finding_id`, `created_at`); KEY `created_at` | As finding | ~5× findings | Audit |
| `anomaly_feedback` | Structured Ops outcome and notes | `finding_id`, `label` (CONFIRMED_SUSPICIOUS / FALSE_POSITIVE / INCONCLUSIVE), `reason_code`, `note` (≤ 2,000 chars), `profile_reset` bool, `by`, `at` | PK (`finding_id`, `at`) | As finding | ≈ findings actioned | Labels |
| `anomaly_finding_breach_link` | Combined findings | `finding_id`, `breach_id` | PK (both); FK → `limit_breach` ON DELETE CASCADE | As finding | Small | Link |
| `anomaly_run` | Run log, separate from `limit_eval_run` | as `limit_eval_run` plus `detector_set_version` and per-detector counts | PK `run_id` | 1 year | ~9 k rows/year | Ops |

**What must stay in MySQL:** findings, events, evidence, feedback, configuration and models. These are the persistent truth. `anomaly_wallet_day`, profiles and calibration are derived but expensive to rebuild from the source, so they are kept in MySQL. `anomaly_txn_buffer` is rebuildable from the replica.

### 12.2 Redis (PROPOSED prefix `lbms:an`)

| Store? | Decision | Reason |
|---|---|---|
| Rolling transaction counters | **No** | Detection is hourly batch over the MySQL buffer; counters would duplicate state |
| Recent activity windows | **No** | Same |
| Wallet feature snapshots / profiles | **No** (Phase 2–5) | Bulk-loaded per run from MySQL (~0.5–2 s). Reconsider only if detection moves to minutes |
| Cached anomaly scores / findings read model | **Yes** | The portal reads Redis only, as with breaches |
| Open-anomaly summaries | **Yes** | Dashboard tiles and trends |

Keys mirror `readmodel.py`:

- `lbms:an:active`: generation pointer.
- `lbms:an:g<gen>:f:<id>`: finding detail JSON with detectors and reasons.
- `lbms:an:g<gen>:ftx:<id>`: evidence.
- `lbms:an:g<gen>:idx:{all,open,sev:<S>,status:<X>,det:<D>}`: sorted sets scored by time or score.
- `lbms:an:g<gen>:w:<wallet>`: a wallet's findings.
- `lbms:an:g<gen>:summary`: counts by day, severity and detector for 90 days.

**Memory estimate:** open findings plus 90 days of LIVE findings, roughly 10 k × ~3 KB, plus indexes, is about **30–40 MB**. That is ~6 % of today's 544 MB. LOW findings are published only to the per-wallet key, not to the global indexes.

---

## 13. End-to-end data flow

```mermaid
sequenceDiagram
  autonumber
  participant S as Scheduler (limits, IMPLEMENTED)
  participant P as Pipeline.run_cycle
  participant H as after_cycle hook
  participant A as Anomaly worker (PROPOSED, own lock)
  participant R as Replica
  participant M as Local MySQL
  participant X as Redis
  S->>P: INCREMENTAL / RECONCILE
  P->>R: day aggregation (unchanged)
  P->>M: limit_* results, breaches
  P-->>H: CycleResult(SUCCEEDED)
  H->>X: publish lbms:rm (unchanged)
  H-->>A: wake()
  A->>M: read anomaly_extract_checkpoint (watermark)
  A->>R: slim extract [watermark-2h, now) via trxdate
  A->>M: upsert anomaly_txn_buffer, recompute anomaly_wallet_day for touched wallets
  A->>M: bulk-load profiles + calibration (as of D-1)
  A->>A: episode detectors → calibrated scores → combine → severity → reasons
  A->>M: upsert anomaly_finding (+detectors, evidence, events), link breaches (read-only)
  A->>X: publish lbms:an delta (outbox on failure)
  Note over A,M: Nightly after RECONCILE: re-read 3 days, daily detectors,<br/>rebuild profiles/cohorts/calibration, purge buffer
```

**Reused (IMPLEMENTED):** `BusinessCalendar`, `SourceRepository` read-only sessions and index hints, amount validation, KYC cache (`limit_wallet_kyc`), scheduler and lock patterns, dead-letter and run-log patterns, read-model generation and outbox patterns, evidence-capture pattern, role model.

**New (PROPOSED):** slim extract query, anomaly worker, feature builder, profile builder, detectors, calibration, finding store, Anomaly Rule Book, anomaly APIs and pages.

---

## 14. Dashboard and Ops workflow

### 14.1 Portal (PROPOSED)

**New navigation item**, "Anomaly Monitoring", in the *Monitoring* group of [nav.ts](../../frontend/src/app/nav.ts).

**Overview**

- KPI tiles: open findings by severity; new in the last 24 h; confirmed-suspicious rate (30 d); median time to review.
- Trend: findings per day by severity (shadow vs live).
- Distribution: by detector and by cohort.
- Lists: top wallets by number of findings (30 d); a "Combined with breach" count.

**Queue**

- Filterable by severity, status, detector, KYC, date and assignee.
- Sorted by severity then score.
- Bulk "assign to me". There is **no bulk confirm**, to protect label quality.

**Finding detail drawer**, modelled on `BreachDrawer.tsx`:

- Header: wallet (masked as on other pages), detected at, severity, overall score, confidence, detector-set version, status.
- Reasons, as in the §10.7 sentences.
- Expected vs observed per detector, with sparklines: the wallet's 90-day daily spend with today marked, a 24-h histogram with the event hour marked, and the category mix bars.
- Contributing transactions (evidence snapshot).
- Linked breaches, which open the existing breach drawer.
- History timeline (events) and a notes thread.

**Wallet Explorer**: a new "Behaviour" tab showing the profile summary, findings history and LOW findings.

### 14.2 Investigation workflow (proposed statuses, subject to approval)

```mermaid
stateDiagram-v2
  [*] --> NEW: detector (LIVE mode)
  NEW --> UNDER_REVIEW: assigned / opened by user
  UNDER_REVIEW --> CONFIRMED_SUSPICIOUS: user records reason + note
  UNDER_REVIEW --> FALSE_POSITIVE: user records reason code
  NEW --> FALSE_POSITIVE: quick dismiss (reason required)
  CONFIRMED_SUSPICIOUS --> CLOSED: escalation done (case ref)
  FALSE_POSITIVE --> CLOSED: auto after 7 days / user
  NEW --> WITHDRAWN: system - evidence changed, never after a user action
  CLOSED --> UNDER_REVIEW: reopen (admin, reason)
```

- `CONFIRMED_SUSPICIOUS` means *Ops judged it suspicious enough to escalate*. It is not "fraud". The final fraud determination happens outside LBMS, and an optional external case reference can be recorded.
- The algorithm can only create NEW findings or WITHDRAWN ones (when evidence disappears before any human action). **It never sets CONFIRMED or FALSE_POSITIVE.**
- `user` role: review, note, label. `admin`: also reopen and configure. `viewer`: read only.

### 14.3 How feedback improves detection

1. **Reason codes**, for example *known merchant pattern*, *salary/benefit load*, *seasonal*, *customer confirmed legitimate*, *data issue*, *duplicate*. Aggregated per detector, they show which detector or scope generates noise, and that drives quarterly configuration changes.
2. **Per-wallet profile reset** for an "expected behaviour change": the wallet is re-baselined from that day.
3. **Labels** for precision@k measurement (§15) and, after ≥ 300 labels, for learning combination weights (§10.3).
4. **Suppression rules** (wallet + detector + expiry, admin-approved) are allowed only for anomalies, never for breaches.

---

## 15. Model validation strategy

### 15.1 Label situation

There are **no usable labels**: 168 resolutions with a placeholder note, and no fraud or chargeback feed. Candidate **weak labels** to explore, with business confirmation:

- `Customer_view.FreezeDate` (3.3 % of sampled active wallets; freeze reason unknown);
- `RiskCategory` changes;
- possibly an external fraud or complaint register if one exists (open decision).

Weak labels are used only for directional back-tests, never as truth.

### 15.2 Without labels

- **Time-split back-test.** For each day D in a 60-day evaluation window, profiles and calibration are built only from days < D, then day D is scored (no future leakage). Report alerts per day, the per-detector distribution, and stability across days.
- **Synthetic injection.** Take real anonymised wallet histories and inject the four target scenarios from the brief, plus near-limit repetition, failure bursts and pass-through spikes, at random positions and magnitudes.
  - Measure **recall per scenario and magnitude**: for example, "₹8,000 on a ₹500–1,000 wallet detected at ≥ HIGH in x % of injections".
  - Measure the **rank** of the injected episode among real findings that day.
- **Ops review sampling (shadow phase).** Each day, review the top-K findings (to estimate precision@K) plus a small random sample of findings just below the threshold (to estimate what the threshold misses).
- **Agreement checks.** Overlap with rule breaches (expected to be partial) and weak labels.

### 15.3 With labels (after Phase 3)

- Precision@K (K = daily capacity) and card-precision-style **wallet precision@K** (Le Borgne et al. 2022).
- Recall on synthetic scenarios, PR-AUC on labelled findings, and false-positive rate per reason code.
- **Why not accuracy:** if 0.1 % of wallet-days are truly suspicious, a detector that flags nothing is 99.9 % accurate and useless. Use precision@K and PR curves (Saito & Rehmsmeier 2015).

### 15.4 Operational metrics

| Metric | Target or use |
|---|---|
| Alerts per day by severity | Within budget ± 30 % |
| Detection latency (transaction time → finding) | p95 ≤ 75 min |
| Throughput | Hourly run ≤ 60 s; nightly profile build ≤ 15 min |
| Ops workload | Findings reviewed per day; median review time |
| Feature drift | PSI per feature, weekly (PSI > 0.2 is reviewed) |
| Score drift | Weekly change in the calibration quantiles; alert volume trend |
| Model stability (Phase 4) | Jaccard overlap of top-K wallets between retrains ≥ 0.6 |

### 15.5 Choosing thresholds from capacity

1. Ops states its capacity *K* per day per severity.
2. From the last 28 shadow days, choose `t_sev` so that the mean daily count at or above it equals the target and the p90 day stays ≤ 1.5× target.
3. Check that synthetic-scenario recall at those thresholds meets business expectations. If not, the gap is a resourcing or priority decision, not a model fix.
4. Re-check monthly. Every change goes through the Anomaly Rule Book audit.

---

## 16. Scalability and performance assessment

| Concern | Approach (PROPOSED) |
|---|---|
| Querying MySQL per wallet | Never. One day-range extract per window; bulk profile load per run |
| Incremental features | Hourly: only wallets with new or changed buffer rows (~5–17 k/hour, as in today's runs) recompute today's `anomaly_wallet_day` row |
| Batch inference | Vectorised per run (NumPy). ~25 k wallets × 8 detectors in < 2 s *(estimate)* |
| High-volume wallets (max 104 txns/day) | Window scans are O(n) per wallet-day; bounded |
| Per-transaction model calls | None. Batch only |
| Late and duplicate transactions | Upsert by `TransactionID`; 2 h overlap; 3-day nightly re-read |
| Downtime recovery | Checkpoint watermark; catch-up in slices (as `CATCH_UP_SLICE_MINUTES`); findings keep deterministic keys, so re-runs are idempotent |
| Profile rebuild | Local SQL plus Python over `anomaly_wallet_day` (~5 M rows): ~3–10 min, ~1–2 GB RAM if streamed per wallet range *(estimate)* |
| Retraining (Phase 4) | Weekly IF on the last 28 days of wallet-day vectors (~700 k × 30): < 1 min, < 1 GB |
| Drift and health | `anomaly_run` metrics; `/api/metrics` gauges; existing `limit_alert` raises "anomaly stage failing / stale > 2 h / alert volume spike" |
| Isolation from limits | Separate thread, lock, tables, run log and DB user; `after_cycle` wake is fire-and-forget; anomaly exceptions are caught at the worker boundary |

**Resource comparison** *(estimates for current volumes)*:

| Method | CPU per hourly run | Training | Memory |
|---|---|---|---|
| Statistical detectors | < 2 s | — (profile build 3–10 min nightly) | ~100–300 MB |
| Isolation Forest (200 trees) | < 1 s scoring | < 1 min weekly | < 1 GB |
| LOF (k = 20) | Minutes at 700 k rows without approximate neighbours | — | High |
| One-Class SVM | — | Hours at 700 k rows | High |
| Autoencoder / LSTM | Seconds with CPU inference | Hours; GPU advisable | GBs; needs ML ops |

**Source impact:** about 0.3 s/hour for incremental extracts, about 10 s nightly, and 15–30 min once for the back-fill. That is under 1 % of today's replica time.

---

## 17. Implementation roadmap (PROPOSED)

The suggested order is changed so that **minimal triage UI precedes ML**. Shadow feedback requires a place for Ops to give it, and ML cannot be validated without that feedback.

| Phase | Content | Exit criteria | Effort *(estimate)* |
|---|---|---|---|
| **0. Decisions** (1–2 weeks) | Ops capacity per severity; privacy decision on payee/IP/geo hashing; sensitive-category list; retention; Compliance view on regulatory use; whether `RiskCategory` and `FreezeDate` may be used | Signed-off decisions (§18) | Business |
| **1. Data foundation** | Slim extract, buffer, checkpoint, `anomaly_wallet_day`, category normalisation, 180-day back-fill; data-quality report automated | 180 days back-filled; reconciliation of counts vs `limit_day_aggregate` = 100 % | 2–3 pw |
| **2. Statistical detectors + back-test** | Profiles, cohorts, 8 detectors, calibration, combination, finding store; offline back-test and synthetic-injection harness | Back-test report: alerts/day per detector, synthetic recall table | 3–4 pw |
| **3. Shadow mode + minimal triage page** | Hourly and nightly runs in SHADOW; read-only Anomaly page plus label buttons; daily top-K review by Ops (4–8 weeks) | ≥ 300 labelled findings; precision@K measured; thresholds set from capacity | 2 pw backend + 2–3 pw UI |
| **4. Go-live** | Switch selected detectors to LIVE; full workflow, wallet Behaviour tab, combined-finding links, Anomaly Rule Book editor | Ops sign-off; budgets respected for 2 weeks | 2–3 pw |
| **5. ML (Isolation Forest)** | IF on profile-relative features as a "multi-factor" detector in SHADOW; compare its precision@K against the statistical detectors; TreeSHAP reasons | IF adds ≥ x % confirmed findings that statistics missed, at an acceptable FP rate (business-set x) | 3–4 pw |
| **6. Production operations** | Drift dashboards, monthly calibration review, quarterly back-tests, alerting; move off the PoC workstation | Runbook in RECOVERY.md | 1–2 pw + ongoing |

```mermaid
gantt
  dateFormat  YYYY-MM-DD
  title Proposed sequence (illustrative durations)
  section Business
  Phase 0 decisions           :p0, 2026-11-16, 10d
  section Build
  Phase 1 data foundation     :p1, after p0, 15d
  Phase 2 detectors+backtest  :p2, after p1, 20d
  section Learn
  Phase 3 shadow + triage UI  :p3, after p2, 42d
  Phase 4 go-live             :p4, after p3, 15d
  Phase 5 Isolation Forest    :p5, after p4, 20d
  Phase 6 operations          :p6, after p4, 30d
```

---

## 18. Risks, limitations and open business decisions

### 18.1 Risks and limitations

| # | Risk | Mitigation |
|---|---|---|
| R1 | Alert fatigue; prepaid behaviour is naturally bursty | Wallet-relative detectors, population calibration, budgeted severities, spike guard |
| R2 | No labels, so effectiveness cannot be proven upfront | Synthetic injection, shadow review, feedback capture |
| R3 | Personal data exposure (payee, IP, geo, names in source) | Explicit column list; keyed hashes only after approval; never read `Customer_view` name/address fields |
| R4 | Replica load | Bounded day-range extracts, pacing, off-peak back-fill |
| R5 | Workstation hosting: nightly jobs miss runs while it is off | Catch-up logic; plan to move to a server (already planned) |
| R6 | Redis memory (974 MB peak) | Read-model-only usage (~30–40 MB); LOW findings off global indexes |
| R7 | Late updates beyond 3 days are not reconciled (known LBMS limitation) | Same as limits; findings record an evidence-changed state if a later back-fill alters them |
| R8 | Current KYC only, no history | KYC change event treated as a profile-change signal |
| R9 | Seasonality unknown; no holiday calendar | Weekday/weekend now; holiday table and 13-month profiles if back-tests show a need |
| R10 | Bias or circularity if `RiskCategory` is used | Use as context only, pending decision |
| R11 | Anomaly ≠ fraud; misuse of scores | Mandatory wording in the UI; algorithm cannot set CONFIRMED |

### 18.2 Open decisions (business)

| ID | Decision needed | Owner |
|---|---|---|
| B1 | Daily review capacity per severity (sets thresholds) | Ops lead |
| B2 | May LBMS read `PayeeVirAddress`, `PayeeMobileNumber`, `UserIP` and `GeoLocation` as keyed hashes (enables counterparty novelty, fan-in, new-IP)? | Privacy / Compliance |
| B3 | Sensitive category list and category normalisation map | Risk / Product |
| B4 | Retention for findings, evidence and notes; any regulatory reporting linkage (STR) | Compliance |
| B5 | Use of `RiskCategory`, `FreezeDate` (and freeze reasons) as cohort or weak labels | Risk |
| B6 | Approval of investigation statuses and reason codes | Ops |
| B7 | Holiday calendar ownership | Ops / Product |
| B8 | Meaning of `IsVelocityCheckApplicable` and whether upstream velocity controls exist (avoid duplicating them) | Platform team |
| B9 | Detection latency requirement (is ≤ 1 h acceptable, or is 15 min needed?) | Ops |

---

## 19. Research references

| Ref | Source | Date | Link |
|---|---|---|---|
| Bolton & Hand | *Statistical Fraud Detection: A Review*, Statistical Science 17(3) | 2002 | https://doi.org/10.1214/ss/1042727940 |
| Chandola, Banerjee & Kumar | *Anomaly Detection: A Survey*, ACM Computing Surveys 41(3) | 2009 | https://doi.org/10.1145/1541880.1541882 |
| Whitrow et al. | *Transaction aggregation as a strategy for credit card fraud detection*, DMKD 18 | 2009 | https://doi.org/10.1007/s10618-008-0116-z |
| Bahnsen et al. | *Feature engineering strategies for credit card fraud detection*, ESWA 51 | 2016 | https://doi.org/10.1016/j.eswa.2015.12.030 |
| Leys et al. | *Detecting outliers: Do not use standard deviation around the mean, use absolute deviation around the median*, JESP 49(4) | 2013 | https://doi.org/10.1016/j.jesp.2013.03.013 |
| Iglewicz & Hoaglin | *How to Detect and Handle Outliers* (ASQC), modified z-score | 1993 | (book) |
| Roberts; Page; Lucas & Saccucci | EWMA (Technometrics 1959); CUSUM (Biometrika 1954); EWMA properties (Technometrics 32(1)) | 1959 / 1954 / 1990 | https://doi.org/10.1080/00401706.1990.10484583 |
| Liu, Ting & Zhou | *Isolation Forest*, IEEE ICDM | 2008 | https://doi.org/10.1109/ICDM.2008.17 |
| Breunig et al. | *LOF: Identifying Density-Based Local Outliers*, ACM SIGMOD | 2000 | https://doi.org/10.1145/342009.335388 |
| Schölkopf et al. | *Estimating the Support of a High-Dimensional Distribution* (One-Class SVM), Neural Computation 13(7) | 2001 | https://doi.org/10.1162/089976601750264965 |
| Guha et al. | *Robust Random Cut Forest Based Anomaly Detection on Streams*, ICML, PMLR 48 | 2016 | https://proceedings.mlr.press/v48/guha16.html |
| Malhotra et al. | *Long Short Term Memory Networks for Anomaly Detection in Time Series*, ESANN | 2015 | ESANN 2015 proceedings (link not verified for this study) |
| Jurgovsky et al. | *Sequence classification for credit-card fraud detection*, ESWA 100 | 2018 | https://doi.org/10.1016/j.eswa.2018.01.037 |
| Dal Pozzolo et al. | *Learned lessons in credit card fraud detection from a practitioner perspective*, ESWA 41(10) | 2014 | https://doi.org/10.1016/j.eswa.2014.02.026 |
| Dal Pozzolo et al. | *Credit Card Fraud Detection: A Realistic Modeling and a Novel Learning Strategy*, IEEE TNNLS 29(8) | 2018 | https://doi.org/10.1109/TNNLS.2017.2736643 |
| Hilal, Gadsden & Yawney | *Financial Fraud: A Review of Anomaly Detection Techniques and Recent Advances*, ESWA 193 | 2022 | https://doi.org/10.1016/j.eswa.2021.116429 (open access: https://macsphere.mcmaster.ca/handle/11375/31131) |
| Lucas & Jurgovsky | *Credit card fraud detection using machine learning: A survey*, arXiv:2010.06479 | 2020 | https://arxiv.org/abs/2010.06479 |
| Pang et al. | *Deep Learning for Anomaly Detection: A Review*, ACM CSUR 54(2) | 2021 | https://doi.org/10.1145/3439950 |
| Ruff et al. | *A Unifying Review of Deep and Shallow Anomaly Detection*, Proc. IEEE 109(5) | 2021 | https://doi.org/10.1109/JPROC.2021.3052449 |
| Campos et al. | *On the evaluation of unsupervised outlier detection*, DMKD 30 | 2016 | https://doi.org/10.1007/s10618-015-0444-8 |
| Saito & Rehmsmeier | *The Precision-Recall Plot Is More Informative than the ROC Plot…*, PLoS ONE | 2015 | https://doi.org/10.1371/journal.pone.0118432 |
| Le Borgne et al. | *Reproducible Machine Learning for Credit Card Fraud Detection: Practical Handbook* (precision top-k) | 2022 | https://fraud-detection-handbook.github.io/fraud-detection-handbook/Chapter_4_PerformanceMetrics/TopKBased.html |
| Lundberg & Lee | *A Unified Approach to Interpreting Model Predictions* (SHAP), NeurIPS | 2017 | https://arxiv.org/abs/1705.07874 |
| Weber et al. | *Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks*, arXiv:1908.02591 | 2019 | https://arxiv.org/abs/1908.02591 |
| scikit-learn | `IsolationForest` documentation | current | https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html |
| RBI | Master Direction on Prepaid Payment Instruments (27 Aug 2021); 2026 draft for comments | 2021 / 2026 | https://www.rbi.org.in/scripts/BS_ViewMasDirections.aspx?id=12715 ; https://www.rbi.org.in/scripts/bs_viewcontent.aspx?Id=4987 |

*Research findings above are from the cited works. Every architecture choice, threshold and estimate in §8–§17 is this study's recommendation and must be validated on LBMS data in Phases 2–3.*

---

## Appendix A — How the figures were obtained

All queries were read-only:

- Every session ran `SET SESSION TRANSACTION READ ONLY` and `max_execution_time` 60–120 s.
- Every replica query was bounded by a `TransactionDate` range with `FORCE INDEX (trxdate)`, except the 300-wallet history sample, which used `findByWalletId` in batches of 50.
- Wallet, card, reference and counterparty values were hashed with `SHA2` inside SQL. Nothing was written to disk except aggregate printouts.

| Query | Cost observed |
|---|---|
| Index-only daily counts, 42 days | 8.2 s |
| Index-only hour-of-day, 14 days | 1.8 s |
| 36 one-day monthly counts | 0.1–0.3 s each |
| Fill-rate pass, 1 day, 38 columns | 8.9 s |
| Slim row fetch, 1 day | 2.6 s |
| Per-wallet 180-day history | 32–52 s per 50 wallets |
| Local `lbms` and Redis | Metadata, `SCAN` for key prefixes, `INFO memory` |

Sample sizes: 1 full business day (2026-11-11, 92,751 rows; 24,799 wallets with completed transactions); 300 randomly sampled active wallets; local aggregates 2026-11-01 → 11-12 (62,052 wallets). Single-day statistics can vary by weekday and season. Phase 1 should repeat them over the 180-day back-fill.
