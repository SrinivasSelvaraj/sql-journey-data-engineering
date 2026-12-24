---
date: 2026-12-24
phase: sql
topic: HAVING clause: filtering aggregates vs WHERE row filtering
---

# HAVING clause: filtering aggregates vs WHERE row filtering

*SQL for analytics and engineering*

## Concept

**WHERE** filters *rows before aggregation*; **HAVING** filters *aggregated results after grouping*. WHERE operates on raw table data and cannot reference aggregate functions like SUM(), COUNT(), or AVG(). HAVING operates on the grouped result set and *must* reference aggregates or grouped columns.

This distinction matters for both correctness and performance. A common mistake is trying `WHERE COUNT(*) > 5`, which fails because WHERE cannot see aggregates. More subtly, using WHERE when HAVING is needed may silently produce wrong answers by filtering raw rows instead of groups. Conversely, pushing row-level filters into WHERE (instead of HAVING) often improves query performance because databases filter early, reducing the rows sent to the aggregation engine.

The execution order is: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY. Understanding this pipeline prevents logic errors and helps you reason about query cost.

## Practice

**Problem:** Find all job titles with an average salary above $100,000, but only for jobs posted after 2023-01-01, and only include titles that appear in at least 10 postings.

```sql
SELECT 
  job_title_short,
  COUNT(*) AS posting_count,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary
FROM job_postings_fact
WHERE 
  job_posted_date > '2023-01-01'
  AND salary_year_avg IS NOT NULL
GROUP BY job_title_short
HAVING 
  COUNT(*) >= 10
  AND AVG(salary_year_avg) > 100000
ORDER BY avg_salary DESC;
```

**Key points:** WHERE filters by `job_posted_date` and non-null salaries on raw rows. GROUP BY aggregates by title. HAVING filters groups that have ≥10 postings *and* average salary >$100k.

## Notes

- **WHERE cannot reference aggregates**: `WHERE COUNT(*) > 5` throws an error. Move it to HAVING.
- **Performance intuition**: Put all row-level filters in WHERE, not HAVING. This reduces rows before grouping and often improves execution plans by orders of magnitude.
- **NULL handling**: Aggregate functions skip NULLs by default. Use WHERE to exclude NULL salary values before aggregation if that's your intent.
- **Common mistake**: Writing `WHERE AVG(salary) > 100000` or forgetting to GROUP BY all non-aggregated columns in SELECT (depending on SQL mode/database).
- **Connects to**: window functions (which filter *after* aggregation but over partitions, not groups), subquery filtering, and cost-based query optimization.
