---
date: 2026-12-23
phase: sql
topic: Partitioning strategies: range, list, hash for large tables
---

# Partitioning strategies: range, list, hash for large tables

*SQL for analytics and engineering*

## Concept

Partitioning divides a large table into smaller, physically separate segments based on a column value, allowing the query engine to prune irrelevant segments before scanning. The three main strategies are **range** (time periods, salary bands), **list** (discrete values like country codes), and **hash** (even distribution via modulo function). Without partitioning, a query filtering on `job_posted_date = '2024-01-15'` must scan 500M rows; with daily range partitions, it scans only ~2M rows in one partition, reducing I/O, memory pressure, and query latency dramatically.

Partitioning matters most when tables exceed ~10–50GB, queries consistently filter on the partition key, and you can tolerate the operational complexity of maintenance. It breaks down when: partition keys are chosen poorly (uneven distribution, rarely filtered), partitions become too granular (thousands of tiny files), or the query optimizer cannot prune partitions efficiently (dynamic predicates, function wrapping the partition column).

Performance gains come from partition elimination and improved cache locality, but over-partitioning creates metadata overhead and slower writes. The sweet spot is usually 100–1000 partitions per table, sized so each holds 100MB–10GB of data.

## Practice

**Problem:** You have a `job_postings_fact` table with 300M rows spanning 2020–2024. Queries frequently filter by `job_posted_date` and `job_location`. Design a partitioning strategy and write a query that efficiently retrieves all data engineer postings from 2024-01-01 onward in the US, ensuring the query plan can prune unnecessary partitions.

```sql
-- Assume table is range-partitioned by job_posted_date (monthly)
-- and list-partitioned by job_location (US, EU, APAC, etc.)

-- Query that enables partition pruning:
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_posted_date
FROM job_postings_fact
WHERE job_posted_date >= '2024-01-01'
  AND job_location = 'US'
  AND job_title_short = 'Data Engineer'
ORDER BY job_posted_date DESC;

-- Expected plan: scan only 12 monthly partitions (Jan–Dec 2024) 
-- intersected with the US location partition, ~25–30M rows instead of 300M.
```

## Notes

- **Partition key selection is critical:** choose a column that filters queries naturally (dates, regions, tenant IDs), not one rarely used in WHERE clauses. Composite partitioning (range + list) is powerful but adds complexity.
- **Avoid skewed distributions:** hash partitioning can backfire if the hash key has natural clustering (e.g., hashing by ZIP code creates uneven buckets); prefer range on evenly distributed numerical or temporal columns.
- **Partition elimination requires explicit, non-wrapped predicates:** `WHERE job_posted_date >= '2024-01-01'` works; `WHERE YEAR(job_posted_date) = 2024` often does not because the optimizer cannot prune until evaluating the function.
- **Maintenance overhead:** partitions require regular archival, cleanup, and schema evolution; automate via cron jobs or partition management tools to avoid orphaned data or query failures.
- **Adjacent topics:** table statistics and ANALYZE, clustered indexes, columnar storage (Parquet, ORC), and query plan analysis (EXPLAIN) all interact with partitioning strategy; understand them together for end-to-end performance reasoning.
