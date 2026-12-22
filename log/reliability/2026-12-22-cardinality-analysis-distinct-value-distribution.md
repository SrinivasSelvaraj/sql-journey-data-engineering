---
date: 2026-12-22
phase: reliability
topic: Cardinality analysis: distinct value distribution
---

# Cardinality analysis: distinct value distribution

*Quality, reliability and the professional layer*

## Concept

Cardinality analysis is the systematic examination of how many distinct values exist in each column of your dataset, and how those values distribute. High cardinality columns (many unique values) behave differently than low cardinality ones (few unique values) in storage, indexing, filtering, and aggregation. Without understanding cardinality, you'll make poor decisions about partitioning strategies, indexing, and data model design—and you won't catch data quality issues that reveal themselves only through the lens of "this column should have ~500 distinct values, why do we have 50,000?"

Cardinality matters most when you're moving from building pipelines that work to owning pipelines that *scale reliably*. A job_postings table with 10M rows and a location column looks fine until you realize it has 2.1M distinct values when it should have ~400—a signal that location strings aren't normalized, that you're capturing noise, and that your downstream aggregations are silently wrong. High-cardinality columns also become expensive targets for joins and GROUP BY operations, and they reveal whether your data is leaking PII or secrets.

The professional layer difference: novices trust their schema definition and assume data matches it. People who own systems regularly profile cardinality, set cardinality thresholds as quality gates, and treat unexpected cardinality distributions as data integrity failures that stop the pipeline.

## Practice

**Problem:** You inherit a job_postings_fact table. Before claiming it's reliable, you need to verify that cardinality aligns with reality. `job_work_from_home` should be binary, `job_location` should cluster around ~400–600 cities, and `job_title_short` should represent a controlled vocabulary of ~15–25 roles. You suspect data quality issues but don't know where to look.

```sql
SELECT
  'job_work_from_home' AS column_name,
  COUNT(DISTINCT job_work_from_home) AS distinct_count,
  COUNT(*) AS total_rows,
  ROUND(100.0 * COUNT(DISTINCT job_work_from_home) / COUNT(*), 2) AS cardinality_pct,
  COUNT(CASE WHEN job_work_from_home IS NULL THEN 1 END) AS null_count
FROM job_postings_fact
UNION ALL
SELECT
  'job_location',
  COUNT(DISTINCT job_location),
  COUNT(*),
  ROUND(100.0 * COUNT(DISTINCT job_location) / COUNT(*), 2),
  COUNT(CASE WHEN job_location IS NULL THEN 1 END)
FROM job_postings_fact
UNION ALL
SELECT
  'job_title_short',
  COUNT(DISTINCT job_title_short),
  COUNT(*),
  ROUND(100.0 * COUNT(DISTINCT job_title_short) / COUNT(*), 2),
  COUNT(CASE WHEN job_title_short IS NULL THEN 1 END)
FROM job_postings_fact;
```

This reveals your baseline. Then run a frequency distribution on outliers (`SELECT job_location, COUNT(*) FROM job_postings_fact GROUP BY job_location ORDER BY COUNT(*) DESC LIMIT 20`) to spot data entry errors, encoding issues, or missing normalization.

## Notes

- **Cardinality creep is insidious.** A location column that starts clean drifts as more data sources feed in—"New York" vs "New York, NY" vs "NYC" vs "new york". Set up a monitoring query in your quality suite, not just a one-time audit.
- **Low cardinality = partition candidate.** Columns like `job_work_from_home` are excellent partition keys because the number of partitions stays bounded. High cardinality columns (like job_id as a partition key) fragment your data and kill query performance.
- **Cardinality analysis connects to normalization and referential integrity.** If job_title_short has 400 distinct values when it should have 20, ask whether it should be a foreign key to a dimension table instead of a denormalized column.
- **Watch for the timestamp gotcha.** A column you think is low cardinality (`job_posted_date`) might actually be high cardinality if it's stored with time components (`job_posted_datetime`), giving you one distinct value per record. Profile granularity, not just distinctness.
- **Document cardinality thresholds as SLAs.** Add assertions to your dbt tests or Great Expectations suites: `assert distinct_count(job_location) BETWEEN 350 AND 650`. This is the difference between noticing a problem after it corrupts downstream reports and stopping it at ingestion.
