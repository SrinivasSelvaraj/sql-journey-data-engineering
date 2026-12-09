---
date: 2026-12-09
phase: pipelines
topic: Resource constraints: memory limits and CPU allocation
---

# Resource constraints: memory limits and CPU allocation

*Pipelines and orchestration*

## Concept

Resource constraints—memory limits and CPU allocation—define the execution boundaries of your pipeline jobs. Without explicit constraints, a single runaway query can consume all available resources, starving other jobs and crashing the entire orchestration system. Memory pressure causes spills to disk (slow), OOM kills (failure), or uneven task distribution across workers. CPU allocation determines job priority and concurrency; underprovisioning causes timeouts, overprovisioning wastes infrastructure spend.

In orchestration tools like Airflow, dbt, or Kubernetes, you declare these limits upfront: memory per task, CPU shares, max parallelism, and timeout thresholds. This forces you to understand your data volumes and query complexity *before* production runs wild. Pipelines that respect constraints fail loudly (timeout or memory error) rather than hanging indefinitely or corrupting state.

Without resource contracts, debugging becomes impossible—you won't know if a job failed because of logic errors, data quality issues, or infrastructure starvation. Proper constraints also enable auto-scaling decisions and cost governance, especially in cloud environments where you pay per compute unit.

## Practice

**Problem:** A fact table load aggregates 2M job postings by location and job title, but the grouping is too broad, causing excessive memory use. The job times out inconsistently and sometimes crashes worker nodes. You need to prove the job respects memory limits and completes predictably.

```sql
-- BAD: unbounded aggregation, no intermediate filtering
SELECT 
  job_location,
  job_title_short,
  COUNT(*) as posting_count,
  AVG(salary_year_avg) as avg_salary
FROM job_postings_fact
GROUP BY job_location, job_title_short;

-- GOOD: add memory-aware constraints
-- 1. Pre-filter to recent data (reduce cardinality early)
-- 2. Materialize intermediate step to avoid re-scanning
-- 3. Use approximate aggregation if needed for preview
WITH filtered_postings AS (
  SELECT 
    job_location,
    job_title_short,
    salary_year_avg
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
    AND salary_year_avg IS NOT NULL
),
aggregated AS (
  SELECT 
    job_location,
    job_title_short,
    COUNT(*) as posting_count,
    AVG(salary_year_avg) as avg_salary,
    STDDEV(salary_year_avg) as salary_stddev
  FROM filtered_postings
  GROUP BY job_location, job_title_short
  HAVING COUNT(*) > 10  -- filter low-volume groups after aggregation
)
SELECT * FROM aggregated
ORDER BY posting_count DESC;

-- In Airflow/orchestration layer:
-- task = PythonOperator(
--   task_id='load_job_postings_fact',
--   resources={'memory_limit': '2Gi', 'cpu_limit': '1'},
--   execution_timeout=timedelta(minutes=30),
--   ...
-- )
```

## Notes

- **Cardinality explosion:** GROUP BY across high-cardinality columns (job_title_short + job_location + date) multiplies memory use; profile first with EXPLAIN or ANALYZE.
- **Timeout vs. memory limit:** Timeouts catch hung queries; memory limits catch runaway scans. Set both: timeout slightly higher than expected runtime, memory limit 20–30% above observed peak.
- **Backpressure and batching:** Split large loads into smaller date ranges or partition-based chunks; orchestrate sequential or parallel sub-tasks with explicit slot management.
- **Adjacent topics:** spillover behavior (hash join vs. sort-merge), query cost estimation, monitoring CPU throttling and disk I/O, and cost allocation in multi-tenant clusters.
- **Testing discipline:** Always test pipelines with production-scale subsets and monitor actual resource usage (not just estimates); resource projections drift as data grows.
