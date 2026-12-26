---
date: 2026-12-26
phase: python
topic: gc module: detecting cycles, forcing collection
---

# gc module: detecting cycles, forcing collection

*Python for data engineering*

## Concept

Python's garbage collector (gc module) automatically reclaims memory, but *circular references* can delay or prevent cleanup—a problem in long-running data pipelines where leaked objects accumulate. When object A references B and B references A, neither drops to zero refcount and automatic cleanup stalls. The gc module detects these cycles via mark-and-sweep, but detection isn't free: it trades CPU for memory. In pipelines processing millions of records, unbounded object retention causes memory bloat, OOM kills, and unpredictable slowdowns mid-job.

You need explicit gc control when: building ETL loops that spawn temporary objects (dataframes, connections, parsed records), running in memory-constrained environments (containers, Lambda), or testing code that must release resources deterministically. Without it, your pipeline may crash on day 2 of a week-long backfill, or fail in CI because tests leak file handles. `gc.collect()` forces collection immediately; `gc.set_debug(gc.DEBUG_SAVEALL)` and `gc.garbage` let you inspect what wasn't freed.

## Practice

**Problem:** A data pipeline reads 10M job postings from S3, transforms each record into a dict with nested references (job details, employer metadata, historical salary records), loads to Postgres, then moves to the next batch. After 500K records, memory stays at 2GB even though each batch should fit in 100MB. Tests pass individually but fail in bulk load due to unclosed connections.

```sql
-- After running pipeline with gc.collect() inserted after each batch:
-- Memory stabilizes at ~150MB per 100K records

-- In Python, the fix looks like:
import gc

for batch in read_batches(source_s3, size=100_000):
    records = [transform_job_posting(r) for r in batch]
    load_to_postgres(records)
    del records  # explicit deletion
    gc.collect()  # force cycle detection & cleanup
    gc.collect()  # sometimes needs two passes for nested cycles
```

The INSERT into `job_postings_fact` succeeds because connections close after `gc.collect()` releases the transform dicts holding implicit connection refs.

## Notes

- **Mistake:** Calling `gc.collect()` in tight loops (per-record). It's expensive; batch it. Collect once per 10–100K records, not per row.
- **Mistake:** Assuming `del` alone frees memory. `del` only removes the reference; if cycles exist, the object stays until gc runs.
- **Connection to context managers:** Always use `with` for files, DB connections, and resource pools—they're more reliable than relying on gc. Combine both: `with` for scope + `gc.collect()` after high-volume loops.
- **Testing tip:** Use `gc.set_debug(gc.DEBUG_SAVEALL)` and inspect `gc.garbage` during unit tests to catch leaked cycles before production. This reveals circular refs in your transform functions.
- **Adjacent: weakref module.** For optional back-references in caches or graph structures, use `weakref` to avoid cycles entirely rather than chasing them later.
