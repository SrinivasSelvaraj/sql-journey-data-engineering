---
date: 2026-12-11
phase: pipelines
topic: Disaster recovery: backup and restore procedures
---

# Disaster recovery: backup and restore procedures

*Pipelines and orchestration*

## Concept

Disaster recovery in data pipelines means designing backup and restore procedures so that failed jobs can replay without data loss or duplication. When a pipeline stage fails—whether due to network timeout, bad data, or infrastructure issues—you need both a recoverable state (checkpoints, intermediate tables) and idempotent operations (jobs that produce identical results on rerun). Without this, you either lose data partway through, process the same records twice, or spend hours manually reconstructing state.

The critical distinction is *when* to checkpoint: too often and you bloat storage and slow pipelines; too seldom and recovery becomes manual and error-prone. Most failures happen at the transform or load stage, not ingestion, so your backup strategy should focus on preserving raw input and marking processing progress.

Rerun safety requires that operations are either naturally idempotent (INSERT INTO a table with unique constraints will fail safely) or use upsert patterns (merge/delete-then-insert). Without this, retrying a job that succeeded partway through will duplicate rows or leave inconsistent state.

## Practice

**Problem:** Your `job_postings_fact` table is loaded daily from a source API. The pipeline crashed after inserting 50,000 of 120,000 records. You need to restart without duplicating those 50,000 rows or losing the 70,000 that never arrived.

```sql
-- 1. Create immutable staging table with load timestamp
CREATE TABLE job_postings_staging AS
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location,
  CURRENT_TIMESTAMP AS load_timestamp,
  ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY job_posted_date DESC) AS dedup_rank
FROM source_api_extract
WHERE load_date = CURRENT_DATE;

-- 2. Identify what's already in the target
CREATE TABLE job_postings_checkpoint AS
SELECT job_id, MAX(load_timestamp) AS last_successful_load
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
GROUP BY job_id;

-- 3. Upsert only new or changed records
MERGE INTO job_postings_fact f
USING (
  SELECT s.* FROM job_postings_staging s
  LEFT JOIN job_postings_checkpoint c ON s.job_id = c.job_id
  WHERE c.job_id IS NULL  -- New record
     OR s.load_timestamp > c.last_successful_load  -- Updated record
) staged
ON f.job_id = staged.job_id
WHEN MATCHED THEN UPDATE SET 
  job_title_short = staged.job_title_short,
  salary_year_avg = staged.salary_year_avg,
  job_work_from_home = staged.job_work_from_home,
  job_location = staged.job_location
WHEN NOT MATCHED THEN INSERT *;

-- 4. Mark load complete only after success
UPDATE job_postings_load_log 
SET status = 'SUCCESS', completed_at = CURRENT_TIMESTAMP
WHERE load_date = CURRENT_DATE;
```

## Notes

- **Checkpoint too early:** many pipelines track "job started" but not "job reached stage X." Track granular checkpoints (rows ingested, rows transformed) so reruns skip completed work.
- **Confuse idempotence with deduplication:** a query that returns the same result on rerun (idempotent) is not the same as preventing duplicates; use unique constraints or merge logic for the latter.
- **Disaster recovery connects to:** data lineage (knowing what depended on the failed stage), dead-letter queues (capturing bad records for replay), and partition pruning (limiting rerun scope to affected dates).
- **Common mistake:** backing up to the same storage system; if your warehouse fails, your backup fails too. Separate backup storage (S3, cold tier, different region).
- **Revisit:** test your restore procedure monthly; undocumented or untested recovery steps fail under pressure. Automate recovery as a scheduled dark launch.
