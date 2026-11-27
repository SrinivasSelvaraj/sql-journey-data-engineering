---
date: 2026-11-27
phase: sql
topic: Query profiling: identifying CPU, memory and I/O bottlenecks
---

# Query profiling: identifying CPU, memory and I/O bottlenecks

*SQL for analytics and engineering*

## Concept

Query profiling is the systematic analysis of execution plans and runtime metrics to locate where a query spends most of its time and resources. Rather than assuming a query is "slow," profiling reveals whether the bottleneck is CPU-intensive operations (sorting, aggregation), memory pressure (hash joins, window functions spilling to disk), or I/O bound work (table scans, index misses). In SQL engines like PostgreSQL, MySQL, or Snowflake, tools like `EXPLAIN ANALYZE` show actual rows processed, execution time per node, and buffer usage—critical data for deciding whether to add an index, restructure a join, or partition a table.

Without profiling, engineers waste time optimizing the wrong part of a query. A query that appears slow at the application level might actually spend 90% of its time reading a large table sequentially because a WHERE clause isn't indexed, or it might be blocked by a memory-exhausted sort operation. Profiling forces you to follow the evidence, not intuition. It's especially important in analytics where queries run on large datasets; a 2-second query that scans 50 million rows is acceptable, but the same query doing a full table scan plus a sort on memory is not.

## Practice

**Problem:** You have a job_postings_fact table with 500k rows. A common analytics query filters for remote work and ranks salaries by location, but it's taking 15 seconds to return results. Write a query and profile it to identify the bottleneck.

```sql
-- Unoptimized query (likely I/O + memory bottleneck)
EXPLAIN ANALYZE
SELECT 
  job_location,
  job_title_short,
  salary_year_avg,
  ROW_NUMBER() OVER (PARTITION BY job_location ORDER BY salary_year_avg DESC) AS rank
FROM job_postings_fact
WHERE job_work_from_home = TRUE
ORDER BY job_location, rank;

-- After profiling, if the WHERE clause is not indexed, add index on job_work_from_home
CREATE INDEX idx_remote_work ON job_postings_fact(job_work_from_home);

-- If PARTITION BY job_location is causing memory spill, cluster or pre-filter
-- If full table scan dominates, add composite index on (job_work_from_home, job_location)
CREATE INDEX idx_remote_location ON job_postings_fact(job_work_from_home, job_location);

-- Optimized query with better index utilization
EXPLAIN ANALYZE
SELECT 
  job_location,
  job_title_short,
  salary_year_avg,
  ROW_NUMBER() OVER (PARTITION BY job_location ORDER BY salary_year_avg DESC) AS rank
FROM job_postings_fact
WHERE job_work_from_home = TRUE
ORDER BY job_location, rank;
```

## Notes

- **Read the full EXPLAIN output**: focus on `Seq Scan` vs `Index Scan`, `Buffers: shared hit/read`, and `actual time` per node. High buffer reads = I/O bottleneck; high memory usage in sort/hash = memory spill.
- **Don't optimize prematurely**: profile first. A query with a 50ms table scan is often acceptable; one with a 50ms unindexed join in a loop is not.
- **Window functions and CTEs hide complexity**: EXPLAIN ANALYZE shows whether window functions are streaming (good) or materializing a full partition to memory (bad). Rewrite if memory spill occurs.
- **Index selectivity matters**: an index on a low-cardinality column (e.g., job_work_from_home with 2 values) may not be used if the planner expects >5% of rows. Composite indexes and filtered indexes often work better.
- **Connects to**: query plan caching, statistics staleness (run ANALYZE TABLE), cost-based vs rule-based optimization, and denormalization trade-offs in OLAP systems.
