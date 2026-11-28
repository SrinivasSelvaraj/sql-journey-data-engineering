---
date: 2026-11-28
phase: sql
topic: DISTINCT vs GROUP BY: semantic differences and performance
---

# DISTINCT vs GROUP BY: semantic differences and performance

*SQL for analytics and engineering*

## Concept

**DISTINCT** removes duplicate *rows* from a result set after all columns are selected, applying to the full row. **GROUP BY** partitions rows into groups based on column values, allowing aggregate functions (COUNT, SUM, AVG) and optional filtering (HAVING). They appear similar when used without aggregates, but semantics differ: `SELECT DISTINCT col1, col2` returns unique combinations, while `SELECT col1, col2 FROM table GROUP BY col1, col2` does the same *only* by coincidence—GROUP BY is designed for aggregation, not deduplication.

Performance diverges significantly under load. DISTINCT must materialize or hash the entire result set to identify duplicates; GROUP BY builds hash tables or sorts during grouping, but can short-circuit if only grouped columns are needed. When you *need* aggregation (sums, counts per group), GROUP BY is mandatory. When you only need unique rows, DISTINCT is simpler and sometimes faster because the optimizer knows no aggregation is required. Choosing wrong leads to either incorrect results (using DISTINCT when you need aggregates) or wasted computation (using GROUP BY to deduplicate when DISTINCT suffices).

## Practice

**Problem:** Find the count of unique job titles and the average salary for each work-from-home status. Identify how many distinct job locations exist overall.

```sql
-- Correct: GROUP BY for per-group aggregates
SELECT 
  job_work_from_home,
  COUNT(DISTINCT job_title_short) AS unique_titles,
  AVG(salary_year_avg) AS avg_salary
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
GROUP BY job_work_from_home;

-- Correct: DISTINCT for deduplication only
SELECT DISTINCT job_location
FROM job_postings_fact
WHERE job_location IS NOT NULL;

-- Incorrect (common mistake): GROUP BY without aggregates
-- Returns arbitrary row per group, semantically confusing
SELECT job_work_from_home, job_title_short, salary_year_avg
FROM job_postings_fact
GROUP BY job_work_from_home
-- Missing: job_title_short, salary_year_avg not in GROUP BY → error or non-deterministic
```

## Notes

- **NULL handling:** DISTINCT treats NULL as a value and groups it; GROUP BY does the same. Both include NULL in results unless filtered explicitly (`WHERE col IS NOT NULL`).
- **Cardinality matters:** Use DISTINCT on low-cardinality sets (job locations, statuses). GROUP BY is essential when aggregating; DISTINCT cannot replace it (you cannot COUNT(*) with DISTINCT in the same clause).
- **Query plan inspection:** DISTINCT triggers a "Distinct" or hash dedup operator; GROUP BY shows GroupAggregate or HashAggregate. For large tables, DISTINCT on many columns may spill to disk; GROUP BY with minimal grouped columns avoids this.
- **Window functions alternative:** `ROW_NUMBER() OVER (PARTITION BY col)` can deduplicate while preserving context—useful when DISTINCT loses needed columns.
- **Interview tip:** Always ask "do I need aggregates?" If yes → GROUP BY. If no → DISTINCT. Justify the choice by query plan or cardinality reasoning.
