---
date: 2026-12-10
phase: pipelines
topic: Metrics emission: reporting on pipeline performance
---

# Metrics emission: reporting on pipeline performance

*Pipelines and orchestration*

## Concept

Metrics emission is the systematic collection and export of observability data from your pipeline—latency, row counts, error rates, data quality scores—sent to monitoring systems where you can alert on anomalies. Without it, you're running blind; a pipeline can silently produce garbage, miss SLAs, or fail halfway through a 12-hour backfill before anyone notices. This matters most when pipelines are mission-critical (feeding dashboards, ML models, or SLs) or when they handle data volumes that make manual inspection impossible. The practice bridges the gap between "did the job finish?" and "did the job produce *correct* results *quickly*?"

Effective metrics emission requires three layers: *operational metrics* (job duration, success/failure, resource consumption), *data metrics* (row counts, null rates, freshness), and *business metrics* (derived KPIs or invariants). Each belongs in a different monitoring tool or schema, and each drives different response patterns—operational metrics trigger PagerDuty, data metrics trigger data quality alerts or replay jobs, and business metrics inform stakeholders.

Without metrics, debugging is expensive: you'll spend hours reconstructing what went wrong from logs. With metrics, you catch regressions within minutes and have the evidence to act confidently.

## Practice

**Problem:** Your `job_postings_fact` table is updated daily. You need to detect when the pipeline produces fewer rows than the previous day (suggesting a data loss bug), when salary data is missing at higher rates than normal, and when the job completes outside your 30-minute SLA.

```sql
-- Emit metrics at end of job load
WITH metrics AS (
  SELECT
    CURRENT_TIMESTAMP() as metric_timestamp,
    'job_postings_fact' as table_name,
    COUNT(*) as row_count,
    COUNT(DISTINCT job_id) as distinct_jobs,
    ROUND(100.0 * COUNTIF(salary_year_avg IS NULL) / COUNT(*), 2) as null_salary_pct,
    MIN(job_posted_date) as earliest_date,
    MAX(job_posted_date) as latest_date,
    CURRENT_TIMESTAMP() - CAST(CURRENT_TIMESTAMP() as TIMESTAMP) as load_duration_seconds
  FROM job_postings_fact
  WHERE job_posted_date = CURRENT_DATE() - 1
)
INSERT INTO monitoring.pipeline_metrics (metric_timestamp, table_name, row_count, distinct_count, null_pct, min_date, max_date, duration_sec)
SELECT * FROM metrics;

-- Query alerts on lag
SELECT
  table_name,
  row_count,
  LAG(row_count) OVER (ORDER BY metric_timestamp) as prior_day_count,
  ROUND(100.0 * (row_count - LAG(row_count) OVER (ORDER BY metric_timestamp)) / LAG(row_count) OVER (ORDER BY metric_timestamp), 2) as pct_change
FROM monitoring.pipeline_metrics
WHERE table_name = 'job_postings_fact'
ORDER BY metric_timestamp DESC
LIMIT 2;
```

## Notes

- **Cardinality trap:** emitting too many dimension combinations (e.g., metrics per job_location per day) explodes your monitoring storage; aggregate or sample first.
- **Timing matters:** emit metrics *after* the full load completes and passes basic quality checks, not mid-pipeline, so your numbers are authoritative.
- **Thresholds must adapt:** hard-coded alert thresholds (e.g., "fail if row_count < 1M") rot fast; use statistical baselines (rolling median ± 2σ) or domain knowledge instead.
- **Connects to:** data quality frameworks (Great Expectations, dbt tests), observability platforms (Datadog, NewRelic, Prometheus), and incident response playbooks—metrics are only useful if someone responds to them.
- **Revisit:** ensure your metrics schema evolves with your pipeline; a column rename or new transformation upstream should update what you're measuring.
