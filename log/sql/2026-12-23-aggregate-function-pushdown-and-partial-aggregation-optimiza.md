---
date: 2026-12-23
phase: sql
topic: Aggregate function pushdown and partial aggregation optimization
---

# Aggregate function pushdown and partial aggregation optimization

*SQL for analytics and engineering*

## Concept

Aggregate function pushdown is an optimization where the query planner moves aggregation operations (SUM, COUNT, AVG, etc.) as close as possible to the data source—ideally into subqueries, CTEs, or materialized intermediate results—rather than aggregating the final result set. Partial aggregation means computing aggregates on partitioned data before combining them, reducing memory footprint and I/O. Without these optimizations, a query might scan and sort millions of rows in memory only to collapse them into a handful of output rows, wasting CPU cycles and buffer pool space.

The technique matters most when joining large tables before aggregating. For example, joining `job_postings_fact` to a salaries table and *then* computing COUNT could explode the row count due to the join; pushing COUNT into a subquery on each table first shrinks the intermediate dataset. Many modern query planners (Postgres, Snowflake, BigQuery) apply pushdown automatically, but writing queries that *enable* pushdown—using subqueries or window functions strategically—ensures consistent performance across engines and query complexity.

What breaks without it: a join of a 10M-row fact table to a 100M-row dimension table, followed by a simple GROUP BY, could force the engine to materialize 1B rows before aggregating. The query completes, but thrashes disk I/O and memory, turning a 1-second query into a 30-second one. Explicit pushdown (subqueries with aggregates *before* the join) prevents this.

## Practice

**Problem:** You need to find the average salary by job title, but only for jobs posted in the last 90 days and located in major US metros. A naive GROUP BY after multiple joins is slow. Write a performant query that uses aggregate pushdown.

```sql
WITH recent_postings AS (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_location
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
    AND job_location IN ('New York, NY', 'San Francisco, CA', 'Austin, TX')
    AND salary_year_avg IS NOT NULL
),
title_aggregates AS (
  SELECT
    job_title_short,
    COUNT(*) as job_count,
    AVG(salary_year_avg) as avg_salary,
    MIN(salary_year_avg) as min_salary,
    MAX(salary_year_avg) as max_salary
  FROM recent_postings
  GROUP BY job_title_short
)
SELECT *
FROM title_aggregates
WHERE job_count >= 5
ORDER BY avg_salary DESC;
```

The key: filter and aggregate in `title_aggregates` *before* any outer joins or further operations. The planner can then push the COUNT and AVG computations into the scan of `recent_postings`, avoiding a large intermediate result.

## Notes

- **Explicit subqueries are your friend:** CTEs and subqueries signal intent and often prevent naive full-table joins. Modern planners inline them smartly; older ones respect the structure.
- **Watch for cardinality explosions:** One-to-many joins (e.g., job to salary history) *before* GROUP BY are the classic culprit. Always aggregate the many-side first if you don't need individual rows.
- **NULL handling in aggregates:** COUNT(*) counts all rows; COUNT(column) excludes NULLs. Pushdown is safe, but filtering NULLs before aggregation reduces false positives in downstream logic.
- **Partial aggregation on partitioned data:** If your engine supports parallel scans (Spark, Presto), aggregates computed on partition-level before combining global aggregates multiply throughput. This is automatic in distributed engines but worth understanding conceptually.
- **Related: window functions and materialized views.** Window functions can replace GROUP BY in some cases and avoid full re-grouping; materialized views bake pushdown in permanently. Both are complementary strategies.
