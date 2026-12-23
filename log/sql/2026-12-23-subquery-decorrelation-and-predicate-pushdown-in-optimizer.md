---
date: 2026-12-23
phase: sql
topic: Subquery decorrelation and predicate pushdown in optimizer
---

# Subquery decorrelation and predicate pushdown in optimizer

*SQL for analytics and engineering*

## Concept

Subquery decorrelation transforms a correlated subquery (one that references outer query tables) into a join or semi-join, allowing the optimizer to execute it once instead of repeatedly for each outer row. Without decorrelation, a correlated subquery becomes an expensive nested-loop operation: for every row in the outer table, the database must re-execute the inner query. Predicate pushdown pushes filter conditions as far down the execution plan as possible—into subqueries, joins, and table scans—to reduce the volume of data flowing through each operator before aggregation or joining occurs.

Both optimizations are critical for analytics queries involving CTEs, derived tables, and window functions. When a predicate applies to a subquery's result, pushing it into the subquery itself eliminates rows early. When a subquery is correlated on a join key, decorrelation converts the logical structure into a form the optimizer can flatten into a single-pass hash or merge join, often cutting execution time from seconds to milliseconds. Without these optimizations, queries on billion-row tables become intractable.

## Practice

**Problem:** Find job titles where the average salary is above the company's (location's) median salary, without scanning the entire salary distribution twice.

```sql
-- BEFORE: Correlated subquery (slow—re-executes for each job_postings row)
SELECT DISTINCT job_title_short
FROM job_postings_fact outer_jobs
WHERE salary_year_avg > (
  SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg)
  FROM job_postings_fact inner_jobs
  WHERE inner_jobs.job_location = outer_jobs.job_location
);

-- AFTER: Decorrelated with CTE + predicate pushdown (fast—single pass)
WITH location_medians AS (
  SELECT 
    job_location,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) AS median_salary
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL  -- predicate pushed down
  GROUP BY job_location
)
SELECT DISTINCT jp.job_title_short
FROM job_postings_fact jp
INNER JOIN location_medians lm
  ON jp.job_location = lm.job_location
WHERE jp.salary_year_avg > lm.median_salary;  -- filter after join, not in subquery
```

## Notes

- **Correlated subquery red flag:** Any reference to an outer table inside a `WHERE`, `FROM`, or `SELECT` subclause suggests potential decorrelation opportunity. Rewrite as a join or CTE if possible.
- **Predicate timing matters:** Push selective predicates (e.g., `job_posted_date > '2024-01-01'`) into the innermost subquery/CTE to minimize rows before expensive operations like aggregation or join.
- **Semi-join vs. inner join:** Use `EXISTS` or `IN` (semi-join semantics) when you only need to know presence, not cardinality; decorrelation may convert these into hash semi-joins, which are faster than full joins when duplicate handling is automatic.
- **Plan inspection:** Use `EXPLAIN` or `EXPLAIN ANALYZE` to verify the optimizer chose a non-nested-loop plan; look for "Hash Join" or "Merge Join" after decorrelation, not "Nested Loop" with repeated scans.
- **Adjacent topics:** Ties directly to cost-based optimization, join ordering, and materialization strategies (CTE vs. inline); also relevant to window function placement and `FILTER` clauses in aggregates.
