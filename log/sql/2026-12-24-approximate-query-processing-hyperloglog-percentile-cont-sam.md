---
date: 2026-12-24
phase: sql
topic: Approximate query processing: HyperLogLog, percentile_cont sampling
---

# Approximate query processing: HyperLogLog, percentile_cont sampling

*SQL for analytics and engineering*

## Concept

Approximate query processing trades exactness for speed when exact answers are computationally expensive or unnecessary. **HyperLogLog** estimates cardinality (distinct count) using a probabilistic sketch that uses O(log log N) memory instead of storing all N values; it's accurate to ~2% error with fixed memory overhead. **Percentile sampling** (via `percentile_cont`) computes quantiles; when you can't afford to sort millions of rows, sampling-based approximations let you get the 95th-percentile salary in milliseconds instead of seconds.

These matter most in real-time analytics dashboards, A/B test monitoring, and large-scale aggregations where latency matters more than perfection. Without them, you either wait 30 seconds for an exact count of unique users, or you materialize massive intermediate result sets. HyperLogLog shines when you need a rough distinct count across billions of rows; `percentile_cont` with sampling is essential when percentile queries dominate your query budget and exact ordering is impractical.

The risk: users believe results are exact when they're not—so approximate methods require clear documentation and guardrails (error bounds should be communicated, or use them only in non-critical paths).

## Practice

**Problem:** You're building a real-time dashboard for a recruiting analytics team. They want to know:
1. Approximate distinct count of job titles posted in the last 7 days (must be <100ms)
2. The median salary (50th percentile) across all jobs, computed efficiently without full sorting

Write a query that uses HyperLogLog-style cardinality and percentile estimation.

```sql
SELECT
  APPROX_COUNT_DISTINCT(job_title_short) AS approx_distinct_titles,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg)
    AS median_salary_approx
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
  AND salary_year_avg IS NOT NULL;
```

**Alternative (if `APPROX_COUNT_DISTINCT` unavailable):** Use HyperLogLog via native function (Postgres: `COUNT(DISTINCT …)` on sampled subset; Snowflake/BigQuery have native `APPROX_COUNT_DISTINCT`).

For true sampling-based percentile (when table is huge):
```sql
SELECT
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg)
    AS median_salary
FROM (
  SELECT salary_year_avg
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
    AND salary_year_avg IS NOT NULL
  ORDER BY RANDOM()
  LIMIT 100000  -- sample 100k rows instead of full scan
);
```

## Notes

- **HyperLogLog vs. `COUNT(DISTINCT …)`:** HyperLogLog gives ~2% error but O(1) memory; exact distinct requires storing hash set. Use APPROX_COUNT_DISTINCT for billions of rows, exact COUNT(DISTINCT …) only if cardinality is <10M or latency permits.

- **`PERCENTILE_CONT` vs. `PERCENTILE_DISC`:** `CONT` interpolates between values (returns a computed value); `DISC` returns actual row value. `CONT` is usually better for salary/distribution analysis.

- **Sampling pitfall:** Random sampling can miss rare values or skew distribution if data is clustered by time. If sampling, verify with stratified or time-window sampling.

- **Query plan awareness:** `PERCENTILE_CONT` with full table scan is O(N log N); sampling reduces to O(sample size). Check `EXPLAIN` to confirm it's not accidentally sorting 1B rows.

- **Adjacent topics:** Bloom filters (cardinality checking), T-Digest (approximate quantile sketches), materialized approximate tables (pre-compute HyperLogLog states incrementally).
