---
date: 2026-12-05
phase: modelling
topic: Wide table design: pre-joining for OLAP performance
---

# Wide table design: pre-joining for OLAP performance

*Data modelling and warehousing*

## Concept

A wide table in OLAP denormalizes dimension data into a single fact table, eliminating the need for joins across multiple tables during query time. Instead of maintaining separate `jobs`, `locations`, and `companies` dimensions and joining them on-demand, you embed location name, company industry, job category, and other attributes directly into the fact table. This trades storage space for query simplicity and speed—critical when analysts run ad-hoc queries and you want them to self-serve without requesting transformed views.

This matters most when your query patterns are read-heavy, analytical, and unpredictable. OLAP systems prioritize query latency and analyst autonomy over storage efficiency. Without denormalization, every question about "jobs by location and salary range" requires a three-way join; with it, the query is a single table scan with no join penalty. The downside is update complexity: if a job title classification changes, you must refresh the entire table rather than updating a single dimension record.

It breaks when teams try to maintain wide tables as if they were normalized schemas—keeping them too narrow out of reflex, fragmenting logic across multiple tables, or failing to document derived columns. It also breaks when upstream changes (like adding a new job category) require schema migration rather than dimension table updates.

## Practice

**Problem:** Analysts frequently query average salary by location and remote work status. Currently they must join `job_postings` to `job_locations` to filter and group. Query performance degrades as data grows.

**Solution:** Pre-join location attributes into the fact table:

```sql
-- Transform step (run daily/weekly)
CREATE TABLE job_postings_fact AS
SELECT
  jp.job_id,
  jp.job_title_short,
  jp.salary_year_avg,
  jp.job_work_from_home,
  jp.job_posted_date,
  jl.location_name,
  jl.location_region,
  jl.location_country,
  jc.company_name,
  jc.company_industry
FROM job_postings jp
LEFT JOIN job_locations jl ON jp.location_id = jl.location_id
LEFT JOIN job_companies jc ON jp.company_id = jc.company_id;

-- Analyst query (now simple, no joins)
SELECT
  location_region,
  job_work_from_home,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE, INTERVAL 90 DAY)
GROUP BY location_region, job_work_from_home
ORDER BY avg_salary DESC;
```

## Notes

- **Incremental updates are hard:** Use a full refresh strategy (nightly/weekly) rather than incremental inserts, unless you version your fact records with surrogate keys and slowly-changing-dimension logic.

- **Document everything:** Add a `_source` or `_last_updated` column and maintain a data dictionary explaining which columns come from which upstream table and any transformations applied. This prevents "where did this number come from?" conversations.

- **Distinguish fact vs. dimension attributes:** Only denormalize low-cardinality, slowly-changing dimensions (location, category). Never embed high-cardinality detail (transaction IDs, user behavior logs) into a wide fact table or you'll create unmaintainable bloat.

- **Adjacent topic—slowly changing dimensions (SCD):** When a location name changes or a job category gets reclassified, you need an SCD strategy (Type 1 = overwrite, Type 2 = version with effective dates). Wide tables force you to pick one and stick with it.

- **Monitor storage and query cost:** Wide tables look cheap in queries but expensive in storage and ETL compute. Regularly audit whether the query speedup justifies the warehouse footprint, especially if you're on cloud storage billed per GB scanned.
