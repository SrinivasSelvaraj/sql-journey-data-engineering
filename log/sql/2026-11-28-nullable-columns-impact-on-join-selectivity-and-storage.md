---
date: 2026-11-28
phase: sql
topic: Nullable columns: impact on join selectivity and storage
---

# Nullable columns: impact on join selectivity and storage

*SQL for analytics and engineering*

## Concept

Nullable columns affect join selectivity because NULL values never match in standard SQL joins (not even `NULL = NULL`). When joining two tables where the join key contains NULLs, those rows are silently filtered out, potentially causing incorrect row counts or missing data in downstream analytics. This is especially dangerous in left/outer joins where you expect all rows from the left table to appear, but NULLs in the join key break that expectation.

Storage-wise, nullable columns consume additional overhead: most databases store a null bitmap or length prefix to track which values are NULL. For large fact tables with millions of rows, this adds up. More importantly, nullable join keys force the query planner to be conservative—it cannot assume cardinality reductions or use certain join optimization strategies. Without nullable column awareness, you may get nested-loop joins instead of hash joins, dramatically slowing performance.

In analytics and ETL pipelines, unhandled NULLs in join keys are a common source of silent bugs: row counts don't match expectations, metrics are understated, and debugging is hard because the query runs without error. Best practice is to coalesce or filter NULLs explicitly in join conditions and document the business rule for each nullable key.

## Practice

**Problem:** You're joining `job_postings_fact` to a `company_dim` table on `company_id`. The join key in `job_postings_fact.company_id` is nullable (some postings don't have a company ID recorded). Write a query that counts job postings by company, but ensures that postings with missing company IDs are grouped separately and not silently dropped.

```sql
SELECT
  COALESCE(c.company_name, 'Unknown Company') AS company_name,
  COUNT(*) AS posting_count,
  COUNT(DISTINCT jp.job_id) AS unique_job_ids
FROM job_postings_fact jp
LEFT JOIN company_dim c
  ON jp.company_id = c.company_id
  AND jp.company_id IS NOT NULL
GROUP BY COALESCE(c.company_name, 'Unknown Company')
ORDER BY posting_count DESC;
```

**Why this works:** The `AND jp.company_id IS NOT NULL` clause in the join condition prevents NULL keys from being dropped; they still appear in the LEFT JOIN result with `c.company_name = NULL`. Then `COALESCE(c.company_name, 'Unknown Company')` groups and labels them. Without this, rows with `company_id = NULL` would vanish entirely.

## Notes

- **NULL in INNER JOIN is silent data loss:** An INNER JOIN with a nullable key will drop rows with NULL; use LEFT JOIN + explicit IS NOT NULL filtering and COALESCE to surface them.
- **Join selectivity misconception:** Many assume a join reduces rows by a fixed ratio; nullable keys break this assumption. Run EXPLAIN ANALYZE to verify cardinality estimates vs. actual.
- **Storage and index design:** Nullable columns cannot be part of a unique index. If your join key should be unique, make it NOT NULL at the schema level to enable stricter constraints and better planner estimates.
- **ETL checkpoints:** Always validate row counts before and after joins in pipelines. A sudden drop in row count is often a sign of unexpected NULLs in join keys.
- **Related: Data quality rules and profiling:** Profile nullable percentages in join keys during data onboarding. High null rates may indicate data collection issues or require business logic redesign (e.g., synthetic keys or default surrogate values).
