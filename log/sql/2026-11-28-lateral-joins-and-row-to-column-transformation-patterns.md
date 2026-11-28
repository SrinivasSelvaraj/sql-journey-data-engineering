---
date: 2026-11-28
phase: sql
topic: Lateral joins and row-to-column transformation patterns
---

# Lateral joins and row-to-column transformation patterns

*SQL for analytics and engineering*

## Concept

A lateral join (or correlated subquery with `CROSS APPLY` / `LATERAL` in modern SQL dialects) allows each row from the left table to independently invoke a subquery on the right, with the subquery receiving values from the current left row. This differs from a standard `JOIN`, where the join condition is evaluated once across all rows. Lateral joins are essential when you need **per-row aggregation, ranking, or filtering** that depends on the current row's context—for example, finding the top 3 salaries within each job category, or the most recent posting date per location.

Row-to-column transformation (unpivoting or pivoting) reorganizes data between tall-and-narrow and short-and-wide formats. A lateral join often precedes or complements this: you first select and rank rows per group, then pivot the results into columns. Without these patterns, you either miss data entirely (filtering before grouping) or produce cartesian explosions and incorrect aggregates (joining too early). The query planner must understand that the subquery is not independent; misunderstanding this leads to redundant scans or memory bloat.

Performance matters because a naive lateral join can execute the correlated subquery once per row, multiplying work. Modern planners (PostgreSQL 13+, SQL Server, BigQuery) optimize lateral joins by flattening or batching subqueries where possible. Knowing how your engine handles these—and writing them to allow optimization—separates efficient analytics SQL from queries that timeout.

## Practice

**Problem:** For each job location, find the top 2 job titles by average salary in that location, along with how many postings exist for each title. Return location, job_title_short, avg_salary, and posting_count, ordered by location and avg_salary descending.

```sql
SELECT
  jp1.job_location,
  jp1.job_title_short,
  ROUND(AVG(jp1.salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS posting_count
FROM job_postings_fact jp1
WHERE EXISTS (
  SELECT 1
  FROM (
    SELECT
      jp2.job_title_short,
      AVG(jp2.salary_year_avg) AS title_avg_salary
    FROM job_postings_fact jp2
    WHERE jp2.job_location = jp1.job_location
      AND jp2.salary_year_avg IS NOT NULL
    GROUP BY jp2.job_title_short
    ORDER BY title_avg_salary DESC
    LIMIT 2
  ) top_titles
  WHERE top_titles.job_title_short = jp1.job_title_short
)
  AND jp1.salary_year_avg IS NOT NULL
GROUP BY jp1.job_location, jp1.job_title_short
ORDER BY jp1.job_location, avg_salary DESC;
```

**Alternative using window functions (often more efficient):**
```sql
WITH ranked_titles AS (
  SELECT
    job_location,
    job_title_short,
    AVG(salary_year_avg) OVER (PARTITION BY job_location, job_title_short) AS avg_salary,
    ROW_NUMBER() OVER (PARTITION BY job_location ORDER BY AVG(salary_year_avg) OVER (PARTITION BY job_location, job_title_short) DESC) AS rank
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL
)
SELECT
  job_location,
  job_title_short,
  avg_salary,
  COUNT(*) AS posting_count
FROM ranked_titles
WHERE rank <= 2
GROUP BY job_location, job_title_short, avg_salary
ORDER BY job_location, avg_salary DESC;
```

## Notes

- **Lateral vs. window functions:** Lateral joins are explicit correlation; window functions achieve similar logic but are declarative and typically faster. Use lateral when you need true per-row side effects (e.g., calling a stored procedure); prefer window functions for aggregation and ranking in analytics.

- **Cardinality explosion:** A common mistake is lateral-joining without an explicit `LIMIT` or `WHERE` in the subquery, causing the left table to repeat for every match. Always constrain the right side.

- **NULL handling:** Correlated subqueries with `EXISTS` short-circuit on first match, saving work. Use `NOT EXISTS` or `LEFT JOIN` carefully; they behave differently on NULL keys.

- **Plan inspection:** Use `EXPLAIN` to verify your engine flattened or batched the lateral join. If you see "Nested Loop × N rows scanned," the subquery ran N times; consider materializing with a CTE or switching to a window function.

- **Pivot context:** Lateral joins often pair with `CASE` statements or `STRING_AGG` / `ARRAY_AGG` to rotate results into columns. This is row-to-column transformation; practice both directions (PIVOT/UNPIVOT in T-SQL, `FILTER` clause in PostgreSQL).
