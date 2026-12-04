---
date: 2026-12-04
phase: modelling
topic: Data mart architecture: dependent vs independent data marts
---

# Data mart architecture: dependent vs independent data marts

*Data modelling and warehousing*

## Concept

A **dependent data mart** sources its data exclusively from an enterprise data warehouse (EDW), inheriting the EDW's structure, governance, and update cadence. An **independent data mart** operates standalone, pulling directly from operational systems or external sources, with its own ETL pipeline and schema design.

Dependent marts enforce consistency: all teams query the same validated, conformed dimensions and facts. This matters when you need a single source of truth—finance, compliance, or cross-functional analytics where conflicting numbers destroy trust. Independent marts let teams move fast: a product team can build exactly what they need without waiting for warehouse governance cycles. The tradeoff is fragmentation: without governance, you end up with five definitions of "active user" across five different marts.

What breaks without clarity: dependent marts fail when the EDW schema changes (downstream queries break silently); independent marts fail when source systems change and nobody notices, creating stale reports. Teams also waste effort rebuilding the same logic in multiple marts instead of reusing conformed dimensions.

## Practice

**Problem:** You're building a hiring analytics mart. HR uses `job_postings_fact` daily, but they also need trend reporting by job category, seniority level, and hiring region—none of which exist as dimensions in your source data. The source system denormalizes everything into one table. Should you depend on a central warehouse, or build independently?

**Solution (independent mart approach):**
```sql
-- Create conformed dimensions in your independent mart
CREATE TABLE dim_job_category AS
SELECT DISTINCT
  job_title_short,
  CASE 
    WHEN job_title_short ILIKE '%senior%' THEN 'Senior'
    WHEN job_title_short ILIKE '%lead%' THEN 'Lead'
    ELSE 'Individual Contributor'
  END AS seniority_level,
  CASE 
    WHEN job_location ILIKE '%remote%' THEN 'Remote'
    WHEN job_location IS NULL THEN 'Unknown'
    ELSE 'On-site'
  END AS work_location_category
FROM job_postings_fact;

-- Fact table with foreign keys to dimensions
CREATE TABLE hiring_mart_fact AS
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  job_posted_date,
  job_work_from_home,
  EXTRACT(YEAR FROM job_posted_date) AS posted_year,
  EXTRACT(MONTH FROM job_posted_date) AS posted_month
FROM job_postings_fact;

-- Now HR queries are fast and self-documenting
SELECT
  d.seniority_level,
  d.work_location_category,
  COUNT(*) AS postings_count,
  AVG(f.salary_year_avg) AS avg_salary
FROM hiring_mart_fact f
JOIN dim_job_category d ON f.job_title_short = d.job_title_short
WHERE f.posted_year = 2024
GROUP BY d.seniority_level, d.work_location_category;
```

## Notes

- **Dependent marts are safer for regulated industries** (finance, healthcare) where audit trails and consistent logic matter more than agility. Independent marts suit product/analytics teams where speed and autonomy outweigh consistency costs.
- **The "hub and spoke" pattern** (EDW as hub, dependent marts as spokes) scales governance but creates bottlenecks; modern lakehouses often blur this line by letting teams query raw data with metadata layers instead.
- **Conformed dimensions are your best friend**—whether independent or dependent, reusable dimensions (date, location, category) save months of duplicate logic across marts.
- **Watch for "shadow marts"**: teams building undocumented independent marts because the central warehouse is too slow. This signals a bottleneck worth fixing.
- **Revisit: slowly changing dimensions (SCD types), data contracts, and lineage tracking**—all become critical once you have multiple marts, dependent or not.
