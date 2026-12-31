---
date: 2026-12-31
phase: modelling
topic: Partitioning strategy: partition pruning benefits
---

# Partitioning strategy: partition pruning benefits

*Data modelling and warehousing*

## Concept

Partition pruning is a query optimization technique where the query engine eliminates entire partitions of data before scanning, based on the WHERE clause predicates. If your table is partitioned by `job_posted_date` and you filter for jobs posted in January 2024, the engine skips reading partitions for February, March, and beyond—potentially reducing I/O by 90%+. This matters most in cloud data warehouses (Snowflake, BigQuery, Redshift) where you pay per GB scanned and in analytical queries against large fact tables that filter on time ranges or categorical dimensions.

Without partition pruning, every query scans the entire table regardless of your filters, making queries slow and expensive. Poor partitioning strategy—partitioning on high-cardinality columns like `job_id`, using ineffective partition keys, or failing to align WHERE clauses with partition columns—causes the engine to skip the optimization entirely. The benefit compounds: a 2TB table partitioned monthly becomes twelve 170GB scans instead of one massive scan.

## Practice

**Problem:** A hiring analytics team runs daily reports filtering for recent job postings in specific locations. The table has 500M rows spanning 3 years. Without pruning, every report scans the entire table. Design a query that enables partition pruning on `job_postings_fact` partitioned by `job_posted_date`.

```sql
-- Partition pruning works: engine skips partitions outside Jan-Mar 2024
SELECT 
  job_title_short,
  AVG(salary_year_avg) as avg_salary,
  COUNT(*) as posting_count
FROM job_postings_fact
WHERE job_posted_date >= '2024-01-01'
  AND job_posted_date < '2024-04-01'
  AND job_location LIKE '%New York%'
GROUP BY job_title_short
ORDER BY avg_salary DESC;
```

## Notes

- **Partition column in WHERE clause is mandatory** – if you omit `job_posted_date` or use it only in a JOIN condition, pruning is bypassed; keep the predicate on the partition column explicit and in the main WHERE clause.
- **Avoid functions on partition columns** – `WHERE YEAR(job_posted_date) = 2024` disables pruning; write `WHERE job_posted_date >= '2024-01-01'` instead.
- **Date/time partitioning > cardinality partitioning** – partition by `job_posted_date` (daily/monthly), not `job_location` or `job_id`; temporal columns naturally align with query patterns and retention policies.
- **Connects to:** table lifecycle management (drop old partitions), clustering strategy (secondary filtering after pruning), and cost governance (unused partitions = wasted spend).
- **Revisit:** check your warehouse's partition elimination stats in query plans; some engines require explicit column statistics or partition metadata to prune effectively.
