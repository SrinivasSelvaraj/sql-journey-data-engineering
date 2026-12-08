---
date: 2026-12-08
phase: pipelines
topic: SLA monitoring: alerting on task duration
---

# SLA monitoring: alerting on task duration

*Pipelines and orchestration*

## Concept

Task duration monitoring enforces explicit performance contracts between data producers and consumers. When a job is expected to complete in 15 minutes but regularly takes 45, downstream processes fail silently or produce stale data—neither failure mode is acceptable. SLA alerting on duration catches degradation *before* it cascades: a slow extraction might delay transformation, which delays reporting, which breaks business decisions hours later.

Without duration monitoring, you rely on binary pass/fail signals. A job can "succeed" while violating its performance promise. This creates a gap between technical success and business value. Duration alerts let you trigger investigation, trigger reruns on faster infrastructure, or escalate before SLAs breach. They're especially critical for jobs that feed real-time dashboards, ML feature pipelines, or time-sensitive reports.

## Practice

**Problem:** The `job_postings_fact` table is refreshed daily at 2 AM and must complete within 60 minutes to meet downstream reporting SLAs. Create a monitoring query that flags runs exceeding this threshold and captures the degree of violation.

```sql
WITH task_runs AS (
  SELECT
    dag_id,
    task_id,
    execution_date,
    start_date,
    end_date,
    EXTRACT(EPOCH FROM (end_date - start_date)) / 60 AS duration_minutes,
    state
  FROM airflow.task_instance
  WHERE dag_id = 'refresh_job_postings_fact'
    AND task_id = 'load_job_postings_fact'
    AND execution_date >= CURRENT_DATE - INTERVAL '7 days'
)
SELECT
  execution_date,
  duration_minutes,
  duration_minutes - 60 AS overage_minutes,
  ROUND(100.0 * (duration_minutes - 60) / 60, 1) AS overage_percent,
  CASE
    WHEN duration_minutes > 90 THEN 'CRITICAL'
    WHEN duration_minutes > 60 THEN 'WARNING'
    ELSE 'OK'
  END AS alert_level,
  state
FROM task_runs
ORDER BY execution_date DESC;
```

## Notes

- **Alert thresholds need bands, not cliffs**: use WARNING (yellow) at 80% of SLA and CRITICAL (red) at 100%+. Single-threshold alerting creates alert fatigue or misses early warning signs.
- **Distinguish between expected and unexpected slowness**: seasonal data volume spikes or infrastructure maintenance should not trigger the same alert as a query regression. Tag runs with context (data_volume_gb, worker_count).
- **Connect to root cause tools**: alerting on duration is useless without query profiling. Log execution plans, row counts, and resource utilization alongside duration so investigations are fast.
- **Watch for cascading delays**: if a job consistently runs at 95% of its SLA, one infrastructure hiccup pushes it over. Use trend detection (moving averages) to catch creeping degradation before it breaches.
- **Relate to retry and backoff logic**: if a task violates SLA, should it auto-retry on a different executor, or escalate immediately? This depends on whether the slowness is transient or structural.
