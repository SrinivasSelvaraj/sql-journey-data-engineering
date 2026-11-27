---
date: 2026-11-27
phase: sql
topic: Subquery optimization: correlated vs uncorrelated execution
---

# Subquery optimization: correlated vs uncorrelated execution

*SQL for analytics and engineering*

## Concept

A **correlated subquery** references columns from the outer query's current row, forcing re-execution for each outer row—potentially O(n²) complexity. An **uncorrelated subquery** (or derived table) executes once and returns a static result set, then joins or filters against it—O(n log n) or O(n).

Correlated subqueries are necessary when you need row-by-row context: ranking within groups, checking if a row meets criteria relative to its peers, or conditional aggregates. However, most analytics queries can be rewritten using `JOIN`, `WINDOW FUNCTIONS`, or `GROUP BY` to avoid the performance cliff. Modern query optimizers sometimes detect and unnest correlated subqueries, but explicit uncorrelated approaches are more predictable and faster.

The difference becomes critical at scale. A correlated subquery on 100k rows might execute 100k separate subqueries; the same logic as a `LEFT JOIN` or `ROW_NUMBER() OVER()` executes once. Without optimization awareness, you can accidentally write O(n²) queries that timeout in production.

## Practice

**Problem:** For each job posting, find whether its salary is above the average salary for its job title. Return job_id, job_title_short, salary_year_avg, and a flag is_above_title_avg.

```sql
-- ❌ Correlated subquery (re-runs for every row)
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  CASE WHEN salary_year_avg > (
    SELECT AVG(salary_year_avg)
    FROM job_postings_fact jpf2
    WHERE jpf2.job_title_short = jpf1.job_title_short
      AND jpf2.salary_year_avg IS NOT NULL
  ) THEN 1 ELSE 0 END AS is_above_title_avg
FROM job_postings_fact jpf1
WHERE salary_year_avg IS NOT NULL;

-- ✅ Uncorrelated: pre-compute avg, then join once
WITH title_avg AS (
  SELECT
    job_title_short,
    AVG(salary_year_avg) AS avg_salary
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL
  GROUP BY job_title_short
)
SELECT
  jpf.job_id,
  jpf.job_title_short,
  jpf.salary_year_avg,
  CASE WHEN jpf.salary_year_avg > ta.avg_salary THEN 1 ELSE 0 END AS is_above_title_avg
FROM job_postings_fact jpf
LEFT JOIN title_avg ta ON jpf.job_title_short = ta.job_title_short
WHERE jpf.salary_year_avg IS NOT NULL;

-- ✅ Alternative: window function (often fastest)
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  CASE WHEN salary_year_avg > AVG(salary_year_avg) OVER (PARTITION BY job_title_short) THEN 1 ELSE 0 END AS is_above_title_avg
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL;
```

## Notes

- **Correlated subqueries are rarely the fastest choice in analytics.** Even when logically necessary, prefer `WINDOW FUNCTIONS` or `LEFT JOIN` to derived tables—they're clearer and optimizers handle them better.
- **Watch the query plan.** Look for "Nested Loop" + subquery execution count in EXPLAIN output; that's your red flag. Good plans show "Hash Join" or single scan + aggregation.
- **CTEs and derived tables don't guarantee optimization.** Uncorrelated `WITH` clauses can still be inlined or rewritten; always verify the plan rather than assuming readability equals performance.
- **NULLs in comparisons.** Correlated subqueries with `>`, `<`, or `IN` silently exclude NULLs; uncorrelated approaches may behave differently—use `COALESCE` or handle explicitly.
- **Revisit: query optimizer capabilities, execution plans (EXPLAIN), window functions, and JOIN strategies.** This concept ties into understanding why your query is slow and what the planner is actually doing.
