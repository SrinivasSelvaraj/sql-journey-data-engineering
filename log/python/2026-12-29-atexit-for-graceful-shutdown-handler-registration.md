---
date: 2026-12-29
phase: python
topic: atexit for graceful shutdown handler registration
---

# atexit for graceful shutdown handler registration

*Python for data engineering*

## Concept

`atexit` is a Python standard library module that registers functions to run when a program terminates—normally or via exception. In data pipelines, this ensures cleanup happens reliably: closing database connections, flushing buffers to cloud storage, releasing file locks, or writing final audit logs. Without it, abrupt exits (crashes, KeyboardInterrupt, or uncaught exceptions) leave resources dangling and partial state on disk, corrupting downstream jobs or causing connection pool exhaustion.

The critical difference from try/finally: `atexit` handlers run *after* your main code completes, making them ideal for process-level cleanup rather than operation-level. A pipeline that extracts 10M job postings and crashes mid-transform risks leaving an open S3 connection and incomplete Parquet file; `atexit` ensures the connection closes and metadata logs the failure state so the next run knows where to resume.

## Practice

**Problem:** A job posting ingestion pipeline reads from an API, writes to PostgreSQL, and logs metrics to a local JSON file. If the script crashes mid-load, the database connection hangs open and the metrics file never flushes, leaving the next run unable to connect and no visibility into what failed.

**Solution:**

```python
import atexit
import json
import psycopg2
from typing import Any

class PipelineManager:
    def __init__(self, db_conn_str: str, metrics_file: str):
        self.conn = psycopg2.connect(db_conn_str)
        self.metrics_file = metrics_file
        self.metrics: dict[str, Any] = {"rows_loaded": 0, "errors": []}
        atexit.register(self._cleanup)
    
    def _cleanup(self) -> None:
        """Registered cleanup handler: runs on any exit."""
        try:
            if self.conn and not self.conn.closed:
                self.conn.close()
                print("✓ Database connection closed")
        except Exception as e:
            print(f"✗ Error closing connection: {e}")
        
        try:
            with open(self.metrics_file, 'w') as f:
                json.dump(self.metrics, f, indent=2)
                print(f"✓ Metrics flushed to {self.metrics_file}")
        except Exception as e:
            print(f"✗ Error writing metrics: {e}")
    
    def load_jobs(self, records: list[dict]) -> None:
        cursor = self.conn.cursor()
        try:
            for record in records:
                cursor.execute(
                    "INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location) "
                    "VALUES (%s, %s, %s, %s, %s, %s)",
                    (record['job_id'], record['title'], record['salary'], record['remote'], record['date'], record['location'])
                )
                self.metrics["rows_loaded"] += 1
            self.conn.commit()
        except Exception as e:
            self.conn.rollback()
            self.metrics["errors"].append(str(e))
            raise
        finally:
            cursor.close()

# Usage: handlers run even if load_jobs() raises an exception
manager = PipelineManager("postgresql://user:pass@localhost/jobs_db", "metrics.json")
manager.load_jobs(job_records)  # If this crashes, _cleanup() still runs
```

## Notes

- **Register early, specific handlers:** Call `atexit.register()` immediately after resource allocation; avoid registering broad catch-all handlers that mask bugs. Stack multiple handlers if needed (they run in reverse order).
- **Don't rely on return codes:** `atexit` runs on all exits (success, exception, signal), but doesn't change the exit code—use explicit logging or state files to signal failure to orchestrators (Airflow, dbt, cron).
- **Context managers often better:** For single resources, `with` blocks (context managers, `__enter__`/`__exit__`) are clearer and more Pythonic; use `atexit` only for process-level or cross-module cleanup.
- **Watch for handler exceptions:** Exceptions in `atexit` handlers don't stop subsequent handlers but can mask the original error. Always wrap handlers in try/except and log failures.
- **Adjacent: signal handlers, finally blocks, context.asynccontextmanager:** For async pipelines use `asyncio.Runner` context manager; for multi-process work, combine `atexit` with `signal.signal()` to handle SIGTERM gracefully.
