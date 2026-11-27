---
date: 2026-11-27
phase: sql
topic: Common Table Expressions: when they block optimization
---

# Common Table Expressions: when they block optimization

*SQL for analytics and engineering*

## Concept

Common Table Expressions (CTEs) are a powerful tool for breaking down complex queries into readable steps, but they can become a performance bottleneck when the query optimizer cannot push predicates through them or materialize them efficiently. Unlike views or subqueries in FROM clauses, CTEs—especially those defined with `WITH`—are often treated as optimization barriers. The optimizer may materialize (execute and store) a CTE fully before passing its results to the outer query, even if the outer query filters for a tiny subset of rows.

The critical case: when you build a CTE that aggregates or transforms millions of rows, then filter heavily in the outer query, the CTE still executes in full. This is especially problematic in recursive CTEs or CTEs that perform expensive joins or window functions. Modern SQL engines (BigQuery, Postgres 12+, Snowflake) have improved predicate pushdown, but the behavior is inconsistent and engine-specific. You must reason about whether filtering *before* the CTE or *within* it will be more efficient.

What breaks without awareness: a query that runs in 2 seconds as a nested subquery might take 30 seconds as a CTE if the optimizer cannot see that only 0.1% of CTE output is needed. Conversely, over-nesting subqueries hurts readability and can confuse optimizers. The balance is knowing when to use CTEs for clarity *and* performance, and when to inline or restructure to let the optimizer work.

## Practice

**Problem:** Find the top 3 job titles by average salary, but only for remote positions posted in the last 90 days. Write the query using a CTE, then identify whether the CTE risks being over-materialized.

```sql
-- Approach 1: CTE that filters early (better)
WITH remote_recent_jobs AS (
  SELECT
    job_title_short,
    salary_year_avg,
    job_posted_date
  FROM job_postings_fact
  WHERE job_work_from_home = TRUE
    AND job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
)
SELECT
  job_title_short,
  AVG(salary_year_avg) AS avg_salary,
  COUNT(*) AS job_count
FROM remote_recent_jobs
GROUP BY job_title_short
ORDER BY avg_salary DESC
LIMIT 3;

-- Approach 2: Inline subquery (sometimes forces better optimization)
SELECT
  job_title_short,
  AVG(salary_year_avg) AS avg_salary,
  COUNT(*) AS job_count
FROM (
  SELECT
    job_title_short,
    salary_year_avg
  FROM job_postings_fact
  WHERE job_work_from_home = TRUE
    AND job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
) filtered_jobs
GROUP BY job_title_short
ORDER BY avg_salary DESC
LIMIT 3;
```

**Why this matters:** Approach 1 is clearer, but if the CTE materializes before the GROUP BY, you risk scanning all remote jobs even if only 3 titles dominate. Approach 2 gives the optimizer a better chance to push the filter and aggregation together. For this specific problem, both should perform similarly, but on larger datasets with multiple CTEs, the difference is dramatic.

## Notes

- **CTE materialization is non-deterministic**: modern engines try to inline and optimize CTEs, but legacy behavior (full materialization) persists. Always examine the query plan in your target engine; explain what you observe in an interview.
- **Recursive CTEs almost always materialize**: if you use `WITH RECURSIVE`, expect the entire result set to be built before filtering. Use `LIMIT` or early predicates cautiously; they may not reduce work.
- **Multiple CTEs compound the risk**: chaining `WITH a AS (...), b AS (SELECT * FROM a), c AS (SELECT * FROM b)` can cause triple materialization. Flatten when possible or use temp tables in production.
- **Predicate pushdown varies by engine**: BigQuery and Snowflake push filters aggressively; PostgreSQL 11 and earlier do not. Always profile on your target platform; a "correct" query on Postgres may be slow on BigQuery or vice versa.
- **CTEs for readability vs. performance trade-off**: use CTEs for step-by-step logic during development and in interviews to show your reasoning. In production, measure; convert to subqueries or temp tables if the plan is poor. Mention this trade-off explicitly in interviews.
