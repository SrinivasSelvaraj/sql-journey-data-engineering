---
date: 2026-12-09
phase: pipelines
topic: Priority queues: urgent vs batch job scheduling
---

# Priority queues: urgent vs batch job scheduling

*Pipelines and orchestration*

## Concept

Priority queues separate **urgent jobs** (alerts, SLAs, real-time corrections) from **batch jobs** (nightly loads, weekly aggregations) so neither starves the other. Without explicit priority logic, a heavy batch job can lock resources and delay critical fixes; without batching discipline, urgent jobs create operational noise and prevent economies of scale.

In data pipelines, this manifests as competing DAG runs: a backfill task consuming all worker slots while a production metric fails to refresh, or a schema-correction job queued behind 50 routine ingests. Priority queues force you to declare intent—*this matters now*—and let your orchestrator (Airflow, Dagster, dbt Cloud) or queue system (Celery, Kafka) respect it.

The cost of ignoring priority: SLA breaches on dashboards users depend on, alert fatigue because corrections can't run, and false impressions that your infrastructure is underpowered when it's really just mis-ordered.

## Practice

**Problem:** Job postings fact table loads daily at 02:00 UTC, but a data quality issue was discovered at 09:00 UTC requiring an immediate correction run. The nightly batch is still running. How do you ensure the correction completes before the morning analyst check-in without cancelling the batch?

```sql
-- Schema: add priority and execution tier columns to your job/task metadata
CREATE TABLE pipeline_job_queue (
  job_id STRING,
  job_name STRING,
  priority INT,  -- 1 (critical) to 10 (batch)
  execution_tier STRING,  -- 'urgent' or 'batch'
  scheduled_time TIMESTAMP,
  created_at TIMESTAMP
);

-- Urgent correction: target specific job_id subset
INSERT INTO pipeline_job_queue VALUES
  ('correction_job_20250115', 'Fix job_postings salary nulls', 1, 'urgent', CURRENT_TIMESTAMP(), CURRENT_TIMESTAMP());

-- Batch job: lower priority, can be paused/resumed
INSERT INTO pipeline_job_queue VALUES
  ('daily_ingest_20250115', 'Load job_postings_fact from raw', 8, 'batch', CURRENT_TIMESTAMP(), CURRENT_TIMESTAMP());

-- Query to enforce priority: urgent jobs run first, batch fills remaining slots
SELECT job_name, job_id
FROM pipeline_job_queue
WHERE execution_tier = 'urgent'
ORDER BY priority ASC, created_at ASC
UNION ALL
SELECT job_name, job_id
FROM pipeline_job_queue
WHERE execution_tier = 'batch'
ORDER BY priority ASC, scheduled_time ASC
LIMIT (SELECT max_worker_slots FROM orchestration_config);
```

## Notes

- **Mistake:** Hardcoding priority in task code rather than storing it in metadata—makes it invisible to your orchestrator and impossible to override without code changes.
- **Mistake:** No backpressure logic—urgent jobs should *fail loudly* if the queue is full, not silently queue behind 100 batch jobs.
- **Adjacent topic:** SLA tagging and alerting; tie priority queues to your SLA definitions so urgent = "must finish within 2 hours."
- **Adjacent topic:** Queue starvation and worker pool isolation; consider separate worker pools for urgent vs. batch, or dynamic slot allocation.
- **Revisit:** How your orchestrator (Airflow pools, Dagster concurrency, dbt Cloud slots) maps to this model—the queue structure must be enforceable by your infrastructure.
