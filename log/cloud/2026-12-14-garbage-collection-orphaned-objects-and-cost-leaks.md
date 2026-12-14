---
date: 2026-12-14
phase: cloud
topic: Garbage collection: orphaned objects and cost leaks
---

# Garbage collection: orphaned objects and cost leaks

*Cloud platforms and storage*

## Concept

Orphaned objects are database artifacts—temporary tables, indexes, materialized views, intermediate datasets—that persist after their originating process completes or fails, consuming storage and compute resources without providing value. In cloud platforms (Snowflake, BigQuery, Redshift), you pay per GB stored and per query compute second, so orphaned objects become direct cost leaks. Without active garbage collection, temporary staging tables from failed ETL jobs, unused indexes built during development, or snapshot tables created for debugging accumulate silently. A single abandoned 100GB materialized view costs $2–5 USD monthly in cloud storage alone; multiply across dozens of jobs and months of neglect, and waste scales quickly. Query performance also degrades when the query optimizer must evaluate stale indexes or when storage quotas fill, forcing throttling.

## Practice

**Problem:** Your data pipeline creates temporary staging tables (`job_postings_staging_*`) daily to deduplicate and clean job posting records before loading into `job_postings_fact`. Due to a week-long bug in your error handler, failed runs left behind 47 staging tables. Queries against `job_postings_fact` now run slower, and your Snowflake bill jumped. How do you identify and clean orphaned objects?

```sql
-- Identify orphaned staging tables (older than 7 days, no recent queries)
SELECT table_name, created, last_altered, 
  DATEDIFF(day, last_altered, CURRENT_DATE) AS days_since_modified
FROM information_schema.tables
WHERE table_schema = 'raw' 
  AND table_name LIKE 'job_postings_staging_%'
  AND last_altered < CURRENT_DATE - INTERVAL '7 days'
ORDER BY last_altered ASC;

-- Drop orphaned tables and reclaim storage
DROP TABLE IF EXISTS raw.job_postings_staging_20240101;
DROP TABLE IF EXISTS raw.job_postings_staging_20240102;
-- ... or batch delete:
BEGIN TRANSACTION;
  FOR table_obj IN (
    SELECT table_name FROM information_schema.tables
    WHERE table_schema = 'raw' 
      AND table_name LIKE 'job_postings_staging_%'
      AND last_altered < CURRENT_DATE - INTERVAL '7 days'
  )
  LOOP
    EXECUTE 'DROP TABLE IF EXISTS raw.' || table_obj.table_name;
  END LOOP;
COMMIT;

-- Verify reclaimed storage
SELECT SUM(bytes) / 1024 / 1024 / 1024 AS total_gb_freed
FROM snowflake.account_usage.table_storage
WHERE table_name LIKE 'job_postings_staging_%'
  AND DELETED_ON IS NOT NULL
  AND DELETED_ON >= CURRENT_DATE - INTERVAL '1 day';
```

## Notes

- **Automation over manual sweeps:** Schedule weekly or monthly `DROP TABLE IF EXISTS` jobs with strict naming conventions (`tmp_`, `_staging_`, `_debug_`) and TTL metadata columns rather than relying on ad-hoc cleanup.
- **Monitor with usage views:** Most cloud platforms expose `information_schema.tables`, `account_usage.table_storage`, or `INFORMATION_SCHEMA.SHARD_RANGE` to surface candidate orphans; query these regularly.
- **Connected to data cataloging:** Orphaned objects are easier to prevent when you maintain a live registry of which tables serve which pipelines and their expected lifespan.
- **Distinguish intentional snapshots:** Not every old table is garbage; some are historical snapshots or audit logs. Use naming, tagging, or metadata columns to signal intent and TTL.
- **Cloud-specific cost implications:** Snowflake's fail-safe and time-travel retention add 7–90 days of hidden storage cost even after `DROP`; understand your platform's retention policies and purge aggressively if budget-sensitive.
