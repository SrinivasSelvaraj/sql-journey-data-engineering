---
date: 2026-12-06
phase: modelling
topic: Orphaned fact records: handling missing dimension keys
---

# Orphaned fact records: handling missing dimension keys

*Data modelling and warehousing*

## Concept

An orphaned fact record occurs when a fact table contains a foreign key reference to a dimension that doesn't exist in that dimension table. This breaks referential integrity and signals either stale data, late-arriving dimensions, or ETL logic errors. For example, if `job_postings_fact` references a `job_location_id` that points to a location dimension, but that location was never loaded (or was deleted), queries joining the two tables silently drop those job records or fail depending on join type.

This matters because analysts get incomplete or wrong results without realizing it. A LEFT JOIN hides the problem by returning NULLs; an INNER JOIN silently loses records. The fact table design itself is sound, but the *upstream ETL and dimension management* must guarantee every foreign key has a matching dimension row before the fact record is inserted.

Without handling this, you create data quality debt: dashboards show incomplete counts, business logic breaks mid-month when a new location code arrives after jobs are already posted, and trust in the warehouse erodes.

## Practice

**Problem:** You load job postings daily. A recruiter posts a job in a newly opened office location before the location dimension is updated. The job_postings_fact row references a location_id that doesn't yet exist in dim_location. When analysts query total jobs by location, this posting disappears.

**Solution:**

```sql
-- Prevention: Reject facts with missing dimension keys before insert
INSERT INTO job_postings_fact (job_id, location_id, salary_year_avg, posted_date)
SELECT j.job_id, j.location_id, j.salary_year_avg, j.posted_date
FROM staging_jobs j
LEFT JOIN dim_location d ON j.location_id = d.location_id
WHERE d.location_id IS NOT NULL;  -- Only insert if dimension exists

-- Detection: Find orphaned records after the fact
SELECT COUNT(*) AS orphaned_count
FROM job_postings_fact f
LEFT JOIN dim_location d ON f.location_id = d.location_id
WHERE d.location_id IS NULL;

-- Remediation: Route unmatched locations to a junk dimension or catch
INSERT INTO dim_location (location_id, location_name, country, dw_insert_date)
SELECT DISTINCT j.location_id, 'Unknown Location', NULL, CURRENT_DATE
FROM staging_jobs j
WHERE j.location_id NOT IN (SELECT location_id FROM dim_location);
```

## Notes

- **Late-arriving dimensions:** Dimensions often arrive after facts; use a staging/validation layer to hold facts until all referenced dimensions are loaded, or insert a placeholder row in the dimension.
- **Junk dimensions:** When you can't wait for a dimension, create a "Unknown" or "Unclassified" row with a reserved surrogate key (e.g., -1) to absorb orphans without breaking joins.
- **Monitoring:** Add data quality checks to your pipeline that log orphan counts daily; a sudden spike signals upstream problems (API change, schema drift, stale code).
- **Foreign key constraints:** Some warehouses (Snowflake, BigQuery) don't enforce FK constraints, so manual validation in SQL is essential; treat them as documentation and validation logic, not database guarantees.
- **Relates to:** Slowly changing dimensions (SCD), surrogate keys, type-2 historization, and ETL idempotency—all part of building resilient star schemas.
