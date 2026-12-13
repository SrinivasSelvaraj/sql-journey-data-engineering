---
date: 2026-12-13
phase: cloud
topic: Columnar storage: compression and selective reads
---

# Columnar storage: compression and selective reads

*Cloud platforms and storage*

## Concept

Columnar storage physically arranges data by column rather than by row, enabling compression algorithms to exploit repetition within each column and allowing queries to read only the columns they need. A job_postings_fact table with 100 columns but a query selecting only job_title_short and salary_year_avg will read just those two columns' data from disk, not all 100. Combined with compression (dictionary encoding for job_title_short, run-length encoding for job_work_from_home), you pay for and transfer far less data.

Row-oriented storage (traditional OLTP databases) works well for operations that touch many columns in few rows—updating a single job posting. Columnar storage dominates analytical queries that touch few columns in many rows—"what is the average salary by job title?" Without columnar + compression, scanning 10 million job postings for one integer column still fetches 10 million complete rows. Cloud bill scales with data scanned, not data returned, so this matters immediately.

The breaking point is query cost and latency. A single full-table scan on row storage might process 50 GB to answer a query; on columnar storage with projection pushdown, the same query processes 2 GB. On cloud platforms (BigQuery, Snowflake, Redshift Spectrum), you are charged per GB scanned, not per row returned. Slow queries and high bills are often symptoms of columnar/compression misalignment.

## Practice

**Problem:** You run this query daily on 50 million job postings and notice the query is slow and your cloud bill is higher than expected.

```sql
SELECT 
  job_title_short,
  AVG(salary_year_avg) as avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY job_title_short;
```

**Solution:** Partition the table by job_posted_date and cluster by job_title_short. Use a columnar format (Parquet, ORC) with appropriate compression. This ensures the WHERE clause prunes partitions (reading only 30 days of data, not all 50M rows) and only job_title_short and salary_year_avg columns are decompressed.

```sql
-- Create a partitioned, clustered, columnar table
CREATE TABLE job_postings_fact
PARTITION BY DATE(job_posted_date)
CLUSTER BY job_title_short
AS
SELECT * FROM source_data;

-- Now the same query scans ~3% of data
-- (30 days / ~1000 days history, 2 columns / 6 columns)
SELECT 
  job_title_short,
  AVG(salary_year_avg) as avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY job_title_short;
```

## Notes

- **Projection pushdown is not free:** some engines apply it automatically; others require explicit column selection. Always SELECT specific columns, not `SELECT *`, even in exploratory queries.
- **Dictionary encoding works best on low-cardinality columns:** job_title_short (maybe 50 unique values) compresses 10:1; job_id (millions unique) may not compress at all. Know your data distributions.
- **Partitioning and compression are orthogonal:** partitioning reduces rows scanned (partition pruning); compression reduces bytes transferred (codec efficiency). Both matter; use both.
- **Monitor "data scanned" metrics, not just query time:** a 10-second query that scans 100 GB costs $0.50 on BigQuery; a 60-second query on 1 GB costs $0.005. Slow ≠ expensive; watch your platform's scan counter.
- **Revisit:** query plan analysis (EXPLAIN), Z-order clustering (alternative to traditional clustering), and cost estimation tools in your platform (BigQuery dry run, Snowflake query profiler).
