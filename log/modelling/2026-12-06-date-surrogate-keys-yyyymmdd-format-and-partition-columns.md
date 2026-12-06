---
date: 2026-12-06
phase: modelling
topic: Date surrogate keys: YYYYMMDD format and partition columns
---

# Date surrogate keys: YYYYMMDD format and partition columns

*Data modelling and warehousing*

## Concept

A date surrogate key is an integer in YYYYMMDD format (e.g., 20240315 for March 15, 2024) that serves as a denormalized primary key or partition column instead of relying on DATE or TIMESTAMP types. This format is both human-readable and sortable as a number, making it ideal for fact tables and partition schemes in data warehouses.

Date surrogate keys matter most when you need fast, partition-pruning queries and want analysts to self-serve without ambiguity about time granularity. Without them, queries often require DATE casting, implicit type conversions, or separate dimension tables—adding latency and cognitive overhead. Partitioning by YYYYMMDD integers also allows storage engines (Parquet, Delta Lake) to skip entire file groups, dramatically reducing scan time on multi-year datasets.

The key breaks down when you treat it as a true date (e.g., trying arithmetic or timezone logic on the integer directly) or when you fail to document the partition column, leaving teammates unsure whether 20240315 means UTC, local time, or event time. Without explicit documentation in your schema metadata, the warehouse becomes a liability rather than a time-saver.

## Practice

**Problem:** Analysts frequently query job postings by month but are confused whether `job_posted_date` is in UTC or the posting company's timezone, and slow queries suggest no partitioning strategy exists.

```sql
-- Refactored schema with date surrogate key and partition column
CREATE TABLE job_postings_fact (
  job_id INT,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10, 2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,  -- Keep original for dimension joins
  job_posted_date_key INT,  -- YYYYMMDD format: 20240315
  job_location VARCHAR(100),
  created_at TIMESTAMP
)
PARTITIONED BY (job_posted_date_key)
;

-- Insert example with both columns populated
INSERT INTO job_postings_fact
VALUES (
  101,
  'Data Engineer',
  120000,
  TRUE,
  CAST('2024-03-15' AS DATE),
  20240315,  -- Surrogate key derived from job_posted_date
  'Remote'
);

-- Self-serve query: partition pruning happens automatically
SELECT job_title_short, salary_year_avg, COUNT(*) cnt
FROM job_postings_fact
WHERE job_posted_date_key BETWEEN 20240101 AND 20240331
GROUP BY job_title_short, salary_year_avg
;
```

## Notes

- **Derivation clarity:** Always generate the surrogate key from a canonical timestamp (UTC preferred), then document the timezone rule in your data dictionary so there is no ambiguity downstream.
- **Redundancy is intentional:** Keeping both `job_posted_date` (DATE) and `job_posted_date_key` (INT) is not denormalization—it's intentional redundancy that serves partitioning and query readability.
- **Partition column naming:** Use suffixes like `_key` or `_partition` to distinguish surrogate keys from business keys; avoid bare `date` columns that invite confusion.
- **Adjacent pattern—SCD Type 2 tables:** When combining surrogate keys with Slowly Changing Dimensions, ensure your effective_date and end_date also have YYYYMMDD keys for consistent join logic.
- **Testing and documentation:** Unit test the generation logic (leap years, month-end edge cases) and maintain a schema doc stating "job_posted_date_key is YYYYMMDD in UTC, used for partition pruning; queries on this column will scan only relevant partitions."
