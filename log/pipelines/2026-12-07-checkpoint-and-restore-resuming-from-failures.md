---
date: 2026-12-07
phase: pipelines
topic: Checkpoint and restore: resuming from failures
---

# Checkpoint and restore: resuming from failures

*Pipelines and orchestration*

## Concept

Checkpoint and restore is the practice of persisting pipeline state at known good points so that failures downstream do not force full re-execution from the beginning. Without it, a 10-hour extract–transform–load job that fails in hour 9 must restart from hour 0, wasting compute and time. With checkpoints, the failed step reruns against persisted intermediate data.

Checkpoints matter most when pipelines are long, expensive, or pull from rate-limited sources. A data lake ingest that extracts 500GB from an external API, transforms it over 6 hours, and loads it into a warehouse is a poor candidate for restart-from-scratch. If validation fails during load, you should checkpoint the transformed dataset so the next run skips extraction and transformation.

Without checkpoints, teams either accept long retry windows (bad for SLAs), write brittle manual recovery logic (bad for maintenance), or use full-table reloads with upserts (wasteful and prone to duplicate-key errors). Checkpoints make pipelines both fast and auditable—you know exactly which dataset a job consumed and which it produced.

## Practice

**Problem:** A daily job loads job postings into `job_postings_fact`. It extracts from an API (slow, rate-limited), deduplicates by `job_id`, enriches location data, and inserts. If enrichment fails on day 5, the job reruns the API call for all 5 days' data, hitting rate limits and duplicating records already in the table.

**Solution:** Checkpoint the raw extraction and deduplicated layers as tables; restore by reading from them on retry.

```sql
-- Day 1: extract raw, checkpoint it
CREATE TABLE job_postings_raw_checkpoint AS
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location, CURRENT_TIMESTAMP AS checkpoint_ts
FROM external_api_extract();

-- Day 1: deduplicate, checkpoint it
CREATE TABLE job_postings_dedup_checkpoint AS
SELECT DISTINCT ON (job_id) * 
FROM job_postings_raw_checkpoint
ORDER BY job_id, checkpoint_ts DESC;

-- Day 1: enrich and load (may fail here)
INSERT INTO job_postings_fact
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
       job_posted_date, enrich_location(job_location) AS job_location
FROM job_postings_dedup_checkpoint
ON CONFLICT (job_id) DO UPDATE SET 
  job_title_short = EXCLUDED.job_title_short,
  job_location = EXCLUDED.job_location;

-- Day 2: on retry, skip extraction; read checkpoint
-- (Conditional logic: if job_postings_dedup_checkpoint exists and is fresh, use it)
INSERT INTO job_postings_fact
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
       job_posted_date, enrich_location(job_location) AS job_location
FROM job_postings_dedup_checkpoint
WHERE checkpoint_ts > CURRENT_DATE - INTERVAL '1 day'
ON CONFLICT (job_id) DO UPDATE SET job_location = EXCLUDED.job_location;
```

## Notes

- **Checkpoint storage is not free.** Keeping intermediate tables costs disk and complicates cleanup. Version checkpoints by run_id or date; drop old ones after 7 days.
- **Idempotence and checkpoints are complementary.** A checkpoint alone doesn't prevent duplicate inserts; use `ON CONFLICT` or upserts to make the final load idempotent.
- **Orchestrators (Airflow, dbt, Dagster) automate checkpoint logic.** dbt's `state:modified` checks file changes; Airflow's `XCom` passes data between tasks; Dagster's I/O managers persist and restore automatically.
- **Distinguish between checkpoints and backups.** A checkpoint is a known-good intermediate state for rerun; a backup is a copy for disaster recovery. Both matter, but serve different purposes.
- **Monitor checkpoint staleness.** If a checkpoint is older than the data it represents, a retry will load stale data. Tag checkpoints with extraction time and validate freshness before reading.
