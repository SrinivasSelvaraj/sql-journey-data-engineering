---
date: 2026-12-05
phase: modelling
topic: Clustering: co-locating related data for scan efficiency
---

# Clustering: co-locating related data for scan efficiency

*Data modelling and warehousing*

## Concept

Clustering co-locates rows with similar values in a column (or columns) on disk, so queries scanning a range of values read fewer blocks. When you filter on `job_location = 'New York'`, the database retrieves contiguous blocks instead of scattered pages across the table, reducing I/O dramatically. This matters most for fact tables with high cardinality filtering (location, date ranges, job category) and large scans that don't use indexes.

Without clustering, a query filtering 100,000 postings by location might read the entire table's 500,000 rows. With clustering on `job_location`, it reads only the blocks containing New York postings. This is especially critical in cloud warehouses (Snowflark, BigQuery) where I/O cost directly impacts compute spend.

Clustering breaks down when: (1) you cluster on too many columns (diminishing returns, maintenance overhead), (2) you cluster on low-cardinality columns (little benefit), or (3) you cluster on columns that don't match your query patterns. Reclustering also has a cost—it's not free maintenance.

## Practice

**Problem:** You're running daily queries filtering job postings by location and date range to feed dashboards. Queries on historical data (2+ years old) are slow and expensive. You need to identify the top 10 locations by average salary for postings from Q1 2023.

```sql
-- Without clustering: scans entire job_postings_fact table
SELECT 
  job_location,
  COUNT(*) as posting_count,
  ROUND(AVG(salary_year_avg), 2) as avg_salary
FROM job_postings_fact
WHERE job_posted_date >= '2023-01-01' 
  AND job_posted_date < '2023-04-01'
GROUP BY job_location
ORDER BY avg_salary DESC
LIMIT 10;

-- Solution: cluster on job_posted_date, then job_location
-- (BigQuery example)
ALTER TABLE job_postings_fact
CLUSTER BY job_posted_date, job_location;

-- Now the same query reads only Q1 2023 blocks, then within those, 
-- location-grouped blocks—order of magnitude faster.
```

## Notes

- **Cluster key order matters**: put high-selectivity filters first (date ranges narrow fast), then lower-cardinality columns. Wrong order wastes clustering benefits.
- **Don't over-cluster**: 2–4 columns is typical; beyond that, maintenance costs exceed scan savings. Profile your queries first.
- **Clustering vs. partitioning**: partitioning (splitting tables by date/region) is for logical separation and pruning entire partitions; clustering is for block-level I/O within a partition. Use both on large fact tables.
- **Reclustering overhead**: cloud warehouses auto-recluster over time as data changes, but this burns compute credits. Monitor and tune cluster decay.
- **Connect to indexing**: clustering is a table-level hint; indexes are column-level. For OLAP warehouses, clustering often replaces indexes; for OLTP, you need both.
