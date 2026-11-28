---
date: 2026-11-28
phase: sql
topic: Approximate aggregates: HyperLogLog, T-Digest, sketching algorithms
---

# Approximate aggregates: HyperLogLog, T-Digest, sketching algorithms

*SQL for analytics and engineering*

## Concept

Approximate aggregates are probabilistic data structures that trade perfect accuracy for dramatically faster computation and lower memory usage. **HyperLogLog** estimates cardinality (distinct count) using logarithmic space; **T-Digest** approximates quantiles and percentiles; **sketching algorithms** generalize this to handle frequency estimation, heavy hitters, and range queries. These matter at scale: computing exact `COUNT(DISTINCT job_id)` across a billion rows is expensive, but HyperLogLog answers "roughly how many?" in milliseconds. Without them, analytics queries on large datasets either time out, consume enormous memory, or require pre-aggregation pipelines that add latency. Modern OLAP databases (Redshift, BigQuery, DuckDB) ship these as built-in functions because the trade-off (error bounds typically <2%) is worth orders-of-magnitude speedup.

## Practice

**Problem:** You need a dashboard showing approximate distinct job counts by location, plus the median salary per location. Exact computation is too slow; you have 50M job postings. Write a query that uses approximate aggregates efficiently.

```sql
SELECT 
  job_location,
  APPROX_COUNT_DISTINCT(job_id) AS approx_distinct_jobs,
  APPROX_PERCENTILE_CONT(salary_year_avg, 0.5) AS median_salary,
  COUNT(*) AS total_postings
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY job_location
ORDER BY approx_distinct_jobs DESC
LIMIT 20;
```

This runs in seconds instead of minutes. `APPROX_COUNT_DISTINCT` uses HyperLogLog internally; `APPROX_PERCENTILE_CONT` uses T-Digest or similar. For exact results when speed isn't critical, swap to `COUNT(DISTINCT job_id)` and `PERCENTILE_CONT(salary_year_avg, 0.5)`.

## Notes

- **Consistency trade-off:** Approximate aggregates are non-deterministic—running the same query twice may yield slightly different results (within error bounds). Never use them for billing, compliance, or financial reconciliation.
- **Sketch-friendly operations:** These work best on single-pass streaming and GROUP BY. Combining sketches (e.g., union of two HyperLogLog structures) is fast; re-sketching after joins often cancels the benefit.
- **Error bounds matter:** Most implementations guarantee relative error <1–2% at scale. Test on your data; outlier distributions (heavy-tailed) may need adjustment or exact computation on critical segments.
- **Materialization patterns:** Pre-compute sketches at ingest time (store HyperLogLog values in a summary table) so dashboards query materialized sketches, not raw facts—this is where real gains appear in production.
- **Adjacent topics:** Connects to cardinality estimation theory, probabilistic data structures (Bloom filters, Count-Min Sketch), columnar storage optimization, and materialized views for metric layers.
