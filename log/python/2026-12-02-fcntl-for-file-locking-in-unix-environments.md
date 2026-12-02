---
date: 2026-12-02
phase: python
topic: fcntl for file locking in Unix environments
---

# fcntl for file locking in Unix environments

*Python for data engineering*

## Concept

`fcntl` (file control) is a Unix system call that enforces advisory locks on files, preventing concurrent processes from corrupting shared state during writes. In data pipelines, this matters when multiple workers read-transform-write to the same file or database connection pool—without locking, race conditions cause data loss, partial writes, or corrupted state files. Python's `fcntl.flock()` and `fcntl.lockf()` provide OS-level mutual exclusion; they're advisory (the OS won't *prevent* unlocked access, but cooperating processes respect the lock) and block by default until the lock is acquired or you specify non-blocking mode.

Without file locking, concurrent pipeline runs overwrite checkpoints, duplicate records, or lose intermediate results. This is especially critical in ETL where idempotency and exactly-once semantics depend on atomic state updates. `fcntl` is Unix/Linux only—Windows uses different mechanisms (`msvcrt.locking`)—so production code must handle platform differences or use higher-level abstractions like SQLite (which handles locking internally) or distributed locks (Redis, etcd).

## Practice

**Problem:** A data pipeline fetches job postings, transforms them, and writes to a local parquet checkpoint. Multiple scheduler instances run the same job daily; without coordination, they corrupt the checkpoint file or write duplicate facts.

```sql
-- Solution: use SQLite as a lightweight lock + checkpoint store
-- (not SQL for the job_postings_fact, but the locking pattern)

CREATE TABLE pipeline_lock (
  pipeline_name TEXT PRIMARY KEY,
  locked_at TIMESTAMP,
  worker_id TEXT
);

CREATE TABLE checkpoint (
  pipeline_name TEXT PRIMARY KEY,
  last_processed_job_id INTEGER,
  last_run_timestamp TIMESTAMP
);

-- In Python, wrap the transform with fcntl or use SQLite's exclusive transaction:
BEGIN EXCLUSIVE;
  INSERT OR REPLACE INTO pipeline_lock (pipeline_name, locked_at, worker_id)
  VALUES ('fetch_job_postings', datetime('now'), ?);
  
  INSERT OR REPLACE INTO checkpoint (pipeline_name, last_processed_job_id, last_run_timestamp)
  SELECT 'fetch_job_postings', MAX(job_id), datetime('now')
  FROM job_postings_fact
  WHERE job_posted_date >= date('now', '-1 day');
COMMIT;
```

Alternatively, use `fcntl.flock()` on a lock file before writing the parquet:
```python
import fcntl
with open('/var/data/pipeline.lock', 'w') as lock_file:
    fcntl.flock(lock_file, fcntl.LOCK_EX)  # exclusive lock; blocks if held
    # write checkpoint and parquet atomically here
    fcntl.flock(lock_file, fcntl.LOCK_UN)
```

## Notes

- **Platform coupling:** `fcntl` is Unix-only; use `pathlib` + conditional imports or `filelock` package for cross-platform code.
- **Advisory, not mandatory:** locks don't prevent non-cooperating processes; design assumes all workers respect the lock protocol.
- **Deadlock risk:** if worker A holds lock on file X waiting for Y, and worker B holds Y waiting for X, the pipeline hangs indefinitely. Use timeouts (`fcntl.lockf()` with `LOCK_NB` + retry logic).
- **Adjacent topics:** distributed locks (Redis `SET NX`, Zookeeper), database transactions (SERIALIZABLE isolation, row-level locking), and checkpoint management in Airflow/Spark.
- **Revisit:** testing file locking is tricky in unit tests (use `pytest-timeout`, mock `fcntl`, or separate integration tests); production use case likely involves state management (DLT, Delta Lake) rather than raw `fcntl`.
