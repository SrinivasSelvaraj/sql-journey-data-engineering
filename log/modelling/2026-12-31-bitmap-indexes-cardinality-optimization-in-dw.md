---
date: 2026-12-31
phase: modelling
topic: Bitmap indexes: cardinality optimization in DW
---

# Bitmap indexes: cardinality optimization in DW

*Data modelling and warehousing*

## Concept

A bitmap index is a space-efficient index structure where each distinct value in a column gets a bitmap (a bitstring) indicating which rows contain that value. Each bit position corresponds to a row; a 1 means the value is present, a 0 means it isn't. Bitmap indexes excel in data warehousing when column cardinality is **low to moderate** (typically <1000 distinct values)—think boolean flags, job categories, or status codes. Without them, queries filtering on multiple low-cardinality columns must scan large fact tables or maintain bulky B-tree indexes for every combination.

Bitmap indexes become critical when you need fast AND/OR/NOT operations across dimensions. A query like "find all remote jobs in the finance sector posted this quarter" can intersect three bitmaps in nanoseconds rather than scanning millions of rows. They break down with high-cardinality columns (e.g., user IDs, timestamps at second-precision) because the bitmap becomes as large or larger than the data itself, defeating the compression benefit.

Proper cardinality modeling—placing low-cardinality attributes in dimensions and reserving bitmap indexing for them—is part of schema design discipline. This separates the job of "is this row relevant?" (bitmap filter) from "what are the numerical details?" (fact table scan), making query optimization predictable and schema documentation self-evident.

## Practice

**Problem:** Your `job_postings_fact` table has 50 million rows. Users frequently filter by `job_work_from_home` and `job_title_short`. The boolean column has 2 distinct values; job titles have ~300 distinct values. Full table scans are too slow. How would you optimize?

```sql
-- Create bitmap indexes on low-cardinality columns
CREATE BITMAP INDEX idx_job_posting_remote 
  ON job_postings_fact(job_work_from_home);

CREATE BITMAP INDEX idx_job_posting_title_short 
  ON job_postings_fact(job_title_short);

-- Query now uses bitmap intersection instead of full scan
SELECT job_id, job_title_short, salary_year_avg
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND job_title_short = 'Data Engineer'
  AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days';
```

The optimizer intersects the two bitmaps (remote=TRUE AND title='Data Engineer') to get a candidate row set, then applies the date filter. Result: orders of magnitude faster than scanning 50M rows.

## Notes

- **Cardinality estimation is essential:** Bitmap indexes only pay off when distinct values are <1–2% of row count. Test before committing; high-cardinality columns should stay as B-tree or unindexed.
- **Bitmap indexes require denormalization:** Store job_title_short in the fact table rather than joining through a dimension if you want bitmap efficiency; normalization adds I/O.
- **Maintenance cost matters:** Every INSERT/UPDATE/DELETE on the fact table must recompute bitmaps. OLTP workloads suffer; data warehouses (batch loads, read-heavy queries) thrive.
- **Intersect with star schema design:** Bitmap indexing validates the choice to include low-cardinality attributes as fact-table columns or as quick dimension lookups, reinforcing the boundary between measures and descriptors.
- **Monitor compression ratios:** Some databases (Oracle, Vertica) auto-compress bitmaps. Without compression, a 100M-row table with 50 distinct values can still consume significant space; verify actual index size post-creation.
