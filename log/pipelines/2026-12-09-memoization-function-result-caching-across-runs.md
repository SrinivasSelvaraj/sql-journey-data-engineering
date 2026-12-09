---
date: 2026-12-09
phase: pipelines
topic: Memoization: function result caching across runs
---

# Memoization: function result caching across runs

*Pipelines and orchestration*

## Concept

Memoization in data pipelines means caching function results (or query outputs) so expensive computations aren't repeated across pipeline runs. In orchestration frameworks like Airflow or dbt, this takes the form of task-level caching, intermediate result storage, or materialized views—allowing downstream tasks to skip recomputation when upstream logic hasn't changed.

This matters most when pipelines are rerun for recovery, backfills, or incremental refreshes. Without memoization, every job re-executes transformations on the same input data, wasting compute and time. It's especially critical for expensive operations: ML feature engineering, complex aggregations, external API calls, or large-scale joins that haven't logically changed between runs.

The tradeoff is cache invalidation—you must track *why* a result is valid. If upstream data changes, your cache is now stale. Effective memoization requires clear dependency tracking and explicit cache-busting rules, otherwise you silently serve wrong answers.

## Practice

**Problem:** You're building a nightly job that enriches job postings with salary statistics by title and location. The salary aggregation step (GROUP BY, percentiles, counts) runs on 2M rows and takes 8 minutes. When the job reruns for any reason, that aggregation reruns even though the source data hasn't changed. You need to cache the aggregation result safely.

```sql
-- Without memoization: aggregation reruns every time
WITH salary_stats AS (
  SELECT
    job_title_short,
    job_location,
    COUNT(*) as posting_count,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) as median_salary,
    PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY salary_year_avg) as p90_salary
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
  GROUP BY job_title_short, job_location
)
SELECT * FROM salary_stats;

-- With memoization: materialize once, reuse with freshness check
CREATE TABLE salary_stats_cache AS
SELECT
  job_title_short,
  job_location,
  COUNT(*) as posting_count,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) as median_salary,
  PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY salary_year_avg) as p90_salary,
  CURRENT_TIMESTAMP as cache_computed_at,
  MAX(job_posted_date) as max_source_date
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
GROUP BY job_title_short, job_location;

-- Downstream uses cache only if source hasn't changed since cache time
SELECT
  jpf.job_id,
  jpf.job_title_short,
  jpf.salary_year_avg,
  ssc.median_salary,
  ssc.p90_salary
FROM job_postings_fact jpf
LEFT JOIN salary_stats_cache ssc
  ON jpf.job_title_short = ssc.job_title_short
  AND jpf.job_location = ssc.job_location
WHERE jpf.job_posted_date >= (SELECT cache_computed_at FROM salary_stats_cache LIMIT 1)
  OR (SELECT MAX(job_posted_date) FROM job_postings_fact) <= (SELECT max_source_date FROM salary_stats_cache);
```

## Notes

- **Cache invalidation is hard**: Store the input hash, source max timestamp, or row count alongside cached results so you can detect staleness automatically. Dbt's `config(meta={'cache_ttl': 3600})` and Airflow's `provide_context` decorators help codify this.
- **Incremental models as memoization**: dbt's incremental materialization is memoization—it caches old rows and only reprocesses new ones. Use `dbt run --models tag:incremental --full-refresh` to bust the cache when logic changes.
- **Idempotency enables safe reruns**: If a task can run 10 times with the same input and produce identical output, caching is safe. If not, your pipeline design is brittle; fix the idempotency issue first.
- **Distributed caching complexity**: In Spark or distributed engines, caching lives in memory (`cache()`, `persist()`) but is lost between driver restarts. For cross-run persistence, land to object storage (S3, GCS) or a cache table, then check freshness on read.
- **Monitor cache hit rates**: Log how often cached results are reused vs. recomputed. Low hit rates signal too-aggressive invalidation; high rates with wrong outputs signal forgotten invalidation logic.
