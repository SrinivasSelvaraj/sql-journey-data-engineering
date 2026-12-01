---
date: 2026-12-01
phase: python
topic: threading.Lock, RLock for concurrent pipeline stages
---

# threading.Lock, RLock for concurrent pipeline stages

*Python for data engineering*

## Concept

**threading.Lock** provides mutual exclusion (mutex) for a single thread to hold at a time, preventing race conditions when multiple pipeline stages access shared state. **threading.RLock** (reentrant lock) allows the *same* thread to acquire the lock multiple times without deadlock—essential when a thread calls nested functions that all need protection.

In data pipelines, locks matter when multiple worker threads write to a shared dictionary, list, or database connection pool. Without them, concurrent writes corrupt data: two threads increment a counter simultaneously, one write overwrites the other, or partial records flush mid-update. With locks, only one thread enters the critical section at a time, serializing access safely.

The cost is *throughput*: locked sections become bottlenecks. If your extract stage and transform stage both lock a shared job queue to pop items, they're no longer parallel—use queue.Queue instead. Locks are for protecting *state modification*, not for rate-limiting pipeline stages.

## Practice

**Problem:** A multi-threaded ETL ingests job postings from three API endpoints concurrently. Each thread calls `validate_job()` → `enrich_job()` → `upsert_job()`, where both validation and enrichment update a shared `job_cache` dict. Without synchronization, cache lookups return stale or partial data, causing duplicate inserts and missed deduplication.

```sql
-- After deduplication is fixed, fact table upsert:
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
VALUES 
  (%s, %s, %s, %s, %s, %s)
ON CONFLICT (job_id) DO UPDATE SET
  salary_year_avg = EXCLUDED.salary_year_avg,
  job_work_from_home = EXCLUDED.job_work_from_home,
  job_posted_date = EXCLUDED.job_posted_date,
  job_location = EXCLUDED.job_location
WHERE job_postings_fact.job_posted_date < EXCLUDED.job_posted_date;
```

**Python solution:** Use RLock because `validate_job()` and `enrich_job()` both need cache access:
```python
import threading

job_cache = {}
cache_lock = threading.RLock()

def validate_job(job: dict) -> bool:
    with cache_lock:
        cached = job_cache.get(job['id'])
        if cached:
            return cached['valid']
        # ... validation logic ...
        job_cache[job['id']] = {'valid': True}
    return True

def enrich_job(job: dict) -> dict:
    with cache_lock:  # Same thread can re-enter
        if job['id'] in job_cache:
            job.update(job_cache[job['id']].get('enrichments', {}))
        # ... enrichment logic ...
        job_cache[job['id']].setdefault('enrichments', {}).update(enriched)
    return job
```

## Notes

- **Lock ordering:** If your pipeline holds Lock A then acquires Lock B, every thread must do so in the same order. Reversed order causes deadlock. Document or use a single global lock per pipeline stage.
- **Avoid locks in I/O:** Never hold a lock while calling SQL, HTTP, or file operations. Lock only the memory read/write; fetch data outside the lock first.
- **queue.Queue is better for pipelines:** If you're using locks to synchronize producer–consumer stages, use `queue.Queue(maxsize=10)` instead—it has built-in thread-safety and backpressure without explicit lock management.
- **Test with ThreadSanitizer:** Run `python -m pytest --tb=short` with `TSAN_OPTIONS=verbosity=1` to detect race conditions in test; pure code review misses subtle timing bugs.
- **RLock overhead:** RLock tracks the owner thread; it's slightly slower than Lock. Use Lock unless you *know* the same thread re-enters; over-using RLock masks design problems (nested function coupling).
