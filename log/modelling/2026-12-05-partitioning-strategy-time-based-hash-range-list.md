---
date: 2026-12-05
phase: modelling
topic: Partitioning strategy: time-based, hash, range, list
---

# Partitioning strategy: time-based, hash, range, list

*Data modelling and warehousing*

## Concept

Partitioning divides large tables into smaller, independently managed pieces based on a column value, dramatically reducing query execution time and storage overhead. Without partitioning, a query scanning billions of job posting records must touch every block; with time-based partitioning by `job_posted_date`, the engine skips entire months or years irrelevant to your filter. The four strategies target different access patterns: **time-based** suits temporal data (logs, events, time series), **range** handles numeric distributions (salary bands, user IDs), **list** isolates specific categories (regions, job levels), and **hash** spreads data evenly when no natural grouping exists.

Partitioning matters most when tables grow beyond your buffer pool, queries routinely filter on partition keys, and maintenance tasks (backups, purges) need to operate on subsets. Without it, you either run full scans that timeout, pay for scanning data you don't need, or manage ad-hoc index bloat. It becomes critical in warehouses where you're appending millions of records daily—partitioning lets you drop old partitions without touching current data.

## Practice

**Problem:** Your `job_postings_fact` table grows by 2M rows monthly. Analytics queries almost always filter by `job_posted_date` (last 90 days) or `job_location` (specific country). Full table scans now take 45 seconds. Design a partitioning strategy that accelerates the most common queries and simplifies retention.

```sql
-- Time-based partitioning (primary): monthly partitions on job_posted_date
CREATE TABLE job_postings_fact (
    job_id INT,
    job_title_short VARCHAR(50),
    salary_year_avg INT,
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR(100)
)
PARTITION BY RANGE (YEAR(job_posted_date) * 100 + MONTH(job_posted_date))
(
    PARTITION p_202401 VALUES LESS THAN (202402),
    PARTITION p_202402 VALUES LESS THAN (202403),
    PARTITION p_202403 VALUES LESS THAN (202404),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- Query now prunes to Jan 2024 partition only
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
WHERE job_posted_date >= '2024-01-01' 
  AND job_posted_date < '2024-02-01'
GROUP BY job_title_short;

-- For secondary location-based queries, consider a subpartition (if engine supports):
-- Partition by RANGE(job_posted_date) SUBPARTITION BY LIST(job_location)
-- This enables both temporal purge and location-based isolation.
```

## Notes

- **Time-based is overused**: Not every table needs monthly partitions. Only use if queries consistently filter recent data or if you're purging old records; otherwise you add maintenance overhead without benefit.
- **Partition key must be in WHERE clauses**: If your queries never filter on `job_posted_date`, time-based partitioning wastes effort. Verify actual query patterns before committing.
- **Avoid too many partitions**: Creating one per day across 10 years = 3,650 partitions; most engines degrade with >1,000. Coarsen to quarters or use subpartitioning for multi-dimensional splits.
- **Interacts with indexing**: Partitioning doesn't eliminate indexes; use local indexes per partition or global indexes spanning all partitions, depending on your engine's capability and query shape.
- **Retention and archival**: Partitioning's killer feature is dropping entire partitions (e.g., `ALTER TABLE DROP PARTITION p_202301`) without row-by-row deletes, cutting retention operations from hours to seconds.
