# RBI Lambda: run each query in its own subprocess

  

## Context

Today a run executes in a background thread inside a gunicorn worker (4 workers, each a long-lived process), and all 15 queries run in that same process. Memory use while streaming stays flat, but CPython and glibc don't reliably give freed memory back to the OS. After a big export, a gunicorn worker can keep an elevated memory footprint (RSS) indefinitely: the openpyxl writer buffers, the pymysql socket buffers and the boto3 upload threads all stay allocated.

  

Requirement: **each query runs in its own subprocess, and all of its memory is released when it finishes.** The web worker should hold nothing heavy.

  

The repo already solves this for DB Eye in `dbeye/job_runner.py` (`run_job_process`):

- It uses multiprocessing's `"spawn"` start method, so the child doesn't inherit DB connections or boto3 clients.

- The child's target is a module-level function.

- Only a small JSON-safe summary comes back through a `ctx.Queue`.

- The OS reclaims everything when the child exits.

- It's already used from inside gunicorn by DB Eye's `api_run_now`.

  

I'll follow the same pattern.

  

## Design

**Parent** (the existing background thread in the gunicorn worker, `run_all`) becomes a lightweight orchestrator. For each configured query it:

1. Marks the query `running` and saves the state file, as today.

2. Starts one spawned child: `ctx.Process(target=_query_process, args=(query_index, run, result_queue), daemon=True)`.

3. Waits by polling `result_queue.get(timeout=1)` while the child is alive. It reads the queue *before* joining, so a child can never block on a full pipe.

   - During the wait, if the run's cancel flag is set and the child is still alive 15 s later, it calls `process.terminate()`. That's a backstop to the existing `KILL QUERY`.

4. Calls `process.join()`, closes the queue and merges the returned summary into the query's result.

   - If the child exits without sending a result (crash, out-of-memory kill, terminate), the query is marked failed: `Query subprocess exited unexpectedly (exit code N)`. If the cancel flag was set, it's marked `cancelled` instead.

5. Saves the state file, then starts the next query, which gets a brand-new process.

  

**Child** (`_query_process`, module-level in `rbilambda/runner.py`, so spawn can import it) runs the current `_run_one` logic unchanged:

- It loads the DB config and creates the S3 client itself, since spawn gives it a fresh interpreter, streams the query into the temp .xlsx with multi-sheet splitting, uploads it to S3 and deletes the temp file.

- Before executing, it writes its MySQL `connection_id` into the run state file. The parent is idle-waiting then, so there's only one writer. The kill button's `KILL QUERY` from `routes.py` keeps working unchanged.

- It checks the cancel flag every 5,000 rows, as it does now.

- It puts one small dict on the queue: `{"status", "rows", "sheets", "s3_uri"}`, or `{"status": "failed"|"cancelled", "error", "traceback"}`. Rows never cross the process boundary.

- It exits normally, so atexit hooks (e.g. openpyxl's temp-file cleanup) run, and the OS reclaims all of its memory.

- The parent logs a child failure with `logger.error(... traceback)`, because the child can't use Flask's logger.

  

**What stays in the web worker:** only the run dict (about 15 small entries) and the thread. `_db_config()` and `_s3()` are no longer called in the parent. The exception is `kill_query()`, called from the kill route, which needs only a small DB config.

  

**Behaviour that doesn't change:**

- One file per query, the same S3 folders and names, splitting at 10 lakh rows per sheet.

- The state file, the modal and history, dead-worker detection, and one run at a time.

- Queries still run one after another, never in parallel, so peak usage is one query's worth.

  

## Files

- `rbilambda/runner.py` (the only real change):

  - Add `_query_process()`, which is the child entry point.

  - Replace the in-process `_run_one(...)` call in `run_all()` with a new `_run_in_subprocess(i, query, run, logger)` that runs the spawn/wait/terminate/join sequence above.

  - `_export_to_xlsx` and `_run_one` stay as they are and are called inside the child.

  - Update the module docstring, citing `dbeye/job_runner.py` as the pattern.

- No changes to routes, the UI or `run_state.py`.

  

## Verification

1. **Memory release:** a script that runs `run_all` with DB and S3 mocked, where a fake cursor streams 1,000,000 rows per query. Using `psutil`, check that:

   - the parent's memory footprint (RSS) stays about flat between queries;

   - each query runs under a different child process id (PID);

   - no child processes remain afterwards (`psutil.Process().children() == []`).

   Spawn doesn't inherit mocks, so `_run_in_subprocess` will take an optional `target=` argument that defaults to `_query_process`. The test passes a function from a scratchpad module that patches `pymysql.connect` and `_s3` inside the child and then calls the real `_query_process`. That works because spawn gives the child the parent's `sys.path`.

2. **Kill mid-query:** the kill flow still ends as `cancelled`. Also check the terminate backstop by making a child ignore `KILL QUERY` (a fake cursor that sleeps) and confirming it's terminated about 15 s after the kill.

3. **Child crash:** a child that calls `os._exit(3)` marks that query `failed`, with exit code 3 in the message, and the remaining queries still run.

4. **Regression:** the existing runner test, kill test and sheet-splitting test pass, adapted for the subprocess boundary.

5. **Real app locally:** run `python wsgi.py` and trigger a run from the page against the local DB. Watch Task Manager: a Python child process appears per query and disappears after each one, and the web process's memory doesn't grow.