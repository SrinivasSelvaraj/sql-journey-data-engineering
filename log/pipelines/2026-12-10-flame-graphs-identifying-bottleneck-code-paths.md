---
date: 2026-12-10
phase: pipelines
topic: Flame graphs: identifying bottleneck code paths
---

# Flame graphs: identifying bottleneck code paths

*Pipelines and orchestration*

## Concept

Flame graphs visualize CPU time spent across the entire call stack, showing which functions consume the most resources and where time is actually being spent—not where you think it is. Each horizontal bar represents a function, with width proportional to CPU time; stacked bars show the call chain. In data pipelines, flame graphs reveal whether bottlenecks live in data scanning, transformation logic, I/O wait, or garbage collection—critical because gut instinct and logs often point to the wrong culprit.

They matter most when pipelines slow mysteriously despite "reasonable" logic. A job might spend 80% of time in a sorting operation you assumed was negligible, or 60% idle waiting for network I/O that monitoring tools don't surface. Without flame graphs, you optimize the wrong layer: adding parallelism to CPU-bound code that's actually I/O-bound, or caching data that's never the hot path.

Flame graphs break silently in pipelines lacking instrumentation. If your orchestrator (Airflow, dbt, Spark) doesn't emit detailed profiling data, you lose visibility into task-level bottlenecks. This matters for orchestration because a slow DAG often isn't one slow task—it's death by a thousand small delays across dependent stages that flame graphs expose instantly.

## Practice

**Problem:** A job posting analytics pipeline runs daily, loading 500K postings, filtering remote roles, and computing salary percentiles by location. The job takes 45 minutes; stakeholders expect 10 minutes. Where is time being spent?

```sql
-- Without flame graph visibility, you might add parallelism blindly.
-- WITH profiling, we find the real bottleneck:

-- Setup: add timing instrumentation
WITH load_timer AS (
  SELECT 
    job_id, 
    job_title_short, 
    salary_year_avg, 
    job_location,
    job_posted_date,
    CURRENT_TIMESTAMP() AS load_start
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
),
filter_timer AS (
  SELECT *,
    CURRENT_TIMESTAMP() AS filter_start
  FROM load_timer
  WHERE job_work_from_home = TRUE
    AND salary_year_avg IS NOT NULL
),
-- Flame graph reveals THIS step takes 35/45 minutes (expensive window function)
percentile_timer AS (
  SELECT 
    job_location,
    job_title_short,
    salary_year_avg,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) 
      OVER (PARTITION BY job_location) AS median_salary,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY salary_year_avg) 
      OVER (PARTITION BY job_location) AS p75_salary,
    CURRENT_TIMESTAMP() AS percentile_start
  FROM filter_timer
)
SELECT * FROM percentile_timer;

-- FIX: Pre-aggregate to smaller dataset BEFORE expensive window logic
WITH remote_filtered AS (
  SELECT job_location, salary_year_avg
  FROM job_postings_fact
  WHERE job_work_from_home = TRUE
    AND salary_year_avg IS NOT NULL
    AND job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
),
location_stats AS (
  SELECT 
    job_location,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) AS median_salary,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY salary_year_avg) AS p75_salary
  FROM remote_filtered
  GROUP BY job_location
)
SELECT * FROM location_stats;
-- Now runs in 8 minutes; flame graph shows CPU evenly distributed across scan and aggregation.
```

## Notes

- **Assumption trap:** Log timestamps (query start/end) hide internal delays; flame graphs show *where* time actually burned within the query engine or application code.
- **Profiling overhead:** Flame graphs add instrumentation cost (5–10% slowdown); worth it for recurring slow jobs, overkill for one-off fast jobs.
- **Orchestration layer:** Airflow task durations tell you a DAG stage is slow; flame graphs tell you *why*—use both. Add profiling decorators to task functions to generate flame graphs per stage.
- **Connects to:** Query plans (EXPLAIN output shows logic, flame graphs show runtime reality), resource monitoring (CPU/memory dashboards), and reproducible test data (run same workload multiple times to get stable flame graphs).
- **Revisit:** Use py-spy, flamegraph tools, or native database profilers (ANALYZE in PostgreSQL, PROFILE in Spark); practice reading the most-time-on-right rule (hottest code is rightmost in the stack).
