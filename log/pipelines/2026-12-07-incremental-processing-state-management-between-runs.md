---
date: 2026-12-07
phase: pipelines
topic: Incremental processing: state management between runs
---

# Incremental processing: state management between runs

*Pipelines and orchestration*

## Concept

Incremental processing requires maintaining state between pipeline runs—tracking which records have already been processed so you only compute deltas on new or changed data. Without state, each run either reprocesses everything (wasteful) or misses updates (incomplete). State typically lives in a checkpoint table, watermark, or external store that records the high-water mark of your last successful run.

This matters most when your source data grows continuously (append-only logs, daily feeds) or when transformation logic is expensive. A job posting pipeline ingesting millions of records daily can't recompute embeddings for every posting every time it runs. State lets you process only today's new postings and updates, then merge results incrementally into your fact table.

Without explicit state management, pipelines become brittle: they either duplicate work and produce incorrect aggregations, or they silently miss data when schedules slip. Recovery also fails—if your pipeline crashes mid-run, you have no record of what succeeded, so reruns either lose data or corrupt it with partial duplicates.

## Practice

**Problem:** You're loading job postings daily into `job_postings_fact`. New postings arrive constantly, and existing ones update (salary corrections, location changes). Your pipeline runs once daily at 2 AM. How do you ensure you process only new and changed records, avoid duplicates, and recover safely if the pipeline fails?

```sql
-- 1. Create state checkpoint table
CREATE TABLE pipeline_checkpoint (
  pipeline_name STRING,
  checkpoint_key STRING,
  last_processed_date DATE,
  last_processed_max_id BIGINT,
  run_timestamp TIMESTAMP,
  status STRING
);

-- 2. On each run, read state
WITH current_state AS (
  SELECT last_processed_date, last_processed_max_id
  FROM pipeline_checkpoint
  WHERE pipeline_name = 'job_postings_daily'
  ORDER BY run_timestamp DESC
  LIMIT 1
),

-- 3. Fetch only new/changed records
new_postings AS (
  SELECT 
    job_id, job_title_short, salary_year_avg, 
    job_work_from_home, job_posted_date, job_location,
    ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY _extracted_at DESC) as rn
  FROM raw.job_postings_source
  WHERE job_posted_date > COALESCE((SELECT last_processed_date FROM current_state), '1900-01-01')
),

filtered AS (
  SELECT * FROM new_postings WHERE rn = 1
)

-- 4. Merge into fact table (handle updates + inserts)
MERGE INTO job_postings_fact t
USING filtered s
ON t.job_id = s.job_id
WHEN MATCHED THEN UPDATE SET
  job_title_short = s.job_title_short,
  salary_year_avg = s.salary_year_avg,
  job_work_from_home = s.job_work_from_home,
  job_location = s.job_location
WHEN NOT MATCHED THEN INSERT *;

-- 5. Update checkpoint only after successful merge
INSERT INTO pipeline_checkpoint VALUES (
  'job_postings_daily',
  'max_date',
  (SELECT MAX(job_posted_date) FROM filtered),
  (SELECT MAX(job_id) FROM filtered),
  CURRENT_TIMESTAMP(),
  'SUCCESS'
);
```

## Notes

- **Checkpoint placement matters**: store state in the same database as your fact table if possible (atomic writes), or use a versioned external store (S3 + DynamoDB) if running distributed jobs.
- **Idempotency is non-negotiable**: if a job reruns with the same checkpoint, it should produce identical results; use surrogate keys and MERGE (or upsert) instead of INSERT-only logic.
- **State recovery patterns connect to fault tolerance**: pair checkpointing with dead-letter queues and replay strategies; if a run fails mid-merge, the checkpoint doesn't advance, so the next run reprocesses the same window.
- **Watch for clock skew**: if source timestamps drift or batch arrival order is non-monotonic, switch from date-based to sequence-based watermarks (max event ID, offset, or change data capture log position).
- **Revisit when scaling**: single checkpoints per pipeline work for serial runs; for parallel or streaming jobs, partition state by job_id or shard and coordinate with a state backend (Flink, Spark Structured Streaming).
