---
date: 2027-01-01
phase: modelling
topic: Data profiling: cardinality, nullity, pattern detection
---

# Data profiling: cardinality, nullity, pattern detection

*Data modelling and warehousing*

## Concept

Data profiling is the systematic inspection of data structure, content, and quality *before* design decisions lock in. Cardinality (distinct value counts), nullity (missing data patterns), and pattern detection (formats, ranges, distributions) answer the questions that make schemas self-documenting: "Is this column a key?" "Can it be NULL?" "Should it be categorical or continuous?" Without profiling, you inherit silent data quality issues—a salary column stored as text, a location field 40% empty, a job_id that repeats—that users discover only after writing broken queries.

Cardinality reveals grain and uniqueness. High cardinality (many distinct values) often signals a dimension or detail attribute; low cardinality suggests a flag or status. Nullity exposes incomplete coverage; 95% nulls in a column means it's rarely populated and should either be dropped, moved to a separate sparse table, or flagged as optional in documentation. Pattern detection—regex matches, value ranges, date formats—catches data type mismatches and encoding inconsistencies that cause joins to fail silently or aggregations to exclude rows.

The payoff is a schema where column semantics are obvious: `job_work_from_home` is boolean, not a text field with values "yes"/"no"/"NULL"; `salary_year_avg` has documented ranges and null handling; `job_location` cardinality tells you whether to normalize it as a foreign key. This shrinks onboarding time and reduces "what does this column actually mean?" Slack messages.

## Practice

**Problem:** You inherit the `job_postings_fact` table and need to design a warehouse schema. Before normalizing, you must answer: Is `job_title_short` suitable as a grouping dimension, or too sparse? Can `salary_year_avg` be reliably aggregated? Should `job_location` be a separate dimension table? Write a profiling query to surface cardinality, nullity, and basic patterns for all columns.

```sql
SELECT
  'job_id' AS column_name,
  COUNT(*) AS row_count,
  COUNT(DISTINCT job_id) AS distinct_count,
  ROUND(100.0 * COUNT(DISTINCT job_id) / COUNT(*), 2) AS cardinality_pct,
  COUNT(*) - COUNT(job_id) AS null_count,
  ROUND(100.0 * (COUNT(*) - COUNT(job_id)) / COUNT(*), 2) AS null_pct,
  MIN(CAST(job_id AS TEXT)) AS min_val,
  MAX(CAST(job_id AS TEXT)) AS max_val
FROM job_postings_fact
UNION ALL
SELECT
  'job_title_short',
  COUNT(*),
  COUNT(DISTINCT job_title_short),
  ROUND(100.0 * COUNT(DISTINCT job_title_short) / COUNT(*), 2),
  COUNT(*) - COUNT(job_title_short),
  ROUND(100.0 * (COUNT(*) - COUNT(job_title_short)) / COUNT(*), 2),
  MIN(job_title_short),
  MAX(job_title_short)
FROM job_postings_fact
UNION ALL
SELECT
  'salary_year_avg',
  COUNT(*),
  COUNT(DISTINCT salary_year_avg),
  ROUND(100.0 * COUNT(DISTINCT salary_year_avg) / COUNT(*), 2),
  COUNT(*) - COUNT(salary_year_avg),
  ROUND(100.0 * (COUNT(*) - COUNT(salary_year_avg)) / COUNT(*), 2),
  CAST(MIN(salary_year_avg) AS TEXT),
  CAST(MAX(salary_year_avg) AS TEXT)
FROM job_postings_fact
UNION ALL
SELECT
  'job_work_from_home',
  COUNT(*),
  COUNT(DISTINCT job_work_from_home),
  ROUND(100.0 * COUNT(DISTINCT job_work_from_home) / COUNT(*), 2),
  COUNT(*) - COUNT(job_work_from_home),
  ROUND(100.0 * (COUNT(*) - COUNT(job_work_from_home)) / COUNT(*), 2),
  CAST(MIN(job_work_from_home) AS TEXT),
  CAST(MAX(job_work_from_home) AS TEXT)
FROM job_postings_fact
UNION ALL
SELECT
  'job_location',
  COUNT(*),
  COUNT(DISTINCT job_location),
  ROUND(100.0 * COUNT(DISTINCT job_location) / COUNT(*), 2),
  COUNT(*) - COUNT(job_location),
  ROUND(100.0 * (COUNT(*) - COUNT(job_location)) / COUNT(*), 2),
  MIN(job_location),
  MAX(job_location)
FROM job_postings_fact;
```

## Notes

- **Cardinality trap:** Don't assume high cardinality = dimensionable. `job_id` at 100% cardinality (unique)
