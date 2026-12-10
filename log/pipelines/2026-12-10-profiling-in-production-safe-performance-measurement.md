---
date: 2026-12-10
phase: pipelines
topic: Profiling in production: safe performance measurement
---

# Profiling in production: safe performance measurement

*Pipelines and orchestration*

## Concept

Production profiling measures pipeline performance without degrading user experience or consuming excessive resources. Unlike development profiling (which can be aggressive), production profiling must be *continuous, low-overhead, and actionable*—capturing bottlenecks while staying invisible to end users. This matters because pipelines often behave differently at scale: data skew that doesn't appear in dev, CPU contention during peak hours, or memory pressure from unexpected cardinality spikes will only surface under real load.

Without safe profiling, you lose visibility into why pipelines slow down or fail. A transformation that runs in 2 minutes during testing might take 20 minutes in production, but without instrumentation you're left guessing whether it's data volume, join inefficiency, or resource contention. Worse, adding ad-hoc profiling directly to production code risks cascading slowdowns—sampling 100% of rows or logging every intermediate result can itself become the bottleneck.

The safe approach uses *low-cardinality sampling, time-windowed metrics, and async logging*: profile a fixed percentage of rows, aggregate metrics in rolling windows, and ship them to observability systems without blocking the pipeline.

## Practice

**Problem:** The `job_postings_fact` table is loading slowly on Mondays, and you need to identify whether it's a data volume issue, a join bottleneck, or uneven distribution by location. You cannot afford to add heavy logging that blocks the pipeline.

```sql
-- Safe production profiling with async metrics
WITH profiled_rows AS (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_location,
    job_posted_date,
    CURRENT_TIMESTAMP() AS profile_ts,
    RAND() AS _rand_key  -- Deterministic sampling seed per row
  FROM job_postings_fact
  WHERE DATE(job_posted_date) = CURRENT_DATE()
    AND RAND() < 0.01  -- Sample 1% of rows only
),
metrics AS (
  SELECT
    DATE_TRUNC('hour', profile_ts) AS metric_hour,
    job_location,
    COUNT(*) AS row_count,
    COUNT(DISTINCT job_title_short) AS cardinality_titles,
    APPROX_PERCENTILE(salary_year_avg, 0.5) AS median_salary,
    COUNT(CASE WHEN salary_year_avg IS NULL THEN 1 END) AS null_salary_count,
    CURRENT_TIMESTAMP() AS recorded_at
  FROM profiled_rows
  GROUP BY 1, 2
)
INSERT INTO monitoring.pipeline_metrics (metric_hour, dimension, row_count, cardinality, median_value, null_count, recorded_at)
SELECT metric_hour, job_location, row_count, cardinality_titles, median_salary, null_salary_count, recorded_at
FROM metrics;
```

This approach: (1) samples only 1% of rows, (2) aggregates before logging, (3) writes asynchronously to a separate monitoring table, and (4) lets you spot skewed locations or null-heavy days without blocking the main load.

## Notes

- **Sampling bias trap:** 1% uniform random sampling works for uniform distributions but misses rare high-value events (e.g., remote jobs in underrepresented regions). Use stratified sampling or separate high-cardinality buckets for critical dimensions.
- **Metric lag vs. recall:** Async logging reduces blocking but introduces 5–60 second lag. Set up alerts on the monitoring table, not the pipeline itself, to avoid false positives from stale data.
- **Cardinality explosion:** Profiling by too many dimensions (e.g., every job_id + location pair) creates unbounded monitoring tables. Stick to 2–3 key dimensions; use `APPROX_PERCENTILE` and `HyperLogLog` for cardinality rather than exact counts.
- **Adjacent topics:** Ties directly to observability (Datadog, Prometheus), cost governance (over-sampling costs money), and schema design (whether to store raw metrics or only aggregates).
- **Revisit:** After 2–3 weeks of profiling data, audit which metrics actually moved your decisions; drop noisy ones and double down on signal.
