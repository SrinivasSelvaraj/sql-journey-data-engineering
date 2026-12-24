---
date: 2026-12-24
phase: sql
topic: CASE expressions for conditional aggregation and pivoting
---

# CASE expressions for conditional aggregation and pivoting

*SQL for analytics and engineering*

## Concept

CASE expressions enable conditional logic within aggregate functions, transforming raw columns into categorical metrics without requiring multiple queries or subqueries. Instead of filtering data at the WHERE clause level, CASE lets you count, sum, or average *different subsets* of rows in a single pass: `SUM(CASE WHEN condition THEN value ELSE 0 END)` counts only rows meeting that condition.

This matters because pivoting—converting rows into columns—and conditional aggregation are core interview patterns. Without CASE, you'd need self-joins, UNION ALL, or multiple aggregate queries, all of which are slower and harder to reason about. With CASE, you can produce a single-scan result showing, for example, remote vs. on-site job counts and average salaries side-by-side in one grouped query.

The technique breaks down when logic becomes deeply nested or when you try to aggregate over already-aggregated CASE results. It also requires careful NULL handling: `CASE WHEN x THEN y ELSE 0 END` and `CASE WHEN x THEN y END` behave differently in SUM() operations (the second ignores NULLs, the first counts them as 0).

## Practice

**Problem:** For each job title, calculate the total count of postings, the count of remote-eligible postings, the average salary across all postings, and the average salary for remote-only postings.

```sql
SELECT
  job_title_short,
  COUNT(*) AS total_postings,
  SUM(CASE WHEN job_work_from_home = TRUE THEN 1 ELSE 0 END) AS remote_postings,
  ROUND(AVG(salary_year_avg), 0) AS avg_salary_all,
  ROUND(AVG(CASE WHEN job_work_from_home = TRUE THEN salary_year_avg ELSE NULL END), 0) AS avg_salary_remote
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
GROUP BY job_title_short
ORDER BY total_postings DESC;
```

## Notes

- **NULL handling trap:** `AVG(CASE WHEN x THEN y END)` excludes NULLs from the average denominator, while `AVG(CASE WHEN x THEN y ELSE 0 END)` includes zeros—pick carefully based on intent.
- **Performance consideration:** CASE inside aggregates is fast (single table scan, no joins), but deeply nested CASE or CASE in WHERE clauses can confuse query planners—use EXPLAIN to verify.
- **Pivoting bridge:** CASE + GROUP BY is the foundation for pivot tables; some databases offer native PIVOT syntax, but CASE is portable and forces you to understand the logic.
- **Common mistake:** Forgetting to alias CASE expressions or using them in HAVING without understanding which aggregation level they operate on.
- **Related topics:** window functions (which also enable conditional logic), materialized views (caching CASE-heavy aggregations), and query plan reading (understanding why CASE in WHERE can disable indexes).
