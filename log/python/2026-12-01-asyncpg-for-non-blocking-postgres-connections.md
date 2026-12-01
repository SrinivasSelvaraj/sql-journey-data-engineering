---
date: 2026-12-01
phase: python
topic: asyncpg for non-blocking Postgres connections
---

# asyncpg for non-blocking Postgres connections

*Python for data engineering*

## Concept

asyncpg is a native async PostgreSQL driver for Python that executes queries without blocking the event loop. Unlike psycopg2 (synchronous), asyncpg allows you to run multiple database operations concurrently—critical when your pipeline fetches from APIs, transforms batches, and writes to Postgres simultaneously. Without it, a slow query blocks your entire process; with it, you can query while writing and downloading in parallel.

The practical win: if you're building a data pipeline that ingests job postings from an API, transforms them, and loads them to Postgres, asyncpg lets you fetch the next API page while the previous batch is still being inserted. This matters most when I/O latency dominates—network calls, database round-trips, or disk writes. psycopg2 forces you to wait for each operation sequentially, which turns minutes of CPU time into hours of wall-clock time.

It breaks without it because pipeline orchestrators (Airflow, Dagster) run tasks in event loops; blocking drivers deadlock or timeout. Type hints and error handling also become harder—asyncpg's structured concurrency forces you to reason about cancellation, connection pools, and timeouts explicitly.

## Practice

**Problem:** Load 10,000 job postings into `job_postings_fact` from an API endpoint, but validate each row for nulls and date format before insert. If you use psycopg2 in a loop, the pipeline takes 2–3 minutes; you want to batch-insert 100 rows at a time while validating the next batch.

```sql
-- Create the table with constraints to enforce data quality
CREATE TABLE job_postings_fact (
    job_id BIGINT PRIMARY KEY,
    job_title_short VARCHAR(255) NOT NULL,
    salary_year_avg NUMERIC(12, 2),
    job_work_from_home BOOLEAN NOT NULL DEFAULT FALSE,
    job_posted_date DATE NOT NULL,
    job_location VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Use COPY or executemany for batch inserts; asyncpg supports both
-- Example: prepare and executemany (fastest for large batches)
PREPARE insert_jobs AS
  INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
  VALUES ($1, $2, $3, $4, $5, $6)
  ON CONFLICT (job_id) DO UPDATE SET job_posted_date = EXCLUDED.job_posted_date;
```

```python
import asyncpg
from datetime import datetime
from typing import List, Dict

async def load_jobs_async(jobs: List[Dict]) -> None:
    pool = await asyncpg.create_pool("postgresql://user:pass@localhost/jobs_db", min_size=5, max_size=10)
    
    # Validate and batch
    validated = []
    for job in jobs:
        if not job.get("job_id") or not job.get("job_posted_date"):
            continue  # Skip incomplete rows
        try:
            posted = datetime.strptime(job["job_posted_date"], "%Y-%m-%d").date()
        except ValueError:
            continue
        validated.append((job["job_id"], job["job_title_short"], job.get("salary_year_avg"),
                         job.get("job_work_from_home", False), posted, job["job_location"]))
    
    # Insert in batches of 100 concurrently
    batch_size = 100
    async with pool.acquire() as conn:
        for i in range(0, len(validated), batch_size):
            batch = validated[i:i+batch_size]
            await conn.executemany(
                "INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location) VALUES ($1, $2, $3, $4, $5, $6)",
                batch
            )
    await pool.close()
```

## Notes

- **Connection pooling is mandatory.** Create once at startup (`create_pool`), reuse connections. Opening a new connection per query destroys async benefits and exhausts system resources.
- **Type hints + asyncpg** work beautifully together—use `asyncpg.Record` and type your query results so validation fails early in CI, not in production.
- **Watch for `asyncio` foot-guns:** Forgetting `await`, mixing blocking code (requests library) with async code, or using psycopg2 inside an async function will silently deadlock. Use `httpx` for async HTTP instead.
- **Connection timeouts and backpressure matter.** Set `command_timeout` and `timeout` on pool creation; if Postgres falls behind, the pipeline should fail fast and retry, not hang forever.
- **Revisit: asyncio.gather() for fan-out queries**, prepared statements for security, and transaction isolation levels (especially for
