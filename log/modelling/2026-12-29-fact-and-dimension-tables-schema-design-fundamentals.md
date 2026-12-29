---
date: 2026-12-29
phase: modelling
topic: Fact and dimension tables: schema design fundamentals
---

# Fact and dimension tables: schema design fundamentals

*Data modelling and warehousing*

## Concept

Fact and dimension tables are the foundation of star schema design. Fact tables store quantifiable business events (transactions, postings, clicks) with foreign keys to dimensions and numeric measures. Dimension tables store descriptive attributes (who, what, where, when) that give context to facts. This separation lets analysts slice data by any combination of dimensions without touching raw source tables.

The critical difference: facts change frequently and store raw counts; dimensions change slowly and store labels. Without this separation, your schema becomes a tangled single table where every analyst asks "does `job_location` mean the job's posted location or the company HQ?" and "is `salary_year_avg` a contract wage or base salary?" A poorly normalized schema forces you to become a human data dictionary.

This matters most when query complexity grows. Early on, one denormalized table feels fast. By month three, you have conflicting interpretations of the same column across five dashboards, broken filters when dimension values update, and redundant data bloating your warehouse.

## Practice

**Problem:** You've loaded job_postings_fact as one wide table. Marketing wants to report hiring volume by location and work-from-home policy, but you're storing raw job titles alongside salary—and the same location appears in thousands of rows. When a location name is corrected (e.g., "San Fransisco" → "San Francisco"), you must update every fact row. How do you redesign?

```sql
-- Dimension tables
CREATE TABLE dim_location (
  location_id INT PRIMARY KEY,
  location_name VARCHAR NOT NULL,
  state VARCHAR,
  country VARCHAR
);

CREATE TABLE dim_work_arrangement (
  arrangement_id INT PRIMARY KEY,
  arrangement_name VARCHAR NOT NULL  -- e.g., 'Remote', 'On-site', 'Hybrid'
);

CREATE TABLE dim_job_title (
  job_title_id INT PRIMARY KEY,
  job_title_short VARCHAR NOT NULL,
  job_category VARCHAR
);

-- Fact table (now normalized)
CREATE TABLE fact_job_postings (
  job_id INT PRIMARY KEY,
  location_id INT FOREIGN KEY REFERENCES dim_location,
  job_title_id INT FOREIGN KEY REFERENCES dim_job_title,
  arrangement_id INT FOREIGN KEY REFERENCES dim_work_arrangement,
  salary_year_avg DECIMAL,
  job_posted_date DATE
);

-- Query: hiring volume by location and remote status
SELECT 
  l.location_name,
  wa.arrangement_name,
  COUNT(jp.job_id) AS posting_count,
  AVG(jp.salary_year_avg) AS avg_salary
FROM fact_job_postings jp
JOIN dim_location l ON jp.location_id = l.location_id
JOIN dim_work_arrangement wa ON jp.arrangement_id = wa.arrangement_id
GROUP BY l.location_name, wa.arrangement_name;
```

## Notes

- **Mistake: Storing surrogate keys as facts.** A location_id in the fact table is a foreign key, not a measure. Measures are numbers you sum or average (salary, count, duration).
- **Slowly Changing Dimensions (SCD).** When "San Francisco" gets corrected, decide: do old postings retroactively update (SCD Type 1) or keep the old name with a version date (SCD Type 2)? This choice cascades through your ETL.
- **Degenerate dimensions.** Sometimes a descriptor like `job_posted_date` lives in the fact table because it's specific to that event, not a reusable list—that's fine. Not everything deserves its own dimension.
- **Fact grain matters.** Is each row one job posting, or one job posting per application? Ambiguous grain breaks aggregations. Document it explicitly.
- **Bridges to:** conformed dimensions (shared dim_location across multiple fact tables), fact table additive measures, and slowly changing dimension strategies.
