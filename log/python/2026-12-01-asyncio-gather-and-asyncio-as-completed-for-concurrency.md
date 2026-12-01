---
date: 2026-12-01
phase: python
topic: asyncio.gather and asyncio.as_completed for concurrency
---

# asyncio.gather and asyncio.as_completed for concurrency

*Python for data engineering*

## Concept

`asyncio.gather()` and `asyncio.as_completed()` are both ways to run multiple coroutines concurrently, but they differ in timing and result ordering. `gather()` waits for all tasks to finish and returns results in the original order—useful when you need all results before proceeding. `as_completed()` yields results as each task finishes, letting you process them incrementally—critical for data pipelines where you want to start consuming results from faster sources without waiting for slow ones.

In data engineering, this matters when you're fetching data from multiple APIs, databases, or external services simultaneously. Without concurrency primitives, you'd fetch sequentially (N tasks × slowest task = total time). With `gather()` or `as_completed()`, you pay only the cost of the slowest task. However, both fail silently if you don't handle exceptions properly—one failed coroutine in `gather()` can crash the whole batch unless you set `return_exceptions=True`. `as_completed()` requires you to catch exceptions per-task.

For data pipelines specifically: use `gather()` when loading dimension tables where you need atomicity (all-or-nothing), and `as_completed()` when streaming fact data or when early-arriving data can be written immediately.

## Practice

**Problem:** You're loading job posting facts from three regional APIs concurrently. Each API call takes 5–15 seconds and returns different volumes of records. You need to insert all results into the fact table, but you want to start writing to the database as soon as the first API responds, rather than waiting for all three.

```python
import asyncio
from typing import List
import aiohttp

async def fetch_job_postings(session: aiohttp.ClientSession, region: str, url: str) -> List[dict]:
    """Fetch job postings from regional API; raises on bad status."""
    async with session.get(url, timeout=20) as resp:
        resp.raise_for_status()
        return await resp.json()

async def load_fact_table(postings: List[dict]) -> None:
    """Insert batch of postings into job_postings_fact (pseudo-code)."""
    if not postings:
        return
    # INSERT ... VALUES ... parameterized query
    print(f"Loaded {len(postings)} records for region")

async def main():
    regions = {
        "us": "https://api.example.com/jobs/us",
        "eu": "https://api.example.com/jobs/eu",
        "apac": "https://api.example.com/jobs/apac",
    }
    
    async with aiohttp.ClientSession() as session:
        tasks = {
            asyncio.create_task(fetch_job_postings(session, region, url)): region
            for region, url in regions.items()
        }
        
        # Process results as they arrive, don't wait for all
        for future in asyncio.as_completed(tasks, timeout=30):
            try:
                postings = await future
                region = tasks[future]
                await load_fact_table(postings)
            except asyncio.TimeoutError:
                print(f"Timeout fetching {region}")
            except aiohttp.ClientError as e:
                print(f"API error for {region}: {e}")
            except Exception as e:
                print(f"Unexpected error for {region}: {e}")
```

## Notes

- **Exception handling:** `gather(return_exceptions=True)` returns exceptions as values instead of raising; `as_completed()` requires try–except per task. Choose based on whether one failure should stop the pipeline.
- **Timeout scope:** Set timeouts at both the task level (aiohttp) and the `as_completed(timeout=X)` level—the latter cancels all remaining tasks if any single batch exceeds the deadline.
- **Task tracking:** When using `as_completed()`, map tasks back to metadata (region, source ID) using a dict or namedtuple; don't rely on iteration order.
- **Connection pooling:** Reuse a single `aiohttp.ClientSession` and `asyncpg.Pool` across all coroutines; creating new connections per task defeats concurrency gains.
- **Revisit:** `asyncio.Queue` for producer–consumer pipelines; backpressure handling when downstream (database inserts) is slower than upstream (API fetches).
