---
date: 2026-12-14
phase: cloud
topic: Deduplication and compression: optimizing storage
---

# Deduplication and compression: optimizing storage

*Cloud platforms and storage*

## Concept

Deduplication and compression are complementary storage optimization strategies that directly impact your cloud bill and query performance. Deduplication eliminates redundant copies of identical data blocks or records—critical when the same values repeat across millions of rows (e.g., job titles, locations). Compression reduces data size on disk using algorithms like Snappy or gzip, lowering storage costs and I/O time during scans. Together, they can shrink a 100 GB table to 15–20 GB, cutting storage charges and accelerating queries that scan full tables.

Without deduplication, you pay for every duplicate. Without compression, you waste I/O bandwidth reading uncompressed blocks from cloud storage, causing slow queries and runaway egress charges. Modern data warehouses (Snowflake, BigQuery, Redshift) handle compression transparently, but deduplication often requires explicit design—choosing the right grain for fact tables, using surrogate keys for dimensions, and removing true duplicates during ingestion.

## Practice

**Problem:** The `job_postings_fact` table has grown to 500 GB over six months. Analysis shows 40% of rows are exact duplicates (same job_id, title, salary, location, posted date), and job_title_short repeats heavily (only 300 unique values across 50 million rows). Queries filtering on job_title_short scan the full table, costing $0.08 per TB scanned. How do you optimize storage and query cost?

```sql
-- Step 1: Deduplicate by removing exact row duplicates
-- Keep only the most recent posting for each job_id
CREATE TABLE job_postings_deduplicated AS
SELECT DISTINCT ON (job_id)
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location
FROM job_postings_fact
ORDER BY job_id, job_posted_date DESC;

-- Step 2: Create a compressed dimension table for job titles
-- Reduces redundancy; enables faster joins
CREATE TABLE dim_job_titles AS
SELECT
  ROW_NUMBER() OVER (ORDER BY job_title_short) AS job_title_id,
  job_title_short
FROM (SELECT DISTINCT job_title_short FROM job_postings_deduplicated)
ORDER BY job_title_short;

-- Step 3: Rebuild fact table with surrogate key (further compression)
CREATE TABLE job_postings_optimized AS
SELECT
  jp.job_id,
  dt.job_title_id,
  jp.salary_year_avg,
  jp.job_work_from_home,
  jp.job_posted_date,
  jp.job_location
FROM job_postings_deduplicated jp
LEFT JOIN dim_job_titles dt ON jp.job_title_short = dt.job_title_short;

-- Query now scans compressed fact + dimension; storage reduced ~60%
```

## Notes

- **Deduplication vs. compression trade-off:** Deduplication requires extra compute during load; compression is automatic but won't help if rows are genuinely unique. Profile first.
- **Clustering matters:** Sort fact tables by frequently filtered columns (job_location, job_posted_date) so compression algorithms find sequential patterns; query pruning improves dramatically.
- **Surrogate keys and normalization:** Foreign key references to dimension tables compress better than repeating strings; a 4-byte integer ID beats a 50-byte job_title every time across millions of rows.
- **Cloud-specific considerations:** Snowflake auto-compresses with RLE and dictionary encoding; BigQuery charges for logical bytes, not physical storage, so deduplication saves query cost more than storage. Redshift requires explicit sort keys and compression codec selection.
- **Test before full rebuild:** Always run dedup/compression on a sample subset; measure actual file size and query time delta before applying to production—sometimes the overhead isn't worth it for small tables.
