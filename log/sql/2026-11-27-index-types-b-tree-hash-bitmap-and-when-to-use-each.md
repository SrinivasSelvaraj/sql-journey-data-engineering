---
date: 2026-11-27
phase: sql
topic: Index types: B-tree, hash, bitmap and when to use each
---

# Index types: B-tree, hash, bitmap and when to use each

*SQL for analytics and engineering*

## Concept

An **index** is a data structure that enables the database to find rows without scanning the entire table. The choice of index type directly affects query performance, storage overhead, and write speed. The three main types serve different access patterns: **B-tree** indexes (the default) organize data hierarchically and work well for range queries and sorting; **hash** indexes provide O(1) lookup for exact equality but cannot handle ranges or NULL values; **bitmap** indexes compress data by storing columns as bit arrays and excel when cardinality is low (many repeated values, like gender or status flags).

Without the right index, the query planner falls back to full table scans, turning a millisecond query into seconds or minutes on large tables. A B-tree on a foreign key column can reduce a join from table scan + hash join to index nested loop. A bitmap index on a low-cardinality column in a WHERE clause can reduce memory usage and speed filtering by orders of magnitude. Conversely, over-indexing increases insert/update latency and wastes storage, so index selection requires understanding both query patterns and data characteristics.

The cardinality (distinct value count) of a column is the primary signal: B-tree works everywhere and is the safe default; hash is only for exact-match workloads on high-cardinality columns; bitmap shines when cardinality is <1% of row count (e.g., 10 distinct values across 1M rows). Index selectivity—the fraction of rows returned—matters too: an index on a column with 95% TRUE values helps little in a WHERE clause.

## Practice

**Problem:** You are querying a `job_postings_fact` table with 500K rows. The analytics team runs this query 100+ times daily to find remote data engineering roles posted in the last 30 days with salary data. Currently it takes 8 seconds. Recommend and implement indexing.

```sql
-- Original slow query
SELECT job_id, job_title_short, salary_year_avg, job_posted_date
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND job_title_short = 'Data Engineer'
  AND job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
  AND salary_year_avg IS NOT NULL
ORDER BY salary_year_avg DESC;

-- Solution: Create a B-tree composite index on the most selective columns
-- B-tree chosen because: range query on date, equality on title, and we sort by salary
CREATE INDEX idx_job_remote_eng_recent 
ON job_postings_fact(job_work_from_home, job_title_short, job_posted_date, salary_year_avg)
WHERE salary_year_avg IS NOT NULL;

-- Alternative: If job_work_from_home has only 2 values (high redundancy), 
-- use a bitmap index for fast filtering
CREATE BITMAP INDEX idx_job_remote_bitmap 
ON job_postings_fact(job_work_from_home);

-- If querying by exact job_location frequently and location has 500+ distinct values,
-- hash index is overkill; stick with B-tree. But if matching exact location only:
CREATE INDEX idx_job_location_btree 
ON job_postings_fact(job_location);
```

## Notes

- **Column order in composite B-tree matters**: put equality filters first (job_work_from_home, job_title_short), then range columns (job_posted_date), then sort columns (salary_year_avg). This allows the index to eliminate entire branches.
- **Bitmap indexes are rare in row-oriented databases** (PostgreSQL, MySQL, SQL Server); they're standard in data warehouses (Oracle, Greenplum). Check your engine first.
- **Hash indexes don't support NULL**, range queries, or ORDER BY—they only answer "does this exact value exist?" Avoid unless you have a specific single-equality-match workload.
- **Partial indexes** (the WHERE clause in the first example) reduce size and speed up writes by excluding rows that never match your filter.
- **Index selectivity vs. write cost trade-off**: every index you add slows INSERT, UPDATE, DELETE. Measure query frequency and table mutation rate; don't index every WHERE clause used once.
