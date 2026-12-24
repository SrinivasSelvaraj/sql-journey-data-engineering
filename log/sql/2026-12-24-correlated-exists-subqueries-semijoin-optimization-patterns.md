---
date: 2026-12-24
phase: sql
topic: Correlated EXISTS subqueries: semijoin optimization patterns
---

# Correlated EXISTS subqueries: semijoin optimization patterns

*SQL for analytics and engineering*

## Concept

A **correlated EXISTS subquery** references columns from the outer query within its WHERE clause, executing once per outer row to test membership or existence. When optimized as a **semijoin**, the database stops scanning the inner relation after finding the first match, avoiding expensive Cartesian products and duplicate rows that INNER JOIN can produce. This matters for analytics queries filtering on "at least one matching record" conditions—WHERE EXISTS is semantically cleaner and often executes faster than equivalent JOINs when the inner table is large or the match is rare.

The optimization breaks down without semijoin planning when the query optimizer treats EXISTS as a dependent subquery (scanning the inner table per outer row) instead of converting it to an efficient set operation. In interview conditions, understanding *why* EXISTS can outperform JOIN and how to reason about query plans (EXPLAIN) distinguishes confident SQL writing from cargo-cult solutions. Correlated EXISTS also elegantly handles NULL semantics: `EXISTS(SELECT 1 FROM inner WHERE ...)` never returns NULL, whereas `INNER JOIN` requires explicit NULL filtering.

## Practice

**Problem:** Find all job postings with salaries ≥ $100k where at least one posting from the same location was posted in the last 30 days. Return job_id, job_title_short, and salary_year_avg.

```sql
SELECT 
  job_id,
  job_title_short,
  salary_year_avg
FROM job_postings_fact outer_j
WHERE salary_year_avg >= 100000
  AND EXISTS (
    SELECT 1
    FROM job_postings_fact inner_j
    WHERE inner_j.job_location = outer_j.job_location
      AND inner_j.job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
  )
ORDER BY salary_year_avg DESC;
```

**Why EXISTS here:** Avoids joining and deduplicating; stops after finding one recent posting per location. A naive INNER JOIN would require GROUP BY or DISTINCT, adding overhead.

## Notes

- **Avoid `EXISTS (SELECT *)`**: Always use `SELECT 1` or a specific column; it's faster and idiomatic—the actual value is irrelevant.
- **Negation pattern:** `NOT EXISTS` is the semijoin equivalent of an anti-join; use it instead of LEFT JOIN + IS NULL when filtering exclusions.
- **Correlated vs. uncorrelated:** True correlation (outer column in subquery WHERE) enables semijoin optimization; uncorrelated subqueries may still benefit but are semantically different.
- **Plan inspection critical:** Run EXPLAIN/EXPLAIN ANALYZE to confirm the optimizer chose a semijoin strategy (look for Hash Join with filter, or Loop Join with index on inner columns). If it shows nested-loop dependency, the WHERE EXISTS may be slower than a proper JOIN with GROUP BY.
- **Adjacent patterns:** Master LATERAL joins (Postgres), window functions with ROW_NUMBER() for "first occurrence" queries, and anti-joins (NOT EXISTS) as the complementary defensive filter.
