---
date: 2026-12-24
phase: sql
topic: String aggregation: STRING_AGG, LISTAGG, GROUP_CONCAT trade-offs
---

# String aggregation: STRING_AGG, LISTAGG, GROUP_CONCAT trade-offs

*SQL for analytics and engineering*

## Concept

String aggregation functions combine multiple row values into a single delimited string within a GROUP BY query. The three major dialects are PostgreSQL's `STRING_AGG(column, delimiter)`, Oracle/Exadata's `LISTAGG(column, delimiter)`, and MySQL's `GROUP_CONCAT(column SEPARATOR delimiter)`. Each syntax differs slightly, but all solve the same problem: pivoting denormalized data into a readable summary without spawning multiple result rows.

This matters in analytics when you need to report on many-to-one relationships compactly—e.g., listing all job titles offered by a recruiter, or all locations where a role is posted. Without aggregation, you'd either duplicate summary metrics across rows (inflating GROUP BY counts and memory) or run N+1 queries. String aggregation also avoids expensive self-joins and window functions when order and deduplication aren't critical.

The gotcha: aggregation functions don't guarantee order and may truncate silently if output exceeds a system limit (MySQL's `group_concat_max_len`, or query memory limits in Postgres). Missing ORDER BY inside the aggregation, or forgetting to filter NULLs, produces garbage strings with unwanted commas or empty values.

## Practice

**Problem:** For each job title, list all unique locations where it's posted, sorted alphabetically, and count how many postings exist. Return only titles with 10+ postings.

```sql
SELECT 
  job_title_short,
  COUNT(*) AS posting_count,
  STRING_AGG(DISTINCT job_location, '; ' ORDER BY job_location) AS locations
FROM job_postings_fact
GROUP BY job_title_short
HAVING COUNT(*) >= 10
ORDER BY posting_count DESC;
```

**PostgreSQL note:** Use `STRING_AGG(DISTINCT job_location, '; ' ORDER BY job_location)` (Postgres 13+) or `STRING_AGG(job_location, '; ' ORDER BY job_location)` with a subquery DISTINCT if on earlier versions.

**MySQL equivalent:**
```sql
SELECT 
  job_title_short,
  COUNT(*) AS posting_count,
  GROUP_CONCAT(DISTINCT job_location ORDER BY job_location SEPARATOR '; ') AS locations
FROM job_postings_fact
GROUP BY job_title_short
HAVING COUNT(*) >= 10
ORDER BY posting_count DESC;
```

## Notes

- **NULL handling:** `STRING_AGG` and `GROUP_CONCAT` skip NULLs by default, but confirm dialect behavior; use `COALESCE()` if you need explicit placeholders.
- **Order matters:** Always include `ORDER BY` *inside* the aggregation function (not the outer query) to guarantee deterministic string order; without it, results vary between runs.
- **Memory and limits:** Set `group_concat_max_len` in MySQL before large aggregations; Postgres respects work_mem but can spill to disk. Test with real data volumes.
- **Adjacent skills:** Combines with window functions (`ROW_NUMBER()`) for conditional aggregation, and with FILTER clauses (Postgres) to aggregate subsets without subqueries.
- **Interview trap:** Confuse `STRING_AGG(col, ',')` with `ARRAY_AGG(col)` (Postgres array type); they're different—strings are more portable across systems, arrays are more flexible for downstream processing.
