---
date: 2026-12-09
phase: pipelines
topic: Spillover handling: when capacity is exceeded
---

# Spillover handling: when capacity is exceeded

*Pipelines and orchestration*

## Concept

Spillover handling manages what happens when a pipeline stage receives more data than its downstream capacity can process—whether that's memory limits, API rate limits, database connection pools, or queue depths. Without explicit spillover logic, pipelines either crash silently (losing data), hang indefinitely, or degrade unpredictably across the system.

This matters most in production when data volume is bursty or unpredictable. A job posting ingestion pipeline might receive 100K postings in 5 minutes, then nothing for an hour. If your enrichment stage can only handle 1K/min but has no backpressure mechanism, you'll either drop records or consume unbounded memory. The pipeline must either reject overflow clearly (fail loud), queue it durably, or throttle the source.

Without spillover handling, you lose observability: you don't know if 500 records were silently dropped, if your database connection pool exhausted, or if a downstream service stopped responding. Fail-loudly means the pipeline surfaces the constraint immediately so it can be rerun or scaled.

## Practice

**Problem:** Your job_postings_fact table has a nightly load that inserts into a star schema. During peak hiring seasons, your ETL receives 500K postings but your enrichment service (which adds salary normalization and location validation) can only process 50K/hour without hitting memory limits. Records queue up unbounded in memory, causing OOM failures and lost data.

```sql
-- Spillover handling: batch + checkpoint pattern
WITH posting_batch AS (
  SELECT job_id, job_title_short, salary_year_avg, 
         job_work_from_home, job_posted_date, job_location,
         ROW_NUMBER() OVER (ORDER BY job_posted_date) AS rn
  FROM staging_job_postings
  WHERE processed_flag = FALSE
),
throttled_batch AS (
  SELECT * FROM posting_batch
  WHERE rn <= 50000  -- Process only 50K per run
),
enriched AS (
  SELECT job_id, job_title_short, salary_year_avg,
         job_work_from_home, job_posted_date, job_location,
         CASE WHEN salary_year_avg > 0 THEN TRUE ELSE FALSE END AS salary_valid,
         TRUE AS processed_flag,
         CURRENT_TIMESTAMP AS load_ts
  FROM throttled_batch
)
INSERT INTO job_postings_fact
SELECT * FROM enriched;

-- Log spillover for monitoring
INSERT INTO pipeline_spillover_log (table_name, spillover_count, check_time)
SELECT 'job_postings_fact', COUNT(*), CURRENT_TIMESTAMP
FROM posting_batch
WHERE rn > 50000;
```

This batches to 50K, logs overflow, and reruns safely—next execution picks up where it left off via `processed_flag`.

## Notes

- **Backpressure vs. queuing:** Backpressure (reject upstream) is simpler but hurts users; buffering (durable queue) delays the problem but requires replay logic and idempotency guarantees.
- **Idempotency is prerequisite:** Spillover handling only works safely if your load is idempotent—rerunning the same batch twice produces one valid result, not duplicates or corrupted state.
- **Monitor the spillover log:** A slowly growing spillover log signals you need to scale horizontally (more workers) or optimize the enrichment step. Sudden spikes warrant investigation—not just re-tuning batch sizes.
- **Connects to:** retry strategies (how do you rerun safely?), circuit breakers (when to stop trying), and schema design (is your checkpoint column indexed?).
- **Revisit:** Test spillover scenarios in pre-prod—run a 10x volume test to confirm your batch size and queue behavior hold. Document your steady-state throughput and spillover threshold per environment.
