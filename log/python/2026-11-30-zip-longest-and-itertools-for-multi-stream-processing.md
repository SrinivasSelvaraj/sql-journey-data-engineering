---
date: 2026-11-30
phase: python
topic: zip_longest and itertools for multi-stream processing
---

# zip_longest and itertools for multi-stream processing

*Python for data engineering*

## Concept

`zip_longest` from `itertools` combines multiple sequences of *unequal length* by padding shorter sequences with a fill value (default `None`), whereas built-in `zip()` stops at the shortest sequence. In data pipelines, you often receive streams from different sources—API pages, database queries, file chunks—that arrive at different rates or have incomplete batches. Without `zip_longest`, you silently drop records; with it, you can detect and handle misalignment explicitly.

The critical use case: reconciliation loops where you need to match records across two datasets (e.g., expected job postings vs. scraped postings, or yesterday's snapshot vs. today's). If one stream ends early, `zip()` discards the tail, corrupting your diff logic. `zip_longest` lets you detect orphaned records—those present in one stream but not the other—by checking for `None` values in your alignment key.

Without careful handling of unequal-length streams, your ETL fails silently: metrics are under-counted, reconciliations pass falsely, and data quality issues hide until aggregation time.

## Practice

**Problem:** You have two job posting feeds that should contain matching records. Feed A (database) has 1,500 records; Feed B (API) has 1,487. You need to identify which job IDs appear in only one feed, and flag potential data loss.

```python
from itertools import zip_longest
from typing import NamedTuple, Optional

class JobRecord(NamedTuple):
    job_id: int
    job_title_short: str
    salary_year_avg: Optional[int]

def reconcile_feeds(
    db_feed: list[JobRecord],
    api_feed: list[JobRecord]
) -> tuple[list[int], list[int]]:
    """
    Returns (db_only_ids, api_only_ids) for mismatch analysis.
    Both feeds assumed sorted by job_id.
    """
    db_only, api_only = [], []
    
    for db_rec, api_rec in zip_longest(db_feed, api_feed, fillvalue=None):
        if db_rec is None:
            api_only.append(api_rec.job_id)
        elif api_rec is None:
            db_only.append(db_rec.job_id)
        elif db_rec.job_id != api_rec.job_id:
            # Streams out of sync; flag both
            db_only.append(db_rec.job_id)
            api_only.append(api_rec.job_id)
    
    return db_only, api_only

# Usage
db_jobs = [JobRecord(1, "Data Eng", 120000), JobRecord(2, "Analyst", 90000)]
api_jobs = [JobRecord(1, "Data Eng", 120000), JobRecord(3, "ML Eng", 150000)]
missing_db, missing_api = reconcile_feeds(db_jobs, api_jobs)
print(f"In DB only: {missing_db}, In API only: {missing_api}")
# Output: In DB only: [2], In API only: [3]
```

## Notes

- **Gotcha:** `zip_longest(fillvalue=None)` can mask real `None` values in your data; use a sentinel object (`_MISSING = object()`) for unambiguous detection.
- **Sorting prerequisite:** Reconciliation requires both streams sorted on the join key; unsorted feeds produce false orphan flags.
- **Memory trade-off:** Materializing both feeds into lists kills streaming efficiency; prefer generators + deque for bounded-window comparisons on massive datasets.
- **SQL equivalent:** `FULL OUTER JOIN` with `WHERE` conditions on nulls achieves the same reconciliation; consider pushing the logic downstream if data volumes exceed process memory.
- **Revisit:** Combine with `groupby()` for windowed multi-stream merges; with `tee()` for fan-out scenarios where one stream feeds multiple consumers.
