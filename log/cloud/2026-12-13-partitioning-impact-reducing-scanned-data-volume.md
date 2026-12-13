---
date: 2026-12-13
phase: cloud
topic: Partitioning impact: reducing scanned data volume
---

# Partitioning impact: reducing scanned data volume

*Cloud platforms and storage*

## Concept

Partitioning divides a large table into smaller, physically separate chunks based on column values—typically date ranges or categorical keys. Query engines use partition pruning to skip entire segments without scanning them, dramatically reducing I/O costs and execution time. Without partitioning, every query reads the full table regardless of filters; with it, a filtered query touches only relevant partitions.

This matters most for large fact tables queried repeatedly with range or equality filters on the partition key. Cloud storage charges per byte scanned (BigQuery, Redshift Spectrum, Athena), so partitioning directly reduces your bill. It also improves query latency by orders of magnitude—scanning 1% of data instead of 100% is the difference between milliseconds and minutes.

Partitioning breaks down without discipline: if your partition key isn't in WHERE clauses, pruning never happens and you've added complexity for no benefit. Partitions also create maintenance overhead (data skew, partition explosion with high-cardinality keys) and can slow writes if the engine must route every row to the correct partition.

## Practice

**Problem:** Queries filtering `job_postings_fact` by recent dates run slowly and cost too much. A recruiter runs: `SELECT * FROM job_postings_fact WHERE job_posted_date >= '2024-01-01'` multiple times daily. Currently the table is unpartitioned and contains 5 years of history (2 billion rows).

**Solution:**

```sql
-- Partition by job_posted_date (DATE column, partitioned by month or day)
-- BigQuery example:
CREATE TABLE job_postings_fact
PARTITION BY DATE_TRUNC(job_posted_date, MONTH)
AS SELECT * FROM job_postings_fact_staging;

-- Redshift example:
CREATE TABLE job_postings_fact (
  job_id INT,
  job_title_short VARCHAR,
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR
)
DISTSTYLE ALL
SORTKEY (job_posted_date)
INTERLEAVED;

-- Now this query only scans ~8 partitions (8 months) instead of 2B rows:
SELECT * FROM job_postings_fact 
WHERE job_posted_date >= '2024-01-01';
```

## Notes

- **Partition key selection is critical:** choose a column that appears in most WHERE clauses. Date fields are ideal; avoid high-cardinality columns (user_id) unless combined with a time dimension.
- **Partition pruning is automatic:** engines like BigQuery apply it without hints, but you must write filterable queries—`WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)` works; `WHERE YEAR(job_posted_date) = 2024` often doesn't.
- **Connects to clustering:** pairing partitioning (coarse filter, pruning) with clustering (fine filter, within-partition sort) is a one-two punch. Partition by date, cluster by job_location.
- **Monitor partition count and skew:** thousands of tiny partitions slow metadata operations; uneven distribution (all 2024 data in one partition, 2020 sparse across many) defeats the purpose.
- **Revisit for write-heavy workloads:** high-frequency inserts into many partitions can become a bottleneck; balance partitioning benefit against write cost.
