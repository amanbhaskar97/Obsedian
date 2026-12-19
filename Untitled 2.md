# Monitoring and evaluation workflow

  

## Cycles

  

| Cycle                      | When                                                                                                                                                                                                         | Re-reads from the source                                                                                                                                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|                            |                                                                                                                                                                                                              |                                                                                                                                                                                                                          |
| INCREMENTAL                | on the clock: business-day midnight plus multiples of `MONITOR_INTERVAL_SECONDS` (every full hour IST for 1 h); a slot missed while the app was down runs at start-up; manual runs do not shift the schedule | today, plus any day that ended since its last pass and missing history (up to `MAX_DAYS_PER_CYCLE`)                                                                                                                      |
| Catch-up                   | when more than one interval plus one slice is unread, i.e. a scheduled cycle was missed (restart, sleep, outage); back to back                                                                               | one business hour per cycle, oldest first, each evaluated and published before the next; then a normal read up to now. A routine hourly cycle (a gap of just over one interval) is a normal read, never a catch-up slice |
| RECONCILE (daily re-check) | once a day after `RECONCILE_AT` (02:00 business time), after any catch-up                                                                                                                                    | the last `RECONCILE_LOOKBACK_DAYS` (3) days, because source rows change later (status changes, reversals)                                                                                                                |
| MANUAL                     | the **Re-evaluate** button, `POST /api/runs`, or `python -m lbms.admin reconcile`                                                                                                                            | the same as incremental or reconcile                                                                                                                                                                                     |
  

**Month change.** The portal shows the current business month, but ingestion also covers the previous month (`Pipeline.ingest_start`). After the 1st, the old month's last day is still read to its end, days missed over the month change are filled, its last `RECONCILE_LOOKBACK_DAYS` days are re-checked, and changes still owed (`limit_eval_pending`) are evaluated, so the final hours of a month are never lost. Only rule groups already read in that month take part; a rule created in the new month does not backfill the old one. Pending markers are dropped once their day is before the ingestion window (the previous month).

  

**Month change in Redis.** Redis keeps the current and the previous calendar month (`REDIS_RETENTION_MONTHS`). At midnight business time the month before that leaves the window: from then on it is answered from MySQL. The first publish of the new business date builds a Redis generation without it, and the retention sweep (`retention.py`, on the scheduler tick) removes leftover keys. Nothing is deleted from MySQL (see [ARCHITECTURE.md](ARCHITECTURE.md#redis)).

  

A failed cycle is retried with bounded backoff: 5, 10, 20 and 40 minutes, then every 60. Manual requests still run at once. A failed source window is kept in `limit_ingest_error` until it is read successfully.

  

Each cycle does the following (`monitoring/pipeline.py`):

  

1. Load active rules and group them by signature.

2. Plan the days to read (`planner.py`).

3. For each day, run one source query.

   - Compare the result with the stored day aggregates and write only the changes.

   - Record a checkpoint, with `day_closed` = whether the business day had ended.

4. KYC is refreshed once a day (business decision of 2026-10-30): once per business day, after `KYC_DAILY_REFRESH_AT` (02:00 IST), every known wallet's KYC is re-read, also while a catch-up is running. Between refreshes a changed wallet is looked up only if it is new or its KYC is older than `KYC_REFRESH_SECONDS` (one day: only after a failed refresh). Wallets whose category changed are re-evaluated for their current periods; breaches are never resolved by it. A breach whose wallet left the rule's scope keeps its figures and gets a `SCOPE_CHANGED` event (`out_of_scope_since`).

5. Re-evaluate (rule, period, changed wallets) and write the results. Changed wallets are also kept in `limit_eval_pending` (written with the aggregates) until their evaluation commits, so an interrupted run's changes are evaluated by the next run.

6. Sync breaches in the same transaction.

7. Close breaches whose period has ended, and age NEW breaches into ONGOING.

8. Copy contributing transactions for new or changed breaches (per-wallet indexed lookups, capped per cycle).

9. Reconcile runs only: check every recent stored result against the stored aggregates and re-evaluate those that differ; purge expired derived data and refresh the editor's value suggestions.

  

## Daily KYC refresh

  

- Job state is in `limit_job_state` (`job = kyc_daily_refresh`): status, last attempt, last success and the business date it covers, consecutive failures, next due time, last error and counts.

- Due when today's refresh has not succeeded and it is past `KYC_DAILY_REFRESH_AT`; at once if a whole day was missed or it has never run. It runs once per business day.

- A failed source query writes nothing for that batch, so the last good KYC stays in use. The failure is recorded, the evaluation cycle itself still succeeds, and the job is retried 30 minutes later.

- Monitoring: `GET /api/health` (`checks.kyc_refresh`), `GET /api/metrics` (`lbms_kyc_refresh_last_success_timestamp_seconds`, `lbms_kyc_refresh_next_due_timestamp_seconds`, `lbms_kyc_refresh_consecutive_failures`, `lbms_kyc_refresh_last_category_changes`) and the header status checks (warns when it failed or is overdue).

  

## Full data refresh

  

`python -m lbms.admin refresh --yes` (app stopped; without `--yes` it only prints the plan):

  

1. Re-reads every known wallet's KYC.

2. Re-reads every day of the window (`--from`, default the window start) from the source; aggregates are recomputed and replaced.

3. Re-evaluates every capped rule for every period; breaches keep their IDs, history and resolutions. It stops before step 4 if any existing breach disappeared or changed state.

4. Builds new Redis generations for the portal data (`lbms:rm:g<n>`) and the wallet totals (`lbms:wallet:g<n>`) while the previous ones stay live.

5. Validates them against MySQL (wallets, results, breach states, every wallet-month total). Only then switches `active`, drops the old generations and bumps the portal cache version (`lbms:portal`).

  

Only those LBMS prefixes are touched, never `FLUSHDB`/`FLUSHALL`, and nothing runs at start-up. A failed or interrupted refresh discards its new generations, leaves the previous data live and can be run again; it is recorded as a `MANUAL` run triggered by `admin:refresh`.

  

## Redis read model

  

- After every successful sync the results are published to Redis (`lbms:rm:*`); only the wallets the sync touched are rewritten.

- The portal's monitoring pages read **only** Redis. Filtering, sorting and paging run inside Redis on sorted-set indexes per period, rule and KYC.

- If a sync fails, the last published data stays and a banner says so. Nothing in Redis expires.

- Older months' evaluations (`/api/monitoring/wallets/{id}/evaluations`) are paged from MySQL.

- The Evaluation runs page and the Rule Book read MySQL directly.

  

## Initial history

  

- On the first start, the window runs from the first of the current month (or `HISTORY_START_DATE`) to today.

- It is aggregated newest-first, 8 days per cycle, with cycles back to back until the backlog is empty.

- Measured on the replica: 1.5–7 s per source query, about 15 s per day including the local write.

  

## Breach identity and lifecycle

  

- **Key (migration 017):** `sha256(rule_id | rule_version | wallet_id | period_start)` with a unique index: one breach per rule **version**, wallet and period. Repeated runs update the same row and never create duplicates.

- **A breach belongs to the rule version that produced it** (business decision of 2026-11-04, replacing the "same incident" decision of 2026-10-30). When a rule gets a new version, the RULES job re-evaluates the whole running business month for that rule; the transaction that commits a period's new results also deletes that period's breaches of older versions, **open and resolved**, with their events and evidence, and creates the breaches the new version produces. They are new breaches: `OPEN`, `first_detected_at` = now, no resolution copied. A wallet within the new limit has no breach. Earlier months keep their breaches, labelled with the version that produced them; a late change in an earlier month never touches them (a wallet newly over the limit there gets a breach of the current version). Reordering conditions or changing a value's letter case is not a new version; name and description edits change nothing.

- **Deleting a rule deletes every breach of it** (all months), with its events, evidence and results (see Rule changes).

- **Figures follow real evaluations only.** A wallet with no qualifying transaction left (e.g. reversed) measures 0. A wallet whose KYC category no longer falls under the rule keeps its last evaluated figures; the breach records it once (`out_of_scope_since`, `SCOPE_CHANGED` event) and clears it when the wallet is back in scope.

- **Evidence.** The contributing transactions are copied from the replica. When a user resolves a breach they are frozen (`evidence_frozen_at`) and never replaced. The transaction that first breached is always kept: per-transaction and balance rules read only the rows over the limit; daily and monthly rules read every qualifying row of the period (up to 50,000) so the running total is exact, then keep `MAX_CONTRIBUTING_TRANSACTIONS` rows around the crossing one.

- **States (migration 010):** `OPEN` until a user resolves it, then `RESOLVED`.

  - Nothing resolves a breach automatically: not a value back within the limit, not the end of its day or month. Evaluations only refresh its figures (latest, peak) and add `VALUE_CHANGED` events. (A new rule version or a rule delete removes breaches; it never resolves them.)

  - Resolution: `POST /api/breaches/{id}/resolve` with a required reason, by a user with modify permission (checked live). The breach stores `resolution_reason = MANUAL`, `resolution_note`, `resolved_by` (from the session) and `resolved_at`; a `RESOLVED` event records the same with `actor`. A breach is resolved once; a second request gets 409.

  - A resolved breach is never reopened. If its value changes later it stays resolved; `changed_after_resolution_at` is set and the change is in its history.

  - "New" (first detected within `NEW_BREACH_WINDOW_HOURS`) is shown from `first_detected_at`; it is not a stored state.

  - Breaches resolved automatically before migration 010 keep their reason and `resolved_by = system`.

- Every change is written to `limit_breach_event`. Breach rows and events are deleted only by a new rule version (the running month's older-version breaches) or a rule delete (all of the rule's breaches); every deleted breach gets a `limit_breach_removal` row in the deleting transaction.

- **Bulk resolution (migration 016, business decision of 2026-10-30).** An admin or user may resolve many OPEN breaches at once with one mandatory shared reason (`POST /api/breach-resolutions`, the same permission as a single resolution). The selection (the list filters, or chosen breaches) is fixed when the request is accepted and must match the count the user confirmed. A background worker resolves 500 breaches per transaction; each breach gets its own resolution and `RESOLVED` event. A breach resolved by someone else meanwhile is skipped; a breach deleted meanwhile (new rule version or rule delete) is skipped with the reason `breach deleted (rule changed or deleted)` and never fails the job; a failed batch is reported and can be retried; a restart resumes the job. Items already processed keep their row and outcome when their breach is deleted later.

- **A deleted breach** answers 404 on its detail, history, transactions and resolve endpoints; the portal's breach drawer says "This breach no longer exists".

- **Redis follows MySQL:** a resolution, and every breach deletion, commits a `limit_portal_outbox` marker in the same transaction. Only the breaches changed since the generation's watermark (`<p>:g<n>:b:synced`, with a 5-minute overlap) are republished to Redis after the commit, and deleted ones (`limit_breach_removal` since the watermark, and every breach of a rule whose deletion was queued since) are removed from every index, the row hash and their detail and transaction keys; the marker is cleared only when that worked, otherwise the scheduler retries every tick. Because a full build sets its watermark before it reads MySQL, a deletion committed while a new generation is being built is applied by the next delta. Every sync publishes its changed breaches the same way; a full rebuild happens on a new business day and after a Rule Book change. Redis can be rebuilt from MySQL at any time (`python -m lbms.admin rebuild-redis`) without losing a resolution or bringing back a deleted breach, and the scheduler rebuilds it on its own within seconds if the LBMS keys disappear. Between the MySQL commit and the publish (normally seconds; longer while Redis is down) the portal can still list a deleted breach; resolving it then answers 404.

- **Counters and alerts** read the breach table, so deleted breaches stop counting at once and recreated ones count as newly detected (`first_detected_at` = the re-evaluation), with no double counting: "breaches in period", open and new counts, the breach charts, and `lbms_breaches_open`. A large limit change can therefore show many breaches as new. Breaches of a rule whose deletion is queued are excluded everywhere.

  

## Rule changes

  

Rules live in one table (`limit_rule_master`) and are managed only in the Rule Book (create, edit, activate, deactivate, delete); there is no rule code to change and no restart. The editor validates as you type and checks overlaps on the server before saving.

  

- Edits that change evaluation (scope, timeframe, limit, breach operator, measure, conditions, active) increment the rule `version`. Name and description edits do not.

- Every change, in the same transaction:

  - increments the **Rule Book revision** (`limit_rulebook_state.revision`) and queues a refresh of the portal's rule list (`limit_portal_outbox`);

  - writes the audit row (`limit_rule_audit`); for a new version its `new_value.breaches` holds how many current-month breaches of older versions the re-evaluation will replace;

  - removes the rule's results for the **current business month** (Asia/Kolkata); earlier months keep theirs, labelled with the version that produced them;

  - leaves its breaches in place until the RULES job replaces them (see Breach identity): the old version's breaches are listed until the new version's results commit.

- **Deactivating** a rule drops its current-month results and leaves its breaches as they are (open ones get a `RULE_CHANGED` note "Rule deactivated"). Re-activating it re-evaluates the same version, so the same breaches continue. Decision E of 2026-11-04: the code never deleted breaches of inactive rules, so deactivation keeps them.

- **Deleting** a rule (soft delete of the rule row; the audit trail stays) queues a purge (`limit_rule_purge`) in the same transaction, with a `DELETE` audit row holding the number of breaches to delete. From that commit on, the rule's breaches are no longer served (Redis is updated straight after the save) or counted. The purge worker runs on every scheduler tick and deletes them in batches of 1,000 per transaction (events and evidence with them, bulk items waiting for them skipped), then the rule's results of every month; it is idempotent and resumes after a restart. When it finishes it writes one `PURGE` audit row: breaches and results deleted, the user who deleted the rule, the time. `lbms_rule_purges_pending` in `/api/metrics` and `admin status` shows purges not finished yet. Rules deleted before migration 017 keep their breach history.

- Straight after the save the rule list is republished to Redis. The changed rule shows **Re-evaluating** and its old results are no longer served anywhere (each Redis generation records the rule versions its results were built for: `<p>:g<n>:built`).

- **RULES job.** The scheduler starts it within seconds, ahead of any catch-up, whenever `revision > evaluated_revision`:

  1. For capped rules not evaluated at their current version, read every day of the month those rules still need from the source, in this one run (a limit-only change reads nothing old: the shared daily totals are reused).

  2. Evaluate each such rule once, on the whole month. A rule whose month is not completely read is not evaluated at all (`rules_waiting_for_data`): nothing partial is published, and its old-version breaches stay until it is. Each period (a day for a daily rule, the month otherwise) commits its results, deletes its older-version breaches and creates the new version's in one transaction. When the rule is done, a `REEVALUATE` audit row records `{version, breaches_removed, breaches_removed_resolved, breaches_created}` in the same transaction that marks the rule evaluated (`limit_rule_eval_state`).

  3. Other rules are not re-evaluated, and their breaches are untouched.

  4. On success `evaluated_revision` is set to the revision the job started from, and Redis is rebuilt into a new generation and switched (it carries `rulebook_revision`).

- **Concurrent changes.** Results are written, and older-version breaches deleted, only if the rule is still at the version the job evaluated (re-read under `FOR SHARE` in the writing transaction; the Rule Book save holds `FOR UPDATE`). A stale evaluation commits nothing and deletes nothing; a change saved during a job leaves the revision ahead, so the next job runs at once and the latest revision wins. Only versions older than the one whose results commit are ever deleted.

- **Failure.** The run is recorded as FAILED with its error (`limit_rulebook_state.last_error`), nothing is published, the changed rule stays "Re-evaluating" and the job is retried with the usual backoff. An interrupted job is resumed after 60 seconds.

- **Portal.** `GET /api/rules` returns each rule's evaluation status (Evaluated with time, Pending, Evaluating, Failed) and the saved / evaluated / published revision. The Rule Book shows them, refreshes itself until the latest revision is published, and then reloads every view; dashboard date ranges are not touched.

  

## Alerts

  

Business decision of 2026-10-30: alerts are shown in the portal (banner and System Health), `GET /api/alerts`, `/api/health` (an open error alert fails it), `/api/metrics` (`lbms_alerts_open`, `lbms_alerts_open_errors`) and the log. There is no outbound channel. The alert monitor checks every `ALERT_CHECK_SECONDS` (60) in its own thread, so a long sync cannot hide that data is getting stale; one process records them (`GET_LOCK('lbms:alerts:<schema>')`). Each alert is raised once, logged again every `ALERT_REPEAT_SECONDS` (3600) while open, and cleared when its condition is gone; `limit_alert_event` keeps the history.

  

| Alert | Severity | Condition |

|---|---|---|

| `ingestion_stale` | error | every active rule group read up to more than two intervals plus 10 minutes ago (lag from `lbms_ingestion_lag_seconds`) |

| `ingestion_never_read` | warn | an active rule's group never read, while no run is in progress |

| `run_failures` | error | three or more syncs failed in a row |

| `kyc_refresh` | warn | the daily KYC refresh failed twice in a row or is more than two hours overdue |

| `dead_letters` | warn (3+: error) | source windows that failed and were not read since |

| `read_model` | error | Redis unreachable, nothing published, or the latest publish failed |

| `rule_evaluation` | error | the re-evaluation after a Rule Book change failed |

  

## Restarts and failures

  

- **One evaluator.** The evaluator holds `GET_LOCK('lbms:evaluator:<schema>')` on a dedicated connection, so only one instance evaluates. If it dies, MySQL releases the lock.

- **Restart recovery.** On acquiring the lock:

  - runs left `RUNNING` are marked `ABANDONED`;

  - manual requests they had picked up are queued again;

  - work resumes from the day checkpoints.

- **Failed cycles.**

  - A failed cycle is recorded as `FAILED` with its error message.

  - Stored results keep being served, and the next cycle retries with backoff (see [RECOVERY.md](RECOVERY.md)).

  - A failing source query never runs longer than `SOURCE_QUERY_TIMEOUT_MS`.

- **Idempotent.** Re-running a cycle over unchanged data changes nothing. This is covered by tests.