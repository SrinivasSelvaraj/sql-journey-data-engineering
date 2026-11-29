---
date: 2026-11-29
phase: python
topic: Context managers: __enter__, __exit__ and resource cleanup
---

# Context managers: __enter__, __exit__ and resource cleanup

*Python for data engineering*

## Concept

Context managers (`__enter__` and `__exit__`) automate setup and teardown of resources—database connections, file handles, temporary directories, API clients. Without them, you leak connections, leave files open, and scatter cleanup logic throughout your code. The `with` statement guarantees `__exit__` runs even if an exception occurs, making your pipelines resilient to mid-stream failures.

In data engineering, context managers are essential when your pipeline touches external systems: opening a database cursor, writing to S3, or staging temporary parquet files. If you manually manage these resources and your transform fails halfway through, `__exit__` still runs—the connection closes cleanly, the temp file gets deleted. This prevents cascading failures in later jobs and keeps your infrastructure stable.

Without context managers, you end up with error-prone try/finally blocks scattered everywhere, or worse, forgotten cleanup that starves your connection pool.

## Practice

**Problem:** Your pipeline reads from a PostgreSQL database, transforms job postings, and writes results. If the transform fails mid-stream, the connection remains open, eventually exhausting the pool and crashing subsequent jobs.

**Solution:** Wrap the database connection in a context manager.

```python
from contextlib import contextmanager
import psycopg2

@contextmanager
def get_db_connection(dsn: str):
    conn = psycopg2.connect(dsn)
    try:
        yield conn
    finally:
        conn.close()

def load_job_postings(dsn: str) -> list[dict]:
    with get_db_connection(dsn) as conn:
        cursor = conn.cursor()
        cursor.execute("""
            SELECT job_id, job_title_short, salary_year_avg, 
                   job_work_from_home, job_posted_date, job_location
            FROM job_postings_fact
            WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
        """)
        return [dict(zip([desc[0] for desc in cursor.description], row)) 
                for row in cursor.fetchall()]
        # cursor and conn close automatically, even if fetchall() fails
```

## Notes

- **Don't forget `finally`:** `__exit__` runs for both normal exit and exceptions; without it, cleanup is conditional and unreliable.
- **Suppress exceptions carefully:** Setting `suppress=True` in `contextlib.suppress()` swallows errors silently—useful for best-effort cleanup, dangerous for logic bugs.
- **Connection pooling layers (sqlalchemy, psycopg3 connection pools)** often provide their own context managers; wrap those instead of raw connections to get retry and health-check logic for free.
- **Adjacent to:** dependency injection (pass resources in, not globals), unit testing (mock `__enter__`/`__exit__`), and async/await (`async with` and `__aenter__`/`__aexit__`).
- **Common mistake:** creating a context manager but calling `__exit__` manually or conditionally; always use `with` to guarantee execution.
