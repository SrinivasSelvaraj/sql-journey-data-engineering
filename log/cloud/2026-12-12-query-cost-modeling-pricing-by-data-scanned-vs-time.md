---
date: 2026-12-12
phase: cloud
topic: Query cost modeling: pricing by data scanned vs time
---

# Query cost modeling: pricing by data scanned vs time

*Cloud platforms and storage*

## Concept

Query cost modeling separates two orthogonal concerns: **data scanned** (what you pay) and **execution time** (what you experience). Cloud data warehouses like BigQuery, Snowflake, and Redshift charge primarily by bytes scanned, not seconds executed. A query scanning 100 GB takes the same cost whether it finishes in 5 seconds or 50 seconds—but the slow one signals inefficiency that often points to wasted scans elsewhere. Without this mental model, you optimize for speed (add parallelism, increase cluster size) when you should optimize for scope (prune columns, filter rows early). Cost grows linearly with data touched; speed improvements are logarithmic and expensive.

## Practice

**Problem:** You're queried to find the top 3 job titles by average salary for remote jobs posted in 2024. Your first attempt scans the entire job_postings_fact table and applies filters in the WHERE clause. Write a cost-optimized version that reduces bytes scanned.

```sql
-- Expensive: scans all columns, all rows, then filters
SELECT job_title_short, AVG(salary_year_avg) AS avg_salary, COUNT(*) AS count
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND EXTRACT(YEAR FROM job_posted_date) = 2024
  AND salary_year_avg IS NOT NULL
GROUP BY job_title_short
ORDER BY avg_salary DESC
LIMIT 3;

-- Optimized: selects only needed columns, pushes filters early
SELECT job_title_short, AVG(salary_year_avg) AS avg_salary, COUNT(*) AS count
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND job_posted_date >= '2024-01-01'
  AND job_posted_date < '2025-01-01'
  AND salary_year_avg IS NOT NULL
GROUP BY job_title_short
ORDER BY avg_salary DESC
LIMIT 3;
```

**Key differences:** Use date range literals (not EXTRACT) for partition pruning; include only columns needed; push NULL checks into WHERE so engines skip nulls before aggregation.

## Notes

- **Partition pruning is invisible but critical.** If job_posted_date is partitioned, a BETWEEN filter on that column can skip entire blocks of storage before scanning; EXTRACT(YEAR FROM ...) prevents this. Always use literal ranges on partitioned columns.
- **Column projection happens before filtering in cost, not execution.** BigQuery charges for bytes *scanned*, not bytes *returned*. SELECT * on a 1 TB table costs the same even if you filter to 1 row—use explicit column lists always.
- **Clustering vs. partitioning trade-off.** Partitioning (date, region) is free to prune; clustering (job_title_short) speeds filtered scans but doesn't reduce cost. Use both when query patterns are known.
- **Time and cost diverge at scale.* A query that runs in 2 seconds scanning 1 GB costs $0.005; one that runs in 10 seconds scanning 100 GB costs $0.50. Slow ≠ expensive, but expensive usually means scan-heavy.
- **Adjacent:** Data warehouse architecture (star schema, fact/dimension tables); slot-based pricing (Snowflake, BigQuery flex slots) which inverts the model; query explainability and execution plans—read them to find unexpected scans.
