---
date: 2026-12-12
phase: cloud
topic: Compression ratios: calculating storage savings
---

# Compression ratios: calculating storage savings

*Cloud platforms and storage*

## Concept

Compression ratio measures how much storage space is saved by applying compression to data at rest. It's calculated as `(Original Size / Compressed Size)`, so a ratio of 4:1 means data occupies one-quarter of its original footprint. In cloud platforms like Snowflake, BigQuery, or Redshift, you pay per GB stored and sometimes per GB scanned, making compression directly tied to cost. Without compression, wide tables with repetitive values (dates, booleans, categorical columns) waste storage and inflate query costs; with it, the same data fits in fewer storage blocks, reducing I/O and speeding up queries.

Different compression algorithms (Snappy, ZSTD, Gzip) offer trade-offs between speed and ratio. Columnar storage formats (Parquet, ORC) compress extremely well because like values are adjacent, achieving 10:1 or higher ratios on typical analytics tables. Row-oriented storage and uncompressed plain text typically achieve 2:1–3:1 at best.

## Practice

**Problem:** Your `job_postings_fact` table has 50 million rows and is stored uncompressed as CSV, consuming 85 GB. Your cloud bill charges $0.023 per GB-month for storage. After converting to Parquet with ZSTD compression, the same data occupies 12 GB. Calculate the monthly storage savings and compression ratio.

```sql
-- Calculate compression ratio and cost savings
WITH sizes AS (
  SELECT
    85 AS original_size_gb,
    12 AS compressed_size_gb,
    0.023 AS cost_per_gb_month
)
SELECT
  ROUND(original_size_gb / compressed_size_gb, 2) AS compression_ratio,
  original_size_gb - compressed_size_gb AS storage_saved_gb,
  ROUND((original_size_gb - compressed_size_gb) * cost_per_gb_month, 2) AS monthly_savings_usd,
  ROUND(100 * (original_size_gb - compressed_size_gb) / original_size_gb, 1) AS percent_reduction
FROM sizes;

-- compression_ratio: 7.08
-- storage_saved_gb: 73
-- monthly_savings_usd: 1.68
-- percent_reduction: 85.9%
```

## Notes

- **Mistake: assuming all columns compress equally.** Boolean and DATE columns in `job_postings_fact` compress extremely well (10:1+); VARCHAR salary_year_avg varies widely. Profile before and after.
- **Columnar > row-oriented.** Parquet/ORC automatically achieve better ratios than CSV or JSON on the same data because repeated values cluster together.
- **Compression vs. query speed.** Lower compression ratio sometimes means slower queries if CPU spend on decompression outweighs I/O savings; monitor actual query times, not just storage.
- **Adjacent: partition pruning and clustering.** Compression reduces storage, but partitioning by `job_posted_date` and clustering by `job_location` lets the engine skip entire blocks without decompressing them.
- **Revisit: cost modeling.** Factor in scan costs, not just storage. A table scanned daily with 2:1 compression may save less than one with 8:1 compression scanned weekly—calculate true cost-per-query.
