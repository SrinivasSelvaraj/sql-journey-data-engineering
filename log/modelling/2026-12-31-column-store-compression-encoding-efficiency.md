---
date: 2026-12-31
phase: modelling
topic: Column store compression: encoding efficiency
---

# Column store compression: encoding efficiency

*Data modelling and warehousing*

## Concept

Column store compression works by encoding repetitive or similar values within a single column, achieving dramatically higher compression ratios than row stores because values of the same type and domain cluster together naturally. In a fact table with millions of rows, a boolean column might compress 100:1 (storing a bitmap), a job title field might compress 50:1 (dictionary encoding), and a date column might compress 20:1 (delta encoding). Without compression, your warehouse bloats, query I/O balloons, and you pay for unnecessary storage and network transfer—especially painful when scanning 500M rows for aggregates that touch only 2–3 columns.

The efficiency depends entirely on **data shape and grain**. High-cardinality columns (unique job IDs, timestamps to millisecond precision) compress poorly; low-cardinality columns (job_work_from_home, job_location grouped to city) compress excellently. Encoding strategy matters: dictionary encoding suits job titles, run-length encoding suits dates sorted by posting batch, and bit-packing suits booleans. Without the right encoding *and* schema design that respects column affinity, you lose the gains—storing 500 distinct job titles as full strings instead of integers wastes both space and CPU cycles during decompression.

## Practice

**Problem:** You're querying `job_postings_fact` to count remote jobs by location across 50M rows. The query runs slow and storage costs are climbing. The table stores `job_work_from_home` as a VARCHAR('true'/'false') instead of BOOLEAN, and `job_location` as full city+state+country strings with 2000+ unique values per region.

**Solution:**

```sql
-- Before (poor compression)
CREATE TABLE job_postings_fact (
  job_id INT,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10, 2),
  job_work_from_home VARCHAR(5),  -- Stores 'true'/'false' as strings
  job_posted_date DATE,
  job_location VARCHAR(255)       -- Full strings, high cardinality
);

-- After (optimized encoding efficiency)
CREATE TABLE job_postings_fact (
  job_id INT,
  job_title_short VARCHAR(100),   -- Dictionary-encoded by column store
  salary_year_avg DECIMAL(10, 2),
  job_work_from_home BOOLEAN,     -- Bit-packed: 100:1 compression
  job_posted_date DATE,           -- Delta-encoded: 20:1 compression
  job_location_id SMALLINT,       -- Foreign key to location dimension
  FOREIGN KEY (job_location_id) REFERENCES job_locations_dim(location_id)
)
WITH (
  compression = 'snappy',
  encoding = 'dictionary'  -- Parquet/Iceberg/Delta default
);

-- Query now scans only 3 compressed columns:
SELECT job_location, COUNT(*) as count
FROM job_postings_fact
WHERE job_work_from_home = true  -- Bitmap scan: microseconds
GROUP BY job_location
ORDER BY count DESC;
```

## Notes

- **Cardinality kills compression:** Storing full job location strings (2000+ values) uses dictionary encoding but loses gains if you have more unique values than can fit in a small integer lookup table; normalize to dimension keys instead.
- **Sort order matters:** Pre-sorting `job_posted_date` before loading enables run-length encoding; random date insertion prevents it—batch loading and clustering significantly boost compression.
- **Encoder choice is implicit:** Parquet/ORC/Iceberg choose encodings automatically; understand what your engine defaults to (dictionary for VARCHAR, delta for DATE, bit-packing for BOOLEAN) so you don't accidentally disable it with poor type choices.
- **Trade-off: query speed vs. encode/decode cost:** Aggressive compression (e.g., frame-of-reference on `salary_year_avg`) reduces I/O but increases CPU during decompression; for OLAP this is usually a win, for OLTP less clear.
- **Adjacent topic:** Partitioning by `job_posted_date` or `job_location_id` complements compression—partition pruning skips whole files before decompression begins, multiplying the benefit.
