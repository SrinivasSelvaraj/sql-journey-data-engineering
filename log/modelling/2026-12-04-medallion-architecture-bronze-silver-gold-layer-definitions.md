---
date: 2026-12-04
phase: modelling
topic: Medallion architecture: bronze, silver, gold layer definitions
---

# Medallion architecture: bronze, silver, gold layer definitions

*Data modelling and warehousing*

## Concept

The medallion architecture organizes a data lake into three layers, each serving a specific purpose in data quality and usability. **Bronze** ingests raw data as-is from source systems—unvalidated, denormalized, with schema drift tolerated. **Silver** applies business logic, deduplication, validation, and light transformation; it's the single source of truth for operational analytics. **Gold** serves curated, heavily aggregated datasets for specific use cases—dashboards, ML features, reporting.

This architecture matters because it separates concerns: engineers own bronze→silver (data quality), analysts own silver→gold (domain logic), and stakeholders consume gold without confusion. Without it, raw data pollutes your warehouse, transformations scatter across tools, and every analyst rebuilds the same aggregations. A team inherits a bronze layer that skips validation; now you have duplicate job postings with conflicting salaries, timestamps in three formats, and no source of truth.

## Practice

**Problem:** You inherit `job_postings_fact` with mixing concerns—it conflates raw ingestion with business logic. Job titles vary wildly ("Senior Software Engineer" vs "Sr. SWE"), salaries have nulls mixed with zeros, and work-from-home is sometimes true/false and sometimes Y/N strings. Analysts keep asking "which version should I use?"

**Solution:** Split into medallion layers:

```sql
-- BRONZE: Raw ingest, capture as-is
CREATE TABLE bronze.job_postings_raw (
  raw_id STRING,
  source_system STRING,
  job_title STRING,
  salary STRING,
  work_from_home STRING,
  posted_date STRING,
  location STRING,
  ingested_at TIMESTAMP,
  _file_path STRING
);

-- SILVER: Validate, standardize, deduplicate
CREATE TABLE silver.job_postings (
  job_id STRING,
  job_title_standardized STRING,
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location STRING,
  dbt_valid_from TIMESTAMP,
  dbt_valid_to TIMESTAMP,
  dbt_scd_id STRING
);
INSERT INTO silver.job_postings
SELECT
  COALESCE(md5(CONCAT(source_system, raw_id)), GENERATE_UUID()) AS job_id,
  TRIM(UPPER(job_title)) AS job_title_standardized,
  CASE WHEN salary ~ '^\d+$' THEN CAST(salary AS DECIMAL(10,2)) ELSE NULL END AS salary_year_avg,
  CASE WHEN work_from_home IN ('true', 'Y', '1') THEN TRUE ELSE FALSE END AS job_work_from_home,
  CAST(posted_date AS DATE) AS job_posted_date,
  TRIM(location) AS job_location,
  CURRENT_TIMESTAMP AS dbt_valid_from,
  NULL AS dbt_valid_to,
  ROW_NUMBER() OVER (PARTITION BY source_system, raw_id ORDER BY ingested_at DESC) = 1 AS dbt_scd_id
FROM bronze.job_postings_raw
WHERE salary IS NOT NULL AND job_title IS NOT NULL;

-- GOLD: Aggregate for specific use case (e.g., recruiter dashboard)
CREATE TABLE gold.recruiter_dashboard_jobs AS
SELECT
  job_title_standardized,
  COUNT(*) AS posting_count,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) AS median_salary,
  SUM(CASE WHEN job_work_from_home THEN 1 ELSE 0 END) / COUNT(*) AS pct_remote,
  MAX(job_posted_date) AS last_posted_date
FROM silver.job_postings
WHERE dbt_valid_to IS NULL
GROUP BY 1;
```

## Notes

- **Don't conflate layers**: Bronze must stay raw—resist the urge to clean it. Add a separate `bronze_cleaned` table if needed, but keep the source immutable for debugging.
- **Silver is your contract**: Document every column transformation rule and lineage here; this is where "salary_year_avg means?" gets answered permanently.
- **Gold is disposable**: Regenerate it nightly without worry. Use dbt for reproducibility; if the query breaks, you rebuild from silver.
- **SCD Type 2 patterns**: Use `dbt_valid_from`, `dbt_valid_to`, and surrogate keys in silver to track job posting edits; analytics can then ask "what did we know on date X?"
- **Adjacent topics**: Data contracts (schema enforcement at bronze), dbt lineage (auto-document silver→gold), and drift detection (monitor bronze for unexpected nulls/formats).
