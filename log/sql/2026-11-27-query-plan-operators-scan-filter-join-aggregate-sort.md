---
date: 2026-11-27
phase: sql
topic: Query plan operators: scan, filter, join, aggregate, sort
---

# Query plan operators: scan, filter, join, aggregate, sort

*SQL for analytics and engineering*

## Concept

A query plan is the execution roadmap your database generates from your SQL. It chains together five core operators—**scan** (read table), **filter** (WHERE), **join** (combine tables), **aggregate** (GROUP BY, COUNT), and **sort** (ORDER BY)—each with a cost. Understanding this matters because a syntactically correct query can be 100× slower than necessary if the plan is inefficient. For example, filtering *after* a join instead of *before* forces the database to process millions of rows it could have discarded upfront.

The plan's efficiency hinges on three principles: (1) **reduce rows early** (push filters down before joins), (2) **index on join keys and WHERE columns**, and (3) **avoid sorting unless required** (sorting is expensive; aggregates often sort implicitly). Without this reasoning, you'll write queries that pass functional tests but timeout in production. During interviews, explaining your reasoning about the plan—not just the result—demonstrates systems thinking.

## Practice

**Problem:** Find the average salary for remote work-from-home jobs posted in the last 90 days, grouped by job title, showing only titles with 5+ postings. Order by average salary descending.

```sql
SELECT
  job_title_short,
  COUNT(*) as posting_count,
  ROUND(AVG(salary_year_avg), 0) as avg_salary
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  AND salary_year_avg IS NOT NULL
GROUP BY job_title_short
HAVING COUNT(*) >= 5
ORDER BY avg_salary DESC;
```

**Plan reasoning:** The WHERE clause filters (scan → filter on date and remote status) before the aggregate, reducing input rows drastically. HAVING filters groups *after* aggregation (correct placement). Index on `(job_work_from_home, job_posted_date)` would accelerate the scan. The final sort is unavoidable here but affects only the result set, not intermediate rows.

## Notes

- **Filter pushdown:** Always move WHERE conditions as close to the scan as possible; never filter after a join unless the join itself produces the column you need.
- **NULL handling:** `salary_year_avg IS NOT NULL` prevents silent errors in aggregates; NULL rows don't break COUNT(*) but do break AVG() calculations.
- **Index strategy:** Composite indexes on (boolean_flag, date) or (join_key, filter_column) are more efficient than single-column indexes for this workload.
- **HAVING vs. WHERE:** WHERE filters *before* grouping (cheaper), HAVING filters *after* (use only when your condition involves the aggregate function itself).
- **Adjacent skills:** Learn EXPLAIN/EXPLAIN ANALYZE output format in your DB; trace actual vs. estimated rows; revisit join types (INNER, LEFT) and their plan implications.
