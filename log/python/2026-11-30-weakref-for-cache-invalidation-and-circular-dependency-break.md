---
date: 2026-11-30
phase: python
topic: WeakRef for cache invalidation and circular dependency breaking
---

# WeakRef for cache invalidation and circular dependency breaking

*Python for data engineering*

## Concept

A `WeakRef` is a reference to an object that doesn't prevent garbage collection. Unlike normal Python references, a weak reference allows an object to be cleaned up when no strong references remain. In data pipelines, this matters most when caching query results or transformation outputs—you want stale cache entries to evaporate automatically when memory pressure rises, not leak indefinitely. Without `WeakRef`, circular dependencies between cache managers and data objects can cause reference cycles that the garbage collector must work harder to break, and cached objects persist long after the pipeline no longer needs them, bloating memory in long-running ETL jobs.

The practical scenario: a transform caches intermediate DataFrames keyed by input hash. If that cache holds strong references and the input object also references the cache (for validation metadata), you create a cycle. The DataFrame stays alive even after the job completes. With `WeakRef`, the cache entry vanishes when the input is no longer referenced elsewhere, and memory reclaims naturally. This is especially critical in streaming pipelines and scheduled jobs that run repeatedly—each cycle accumulates garbage without weak references.

## Practice

**Problem:** You build a job posting ETL cache that maps job_id to recent fact records. The cache manager holds a reference to each cached DataFrame, and the DataFrame holds a reference back to the cache for update metadata. After 10,000 job postings are cached, memory spikes because DataFrames never evict even after the posting expires from the source. How do you break the cycle and allow auto-eviction?

```python
from weakref import WeakValueDictionary
from typing import Optional
import pandas as pd

class JobPostingCache:
    def __init__(self):
        # WeakValueDictionary: values are garbage-collected when no strong refs exist
        self._cache: WeakValueDictionary = WeakValueDictionary()
    
    def get(self, job_id: int) -> Optional[pd.DataFrame]:
        return self._cache.get(job_id)
    
    def put(self, job_id: int, df: pd.DataFrame) -> None:
        self._cache[job_id] = df

class JobPostingTransform:
    def __init__(self, cache: JobPostingCache):
        self.cache = cache
    
    def enrich_posting(self, job_id: int, raw_row: dict) -> pd.DataFrame:
        # Check cache without creating a strong ref cycle
        cached = self.cache.get(job_id)
        if cached is not None:
            return cached
        
        # Build fact record
        fact_df = pd.DataFrame([{
            'job_id': job_id,
            'job_title_short': raw_row['title'],
            'salary_year_avg': raw_row['salary'],
            'job_work_from_home': raw_row['remote'],
            'job_posted_date': raw_row['posted_date'],
            'job_location': raw_row['location']
        }])
        
        self.cache.put(job_id, fact_df)
        return fact_df

# When enrich_posting() returns and fact_df goes out of scope,
# the WeakValueDictionary entry evicts automatically (unless held elsewhere)
```

## Notes

- **Mistake:** Using `WeakRef` on primitive types (int, str) fails silently—they're often interned and uncollectable. Weak refs only work on class instances and mutable types.
- **Mistake:** Assuming WeakRef is a memory panacea; it's a circuit-breaker for cycles, not a substitute for proper cache eviction policy (TTL, LRU, size limits).
- **Connection:** Related to `__del__` finalizers and context managers (`__enter__`/`__exit__`) for cleanup; prefer the latter for predictable resource release in pipelines.
- **Connection:** Ties to garbage collection tuning (`gc.collect()`, `gc.disable()`) in long-running workers; weak refs reduce the cleanup burden.
- **Revisit:** Python's `functools.lru_cache` uses strong refs; for data eng caches, compare `WeakValueDictionary` + TTL patterns versus external caches (Redis) for distributed pipelines.
