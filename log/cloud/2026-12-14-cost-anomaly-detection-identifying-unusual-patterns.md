---
date: 2026-12-14
phase: cloud
topic: Cost anomaly detection: identifying unusual patterns
---

# Cost anomaly detection: identifying unusual patterns

*Cloud platforms and storage*

## Concept

Cost anomaly detection identifies sudden spikes or unusual patterns in cloud billing and query execution costs. It matters because a single inefficient query, unoptimized join, or runaway data scan can multiply costs by 10–100× without obvious warning. Without anomaly detection, you discover expensive problems only after they've drained budgets—a job that scans the entire table instead of using a partition, or a recursive CTE that explodes into millions of rows.

The core pattern is tracking metrics (query cost, data scanned, execution time) over time and flagging deviations beyond expected variance. Cloud platforms like BigQuery, Snowflake, and Redshift emit detailed logs: bytes billed, slot usage, compilation time. Anomalies often signal schema mismatches (scanning unpartitioned columns), missing indexes, or logic errors introduced in a recent pipeline change.

Practical detection requires baseline statistics (rolling averages, percentiles) and rules: if today's total spend is 3× the 7-day median, alert. If a query scans 100 GB but returns 1,000 rows, investigate. Without this discipline, debugging cost becomes forensic archaeology instead of proactive vigilance.

## Practice

**Problem:** A job posting analytics pipeline runs daily. Most days it costs $2–3. Today it cost $47. You suspect a query in the pipeline is scanning the entire `job_postings_fact` table instead of filtering by date. Write a query to detect this anomaly and identify the culprit.

```sql
WITH daily_costs AS (
  SELECT
    DATE(job_posted_date) AS cost_date,
    COUNT(*) AS rows_scanned,
    SUM(CASE WHEN job_work_from_home THEN 1 ELSE 0 END) AS remote_jobs,
    -- Approximate cost: 6.25 USD per TB scanned (BigQuery on-demand pricing)
    COUNT(*) * 8 / 1e9 * 6.25 AS estimated_cost_usd
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE() - 30
  GROUP BY cost_date
),
stats AS (
  SELECT
    cost_date,
    estimated_cost_usd,
    AVG(estimated_cost_usd) OVER (ORDER BY cost_date ROWS BETWEEN 6 PRECEDING AND 1 PRECEDING) AS avg_cost_7d_prior,
    STDDEV(estimated_cost_usd) OVER (ORDER BY cost_date ROWS BETWEEN 6 PRECEDING AND 1 PRECEDING) AS stddev_7d_prior
  FROM daily_costs
)
SELECT
  cost_date,
  estimated_cost_usd,
  avg_cost_7d_prior,
  ROUND((estimated_cost_usd - avg_cost_7d_prior) / NULLIF(avg_cost_7d_prior, 0), 2) AS pct_variance,
  CASE WHEN estimated_cost_usd > avg_cost_7d_prior + (3 * stddev_7d_prior) THEN 'ANOMALY' ELSE 'NORMAL' END AS status
FROM stats
WHERE cost_date = CURRENT_DATE()
ORDER BY cost_date DESC;
```

## Notes

- **Missing partition filters**: Most cost spikes come from queries that omit `WHERE job_posted_date = ...` and scan months of data. Always audit the WHERE clause first.
- **Bytes billed ≠ rows returned**: A query returning 100 rows but scanning 50 GB is expensive. Check the **data scanned** metric in cloud logs, not just output volume.
- **Baseline drift**: Anomaly thresholds set once become stale. Recompute 7- or 14-day rolling medians monthly; seasonal jobs (holiday hiring) need context-aware bounds.
- **Connects to**: query profiling (EXPLAIN plans), storage optimization (clustering, partitioning), and cost allocation (tagging pipelines by department).
- **Revisit**: set up alerts in your cloud console (BigQuery admin, Snowflake warehouse monitor) so you catch anomalies in hours, not days.
