---
date: 2026-12-25
phase: sql
topic: Regular expression matching: performance, indexed search trade-offs
---

# Regular expression matching: performance, indexed search trade-offs

*SQL for analytics and engineering*

## Concept

Regular expression (regex) matching in SQL (`LIKE`, `SIMILAR TO`, `~`, or `REGEXP`) enables flexible text search but typically cannot use B-tree indexes, forcing full table scans. This becomes a critical bottleneck on large datasets: a query filtering 10M rows with `job_title LIKE '%Data%Engineer%'` must scan every row, whereas exact-match or range predicates on indexed columns complete in milliseconds. The trade-off is binary: regex offers expressive power (partial matches, character classes, anchors) at the cost of index inefficiency.

When regex is unavoidable—for example, validating email format or extracting job titles that contain multiple keywords in any order—the cost is paid upfront as a full table scan. However, this cost can be partially mitigated by pre-filtering with indexed columns (e.g., job category, posting date) to reduce the candidate set before applying the regex. Without awareness of this trade-off, well-intentioned analysts write `SELECT * FROM job_postings_fact WHERE job_title ~ '(Data|Analytics|BI).*(Engineer|Analyst)'`, creating a query that crawls through millions of rows on every execution.

## Practice

**Problem:** Find job postings where the job title contains both "Data" and "Engineer" (in any order, case-insensitive), and limit results to remote positions posted in the last 90 days. Optimize for readability and performance.

```sql
SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_posted_date
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  AND LOWER(job_title_short) ~ 'data.*engineer|engineer.*data'
ORDER BY job_posted_date DESC;
```

**Why this works:** The indexed `job_work_from_home` and `job_posted_date` predicates execute first, dramatically reducing the row set before the regex is applied. If `job_posted_date` has a B-tree index, the query plan filters to ~5–10% of the table before regex scanning. Converting to `LOWER()` ensures case-insensitive matching without sacrificing the index pushdown of earlier predicates.

## Notes

- **Index-hostile patterns:** Leading wildcards (`LIKE '%term'`) and unbounded character classes (`.*`) cannot use indexes; leading anchors (`LIKE 'term%'`) sometimes can, depending on the database engine.
- **Adjacent optimization:** Full-text search indexes (PostgreSQL `tsvector`, MySQL `FULLTEXT`) and specialized collation indexes outperform regex for common use cases like job title matching; consider refactoring high-volume regex queries into categorical columns.
- **Plan inspection is essential:** Always `EXPLAIN` or `EXPLAIN ANALYZE` regex queries on production-scale data; a query that "feels fast" on 100K rows becomes unacceptable at 100M rows.
- **Pre-filter aggressively:** Combine indexed predicates (date ranges, boolean flags, foreign keys) with regex; every row eliminated before regex evaluation saves CPU and I/O.
- **Revisit: string normalization** (stemming, tokenization) and materialized summary tables; for recurring regex patterns, pre-compute matches and store as a flag column to convert expensive queries into index lookups.
