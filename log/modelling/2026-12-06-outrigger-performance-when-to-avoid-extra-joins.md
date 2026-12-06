---
date: 2026-12-06
phase: modelling
topic: Outrigger performance: when to avoid extra joins
---

# Outrigger performance: when to avoid extra joins

*Data modelling and warehousing*

## Concept

An outrigger is a small dimension table attached to a fact table via a foreign key, used to normalize low-cardinality attributes that change slowly or exist in many-to-one relationships. The risk is **denormalizing too early**: instead of joining to a proper dimension, you embed the attribute directly in the fact table (like `job_title_short` or `job_location` as strings). This saves a join at query time but creates maintenance hell—when a job title needs correction, you update it in one place and it's stale everywhere else.

The breaking point arrives when the same attribute appears across multiple fact tables or when the attribute itself needs its own descriptors (location needs region, region needs country). Without a true outrigger dimension, you either duplicate that logic or force analysts to store inconsistent values. Performance improves marginally (one fewer join), but data integrity collapses.

The practical rule: if an attribute is queried, filtered, or aggregated *separately from the fact*, give it its own table with a surrogate key. `job_location` as a string is tempting; `location_id` pointing to a `dim_location` table is correct.

## Practice

**Problem:** Analysts want to report on average salary by work-from-home status and job location. Currently `job_location` is a denormalized string in the fact table (e.g., "New York, NY", "San Francisco, CA", "Remote"). When a location name changes or you need to add region/country context, you must rewrite every fact row. Additionally, typos ("New York" vs "New York, NY") create duplicate locations.

**Solution:** Create a `dim_location` outrigger and use a surrogate key:

```sql
-- Create the outrigger dimension
CREATE TABLE dim_location (
  location_id INT PRIMARY KEY,
  location_name VARCHAR(255),
  region VARCHAR(100),
  country VARCHAR(100),
  is_remote BOOLEAN,
  updated_at TIMESTAMP
);

-- Refactor the fact table
ALTER TABLE job_postings_fact
  DROP COLUMN job_location,
  ADD COLUMN location_id INT REFERENCES dim_location(location_id);

-- Query becomes cleaner and location is now a single source of truth
SELECT 
  dl.region,
  jf.job_work_from_home,
  ROUND(AVG(jf.salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS posting_count
FROM job_postings_fact jf
JOIN dim_location dl ON jf.location_id = dl.location_id
GROUP BY dl.region, jf.job_work_from_home
ORDER BY avg_salary DESC;
```

## Notes

- **Don't optimize prematurely:** a single denormalized column is fine if it's truly atomic and never reused. The moment you see it in a second fact table or need to modify it, create the dimension.
- **Surrogate keys vs. natural keys:** use an auto-increment `location_id` (surrogate) instead of location name as the foreign key; this survives name corrections and loads faster than string joins.
- **Slowly Changing Dimensions (SCD):** if job titles or locations change over time, add `effective_date` and `end_date` to track history—a Type 2 SCD. This prevents retroactive fact rewrites.
- **Query complexity ≠ performance cost:** one extra join to a small, well-indexed dimension table is negligible; denormalization hides that join but creates update anomalies.
- **Adjacent: conformed dimensions** — when multiple fact tables share the same outrigger (e.g., `dim_location` used by both job postings and company profiles), you've built a conformed dimension, the foundation of a dimensional model.
