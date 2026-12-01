---
date: 2026-12-01
phase: python
topic: httpx and aiohttp for concurrent API calls
---

# httpx and aiohttp for concurrent API calls

*Python for data engineering*

## Concept

`httpx` and `aiohttp` are async HTTP clients for Python that enable concurrent API calls without blocking. Unlike `requests`, which is synchronous, these libraries allow you to make hundreds of API calls in parallel by yielding control while waiting for responses. This matters enormously in data pipelines: fetching job postings from 10 different APIs sequentially takes 10× longer than fetching them concurrently, and that multiplier compounds across millions of records.

Both libraries use `async/await` syntax and require an event loop. `httpx` has a simpler API and mirrors `requests` closely, making it easier to refactor blocking code. `aiohttp` is lower-level and more flexible for custom connection pooling. Without async clients, pipelines bottleneck on I/O, turning what should be a 5-minute job into an hour of wall-clock time.

The critical difference from synchronous code: you must handle task gathering, timeout management, rate limiting, and retry logic explicitly. Bad implementations leak connections, hammer APIs with unthrottled requests, or crash on a single timeout instead of gracefully degrading.

## Practice

**Problem:** Load job postings from three external APIs concurrently, extract salary and location, and populate `job_postings_fact`. Each API endpoint returns 100–500 records with varying schema; some requests timeout or return 429 (rate limit). You need to retry intelligently, skip malformed records, and log failures without halting the entire load.

```python
import asyncio
import httpx
from typing import Optional
from datetime import datetime
from sqlalchemy import text, create_engine

async def fetch_job_postings(
    api_url: str, 
    client: httpx.AsyncClient,
    max_retries: int = 3
) -> list[dict]:
    """Fetch with exponential backoff retry."""
    for attempt in range(max_retries):
        try:
            resp = await client.get(api_url, timeout=10.0)
            resp.raise_for_status()
            return resp.json()
        except httpx.TimeoutException:
            if attempt == max_retries - 1:
                print(f"Timeout on {api_url} after {max_retries} attempts")
                return []
            await asyncio.sleep(2 ** attempt)
        except httpx.HTTPStatusError as e:
            if e.response.status_code == 429:
                await asyncio.sleep(5)
            elif e.response.status_code >= 500:
                if attempt < max_retries - 1:
                    await asyncio.sleep(2 ** attempt)
            else:
                print(f"HTTP {e.response.status_code} on {api_url}")
                return []
    return []

async def load_job_postings_concurrent(
    api_urls: list[str],
    db_url: str
) -> int:
    """Fetch from multiple APIs and load into job_postings_fact."""
    async with httpx.AsyncClient(limits=httpx.Limits(max_connections=10)) as client:
        tasks = [fetch_job_postings(url, client) for url in api_urls]
        results = await asyncio.gather(*tasks, return_exceptions=True)
    
    engine = create_engine(db_url)
    rows_inserted = 0
    
    for result in results:
        if isinstance(result, Exception):
            print(f"Task failed: {result}")
            continue
        
        for record in result:
            try:
                # Parse and validate; skip if schema doesn't match
                job_id = record.get("id")
                if not job_id:
                    continue
                
                salary = record.get("salary")
                salary_year_avg = None
                if isinstance(salary, (int, float)) and salary > 0:
                    salary_year_avg = int(salary)
                
                posted_date_str = record.get("posted_at", datetime.now().isoformat())
                try:
                    job_posted_date = datetime.fromisoformat(posted_date_str).date()
                except (ValueError, AttributeError):
                    job_posted_date = datetime.now().date()
                
                with engine.connect() as conn:
                    conn.execute(text("""
                        INSERT INTO job_postings_fact 
                        (job_id, job_title_short, salary_year_avg, 
                         job_work_from_home, job_posted_date, job_location)
                        VALUES (:id, :title, :salary, :remote, :posted, :location)
                    """), {
                        "id": str(job_id),
                        "title": record.get("title", "Unknown")[:100],
                        "salary": salary_year_avg,
                        "remote": record.get("remote", False),
                        "posted": job_posted_date,
                        "location": record.get("location", "Unknown")[:100]
                    })
