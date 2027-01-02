---
date: 2027-01-02
phase: pipelines
topic: Airflow backfill: historical data catchup patterns
---

# Airflow backfill: historical data catchup patterns

*Pipelines and orchestration*

## Concept

Backfill is the process of running a DAG retroactively over a historical date range to populate data warehouse tables that were either missing, incomplete, or newly created. Without backfill logic, your pipelines only move forward from "today"—but data analysts need complete historical context. The challenge is that backfill must be *idempotent* (safe to rerun) and *fast* (parallelizable across date partitions), while production runs continue uninterrupted.

Backfill matters most when: (1) you add a new data source and need to fill the past 2 years, (2) a pipeline failed silently for weeks and corrupted historical records, or (3) you refactor a transformation and need to recalculate old snapshots. Without deliberate backfill patterns, engineers resort to manual SQL patches, partial data refreshes miss edge cases, or worse—the warehouse shows conflicting numbers for the same historical period depending on which run touched it last.

The core pattern: partition your fact tables by `job_posted_date` (or similar), make your DAG accept a `start_date` and `end_date` parameter, and use Airflow's `backfill` command to replay tasks over that range. Each daily task must be independent—idempotent inserts or upserts, never append-only without deduplication.

## Practice

**Problem:** You created `job_postings_fact` three months ago, but your data source (an API) has postings back two years. Your transformation logic is stable. You need to backfill Jan 2023–Aug 2024 without duplicating records or blocking current daily runs.

```sql
-- Idempotent backfill: merge pattern (deduplicate by job_id + posted_date)
MERGE INTO job_postings_fact AS target
USING (
  SELECT 
    job_id,
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location,
    ROW_NUMBER() OVER (PARTITION BY job_id, job_posted_date ORDER BY ingestion_timestamp DESC) AS rn
  FROM staging.job_postings_raw
  WHERE job_posted_date = '{{ ds }}'  -- Airflow templated execution_date
) AS source
ON target.job_id = source.job_id AND target.job_posted_date = source.job_posted_date
WHEN MATCHED THEN
  UPDATE SET 
    job_title_short = source.job_title_short,
    salary_year_avg = source.salary_year_avg,
    job_work_from_home = source.job_work_from_home,
    job_location = source.job_location
WHEN NOT MATCHED THEN
  INSERT (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
  VALUES (source.job_id, source.job_title_short, source.salary_year_avg, source.job_work_from_home, source.job_posted_date, source.job_location)
WHERE source.rn = 1;  -- Take most recent record only
```

Then run: `airflow backfill -d my_dag -s 2023-01-01 -e 2024-08-31`

## Notes

- **Idempotency is non-negotiable:** Use MERGE/upsert patterns, never INSERT-only backfills. A rerun of 2023-06-15 must produce identical results, not duplicates.
- **Partition pruning saves money:** Always filter on your partition column (`job_posted_date`) in backfill queries. Scanning two years of unfiltered data is slow and expensive.
- **Backfill ≠ full refresh:** Backfill replays logic on old dates; full refresh rebuilds the entire table. Know which you need—backfill is surgical, refresh is scorched-earth.
- **Connect to data quality:** Backfill exposes logic bugs. If your transformation assumes "all upstream data arrived by midnight" but backfilled data was delayed, your backfill results will differ from prod runs. Add assertions to catch this.
- **Revisit: incremental loading, slowly-changing dimensions (SCD), and idempotency guarantees** in your storage layer (e.g., Snowflake's MERGE vs. Delta Lake's conflict resolution).
