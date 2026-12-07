---
date: 2026-12-07
phase: pipelines
topic: Backfill strategies: filling historical data gaps
---

# Backfill strategies: filling historical data gaps

*Pipelines and orchestration*

## Concept

Backfilling is the controlled reprocessing of historical data to populate gaps caused by schema changes, bug fixes, missing source records, or new transformations. Without a backfill strategy, you either live with incomplete historical context or risk reprocessing the entire pipeline and corrupting recent data. The key tension: backfills must be **idempotent** (safe to rerun) and **bounded** (specific to a date range or partition) so they don't collide with or duplicate incremental loads.

Backfills matter most when: (1) you discover a bug in transformation logic that affected months of data, (2) a new data source becomes available retroactively, (3) a dimension table changes and you need to recalculate aggregates, or (4) a partition scheme changes mid-pipeline. Without deliberate backfill design, teams either skip the work (accepting stale history) or trigger full refreshes that create race conditions with live incremental pipelines.

The core pattern uses **date/partition filtering** at ingestion and transformation to isolate historical work from operational loads. This requires explicit backfill runs marked separately in logs, deterministic ordering, and idempotent upserts instead of appends.

## Practice

**Problem:** You discovered that `job_work_from_home` was incorrectly mapped as `FALSE` for all remote positions posted before 2024-01-01. The source data was correct; the extraction logic had a bug. You need to reprocess those six months without affecting today's incremental load, and ensure the job_postings_fact table reflects the corrected values without duplicates.

```sql
-- Step 1: Identify the backfill window (the corrected logic runs here)
WITH backfill_window AS (
  SELECT 
    job_id,
    job_title_short,
    salary_year_avg,
    CASE 
      WHEN job_location ILIKE '%remote%' OR job_location = 'Anywhere' 
      THEN TRUE 
      ELSE FALSE 
    END AS job_work_from_home,
    job_posted_date
  FROM job_postings_raw
  WHERE job_posted_date >= '2023-07-01' 
    AND job_posted_date < '2024-01-01'
)
-- Step 2: Merge (upsert) only the backfill window into fact table
MERGE INTO job_postings_fact AS target
USING backfill_window AS source
ON target.job_id = source.job_id
WHEN MATCHED THEN 
  UPDATE SET 
    job_work_from_home = source.job_work_from_home,
    _updated_at = CURRENT_TIMESTAMP,
    _backfill_run_id = 'backfill_20240115_wfh_fix'
WHEN NOT MATCHED THEN 
  INSERT (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, _updated_at, _backfill_run_id)
  VALUES (source.job_id, source.job_title_short, source.salary_year_avg, source.job_work_from_home, source.job_posted_date, CURRENT_TIMESTAMP, 'backfill_20240115_wfh_fix');

-- Step 3: Run incremental load separately after backfill completes
-- (Scheduled 30 minutes later; uses job_posted_date >= CURRENT_DATE)
```

## Notes

- **Mistake: appending instead of upserting during backfill.** Using `INSERT` without deduplication causes duplicate job_ids. Always `MERGE` or delete-then-insert within the backfill window.
- **Mistake: backfill windows that overlap with running incremental jobs.** Add scheduling delays or explicit locking; tag backfill runs in `_backfill_run_id` to audit which load created each record.
- **Idempotency via date bounds**: Frame backfills as "reprocess [date_start, date_end)" so reruns of the same backfill produce identical results. Store the backfill definition (start, end, reason) in a metadata table for auditability.
- **Adjacent topics**: ties into partition pruning (backfill only affected partitions), idempotent transformations (same input → same output every time), and orchestration retry logic (backfill jobs should fail loudly if window logic is wrong, not silently duplicate).
- **Worth revisiting**: how to backfill computed columns that depend on dimensions (e.g., recalculating salary bands when a lookup table changes); handling cascading backfills across dependent tables.
