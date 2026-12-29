---
date: 2026-12-29
phase: python
topic: signal module: SIGTERM, SIGINT handling in long jobs
---

# signal module: SIGTERM, SIGINT handling in long jobs

*Python for data engineering*

## Concept

Long-running data pipelines (ETL jobs, batch processors, stream consumers) often need to shut down gracefully when interrupted—either by operator request (Ctrl+C, SIGINT) or by orchestrators like Airflow or Kubernetes (SIGTERM). Without signal handlers, your process may terminate mid-transaction, leaving partial writes, dangling database connections, or corrupted state files.

SIGINT (signal 2) is sent interactively; SIGTERM (signal 15) is the standard shutdown signal from schedulers. By registering handlers with Python's `signal` module, you can catch these signals, flush buffers, close connections, commit/rollback transactions, and clean up temporary files before exiting. This prevents data loss and makes your pipeline restartable without manual intervention.

Without handlers, KeyboardInterrupt or abrupt termination will skip cleanup logic entirely—especially problematic if you're writing to data lakes, updating control tables, or holding locks. A well-designed pipeline treats shutdown signals as a first-class concern, not an afterthought.

## Practice

**Problem:** A job that reads job postings from an API, transforms them, and inserts batches into `job_postings_fact`. If the process is killed mid-batch, you risk duplicate or incomplete rows. How do you ensure the last batch is committed (or rolled back cleanly)?

```python
import signal
import sys
from contextlib import contextmanager

class JobPostingPipeline:
    def __init__(self, db_conn):
        self.db_conn = db_conn
        self.batch = []
        self.shutdown_requested = False
        signal.signal(signal.SIGTERM, self._handle_shutdown)
        signal.signal(signal.SIGINT, self._handle_shutdown)
    
    def _handle_shutdown(self, signum, frame):
        self.shutdown_requested = True
        print(f"Shutdown signal {signum} received. Flushing batch...")
    
    def process_postings(self, posting_iterable):
        for posting in posting_iterable:
            if self.shutdown_requested:
                self.flush_batch()
                sys.exit(0)
            
            transformed = {
                'job_id': posting['id'],
                'job_title_short': posting['title'][:50],
                'salary_year_avg': posting.get('salary'),
                'job_work_from_home': posting.get('remote', False),
                'job_posted_date': posting['posted_at'],
                'job_location': posting['location']
            }
            self.batch.append(transformed)
            
            if len(self.batch) >= 1000:
                self.flush_batch()
    
    def flush_batch(self):
        if not self.batch:
            return
        try:
            cursor = self.db_conn.cursor()
            cursor.executemany(
                """INSERT INTO job_postings_fact 
                   (job_id, job_title_short, salary_year_avg, 
                    job_work_from_home, job_posted_date, job_location)
                   VALUES (?, ?, ?, ?, ?, ?)""",
                [(r['job_id'], r['job_title_short'], r['salary_year_avg'],
                  r['job_work_from_home'], r['job_posted_date'], r['job_location'])
                 for r in self.batch]
            )
            self.db_conn.commit()
            print(f"Flushed {len(self.batch)} rows")
            self.batch.clear()
        except Exception as e:
            self.db_conn.rollback()
            print(f"Error flushing batch: {e}")
            raise
```

## Notes

- **Don't ignore SIGTERM in containerized/orchestrated environments.** Kubernetes, Docker Compose, and Airflow send SIGTERM before SIGKILL; ignoring it causes force-kill delays and lost cleanup.
- **Set a grace period.** After catching the signal, give your process a few seconds to flush; use `signal.alarm()` or a timeout thread to enforce hard shutdown if cleanup hangs.
- **Test shutdown paths explicitly.** Mock SIGTERM/SIGINT in unit tests (using `pytest-timeout` or `unittest.mock.patch('signal.signal')`); verify rollback and resource cleanup happen.
- **Connects to:** context managers (`__enter__/__exit__`), database connection pooling, state checkpointing (store job position to resume), and observability (log all shutdown events).
- **Revisit:** `atexit` module for simpler cases, `asyncio.CancelledError` for async pipelines, and idempotency—design inserts/updates so re-running the same batch is safe.
