---
date: 2026-12-23
phase: sql
topic: Statistics collection: histograms, cardinality estimation, query costing
---

# Statistics collection: histograms, cardinality estimation, query costing

*SQL for analytics and engineering*

## Concept

Database query optimizers rely on **statistics**—metadata about table size, column value distributions, and data types—to choose execution plans. Histograms and cardinality estimates tell the planner how many rows satisfy a filter (`salary_year_avg > 100000`), how selective an index will be, and whether to use a nested loop or hash join. Without accurate statistics, the optimizer may choose a full table scan instead of an index seek, or a sort instead of a streamed aggregation, turning a millisecond query into minutes.

Cardinality estimation is the core: predicting how many rows pass each filter step. When statistics are stale or missing (e.g., after a bulk insert), the optimizer guesses uniformly across the domain, leading to terrible plans. Histograms capture skew—if 80% of jobs are in New York, a filter on `job_location = 'New York'` should not reduce cardinality as much as the optimizer thinks if it assumes uniform distribution.

In real systems, you monitor plan quality by comparing estimated rows (from EXPLAIN) against actual rows, regenerate statistics on large tables after ETL, and sometimes hint the optimizer when statistics fail. This is especially critical in data warehouses where join selectivity compounds mistakes across five-table stars.

## Practice

**Problem:** You have a `job_postings_fact` table with 500K rows. After a weekly bulk load of 50K new records, queries on `job_work_from_home` and `job_posted_date` are running slowly. Write a query to identify whether recent jobs are skewed toward remote work, and ensure the optimizer has statistics to choose a good plan.

```sql
-- First, regenerate statistics (platform-specific; shown for PostgreSQL and T-SQL patterns)
ANALYZE job_postings_fact;
-- or in SQL Server: UPDATE STATISTICS job_postings_fact

-- Now write the analytical query with correct joins/filters
SELECT 
  job_work_from_home,
  COUNT(*) AS job_count,
  ROUND(AVG(salary_year_avg), 0) AS avg_salary,
  COUNT(*) * 100.0 / SUM(COUNT(*)) OVER () AS pct_of_total
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY job_work_from_home
ORDER BY job_count DESC;

-- Check the plan to confirm the optimizer estimated cardinality correctly
EXPLAIN (ANALYZE, BUFFERS) 
SELECT 
  job_work_from_home,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY job_work_from_home;
```

The `ANALYZE` / `UPDATE STATISTICS` forces the optimizer to rescan column distributions; the `EXPLAIN ANALYZE` output shows estimated vs. actual row counts at each step—if they diverge badly, statistics are stale.

## Notes

- **Stale statistics hurt most after bulk operations**: After INSERT ... SELECT or TRUNCATE + reload, regenerate stats immediately. Set autostats on if your engine supports it (SQL Server, Redshift do; PostgreSQL does not).
- **Histogram skew vs. uniform assumption**: If `job_location` has 90% NYC and 10% spread across other cities, a filter on `job_location = 'Austin'` will be wildly underestimated if the optimizer assumes uniform. Some engines (PostgreSQL, Oracle) build histograms; others use density.
- **Cardinality estimation compounds in joins**: Mistakes multiply across tables. A 2× overestimate on table A × 2× overestimate on table B = 4× wrong plan for the join. Always sanity-check multi-table EXPLAIN output.
- **Column statistics vs. index statistics**: Column stats inform filter selectivity; index stats inform access method choice. Missing column stats can cause the optimizer to avoid a good index altogether.
- **Revisit: selectivity predicates, join order, and cost model tuning** (hints, parallelism settings). Also related: partition pruning (stats per partition) and adaptive query execution (re-optimize mid-flight if estimates are wrong).
