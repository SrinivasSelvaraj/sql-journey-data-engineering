---
date: 2026-12-01
phase: python
topic: asyncio basics: coroutines, tasks and event loops
---

# asyncio basics: coroutines, tasks and event loops

*Python for data engineering*

## Concept

Asyncio enables concurrent I/O-bound operations within a single thread using coroutines (functions defined with `async def`), tasks (wrapped coroutines), and an event loop (the scheduler). In data pipelines, this matters because you often fetch from multiple APIs, query databases, or read files simultaneously—asyncio lets you avoid blocking while waiting for I/O, keeping your CPU responsive and reducing total runtime. Without it, a pipeline that hits five slow APIs sequentially takes 5× longer; with asyncio, they run concurrently in roughly the time of the slowest one.

The event loop is the core: it manages which coroutine runs when, automatically pausing coroutines at `await` points and resuming them when I/O completes. Tasks are simply coroutines scheduled on the loop; they let you fire-and-forget or gather multiple operations. Without understanding when to use `async`/`await`, when to create tasks with `asyncio.create_task()`, and how to handle exceptions across concurrent work, you'll either block your pipeline unnecessarily or lose errors silently.

## Practice

**Problem:** You have a fact table `job_postings_fact` populated from an API that returns batches of job postings. You need to fetch posting details from an external enrichment service (simulated slow API calls) for 1000 job IDs, then INSERT them. Write an async Python function that fetches 10 IDs concurrently without overloading the API, handles timeouts gracefully, and logs failures per job_id.

```python
import asyncio
import aiohttp
import logging
from typing import List, Dict

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

async def fetch_job_details(job_id: int, session: aiohttp.ClientSession) -> Dict | None:
    """Fetch enrichment data for a single job_id; return None on timeout/error."""
    try:
        async with session.get(
            f"https://api.example.com/jobs/{job_id}",
            timeout=aiohttp.ClientTimeout(total=5)
        ) as resp:
            if resp.status == 200:
                return await resp.json()
            else:
                logger.warning(f"job_id={job_id}: HTTP {resp.status}")
                return None
    except asyncio.TimeoutError:
        logger.error(f"job_id={job_id}: timeout")
        return None
    except Exception as e:
        logger.error(f"job_id={job_id}: {type(e).__name__}: {e}")
        return None

async def enrich_job_postings(job_ids: List[int], concurrency: int = 10) -> Dict[int, Dict]:
    """Fetch details for all job_ids with max concurrency limit."""
    results = {}
    sem = asyncio.Semaphore(concurrency)
    
    async def bounded_fetch(job_id: int, session: aiohttp.ClientSession):
        async with sem:
            data = await fetch_job_details(job_id, session)
            if data:
                results[job_id] = data
    
    async with aiohttp.ClientSession() as session:
        tasks = [bounded_fetch(jid, session) for jid in job_ids]
        await asyncio.gather(*tasks, return_exceptions=False)
    
    return results

# Usage: enriched = asyncio.run(enrich_job_postings(job_ids))
# Then INSERT INTO job_postings_fact ... WHERE enriched[job_id] is not None
```

## Notes

- **Semaphore throttling:** Use `asyncio.Semaphore()` to cap concurrent requests; without it, 1000 tasks fire immediately and crash the API or your connection pool.
- **Don't block the loop:** Never call blocking functions (like `requests.get()`) inside async code; use async libraries (`aiohttp`, `asyncpg`) or run blocking code in a thread pool with `loop.run_in_executor()`.
- **Exception handling with gather:** Use `return_exceptions=True` only if you need partial results; with `False`, the first exception cancels remaining tasks—intentional, but easy to miss.
- **Testing asyncio:** Use `pytest-asyncio` and `pytest.mark.asyncio`; mock with `AsyncMock` from `unittest.mock` to avoid real API calls during unit tests.
- **Adjacent topics:** Understand event loop lifecycle (`asyncio.run()` creates and closes one), task cancellation (`asyncio.CancelledError`), and when to use `asyncio.create_task()` vs. `await` directly.
