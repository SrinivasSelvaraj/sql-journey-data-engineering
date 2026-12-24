---
date: 2026-12-24
phase: sql
topic: NULL handling in joins, aggregates, and comparisons
---

# NULL handling in joins, aggregates, and comparisons

*SQL for analytics and engineering*

## Concept

NULL represents missing or unknown data and behaves distinctly from empty strings or zero values. In SQL, NULL comparisons always return UNKNOWN (not TRUE or FALSE), so `WHERE salary > 100000` excludes NULL salaries silently—a frequent source of incorrect row counts. This matters most in joins (where NULL keys never match, even to other NULLs) and aggregates (where NULL values are skipped by COUNT, SUM, AVG, etc., but can skew results if not handled intentionally).

Without explicit NULL handling, queries produce silently incomplete results. A LEFT JOIN with NULL matching criteria will drop rows you expected to keep. An aggregate without COALESCE can hide missing data as zero or omit entire groups. In analytics, this distinction is critical: NULL salary might mean "not disclosed" vs. "data error," requiring different business logic.

The fix is deliberate: use `IS NULL` / `IS NOT NULL` for filtering, `COALESCE()` or `NULLIF()` to substitute values, and `COUNT(*)` vs. `COUNT(column)` to understand what you're measuring. In joins, decide whether to keep or drop NULL-keyed rows explicitly.

## Practice

**Problem:** Rank jobs by average salary within each job title, but only count job postings from remote-eligible positions (job_work_from_home = TRUE). Include all job titles, even those with no remote postings, and show the count of qualifying jobs per title. Avoid silently dropping titles.

```sql
SELECT
  job_title_short,
  COUNT(CASE WHEN job_work_from_home = TRUE THEN job_id END) AS remote_job_count,
  COALESCE(ROUND(AVG(CASE WHEN job_work_from_home = TRUE THEN salary_year_avg END), 0), 0) AS avg_remote_salary,
  RANK() OVER (ORDER BY COALESCE(AVG(CASE WHEN job_work_from_home = TRUE THEN salary_year_avg END), 0) DESC) AS salary_rank
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
GROUP BY job_title_short
ORDER BY salary_rank;
```

**Why this works:** `CASE` with `WHEN job_work_from_home = TRUE` excludes both FALSE and NULL work-from-home values. `COALESCE()` converts NULL averages (titles with zero remote jobs) to 0 for consistent ranking. `COUNT(CASE...)` counts only matching rows; `COUNT(*)` would inflate the count. `WHERE salary_year_avg IS NOT NULL` pre-filters incomplete records.

## Notes

- **COUNT(*) vs. COUNT(column):** `COUNT(*)` counts rows (including NULLs); `COUNT(salary)` counts non-NULL salaries only. Use intentionally based on whether you want row count or value count.
- **NULL in JOINs:** `ON table_a.id = table_b.id` will never match if either side is NULL—use `COALESCE(a.id, 'UNKNOWN') = COALESCE(b.id, 'UNKNOWN')` if you need to group NULLs together, or handle with separate `LEFT JOIN … WHERE b.id IS NULL` for unmatched rows.
- **Three-valued logic trap:** `WHERE salary IS NOT NULL AND (salary > 100000 OR salary <= 100000)` looks complete but misses edge cases; always test NULL explicitly, never assume `NOT (condition)` covers it.
- **Aggregates silently skip NULLs:** AVG, SUM, MIN, MAX all skip NULL; this can mask data quality issues. Use `COUNT(CASE WHEN column IS NULL THEN 1 END)` to surface missing data in reports.
- **Adjacent topics:** window functions with PARTITION BY (NULL creates its own partition), type casting (NULL is typeless until COALESCE), and query plans (NULL filtering often reduces cardinality significantly—important for optimization).
