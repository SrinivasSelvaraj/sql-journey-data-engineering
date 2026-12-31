---
date: 2026-12-31
phase: modelling
topic: Reusable dimension structures: genre, status, hierarchy
---

# Reusable dimension structures: genre, status, hierarchy

*Data modelling and warehousing*

## Concept

A reusable dimension structure is a normalized lookup table that holds descriptive attributes—like genre, status, or hierarchy—instead of embedding them as free text or codes in fact tables. This keeps queries self-documenting and prevents inconsistency: "remote", "Remote", "WFH" won't coexist in your data. Dimensions are small, stable, and joined at query time; they're the reference frame that lets analysts understand what numbers mean without asking you.

Dimensions matter most when the same attribute repeats across multiple fact tables or when business logic depends on that attribute (filtering, grouping, drilling into hierarchy). Without them, you trap meaning in inconsistent strings, force analysts to maintain mental mappings, and make schema changes painful—adding a new job category means updating hundreds of rows instead of one lookup entry.

## Practice

**Problem:** Job postings fact table has job_work_from_home as a boolean and job_location as free text. Analysts want to report on work arrangement (remote, hybrid, office) and filter by region hierarchy (North America > US > State), but currently location is just a string like "New York, NY" and work_from_home doesn't capture hybrid. This breaks reproducibility—different analysts parse location differently.

```sql
-- Create reusable dimensions
CREATE TABLE dim_work_arrangement (
  work_arrangement_id INT PRIMARY KEY,
  work_arrangement_name VARCHAR(50) NOT NULL,
  is_remote BOOLEAN,
  created_date DATE
);

INSERT INTO dim_work_arrangement VALUES
  (1, 'Remote', TRUE, '2024-01-01'),
  (2, 'Hybrid', FALSE, '2024-01-01'),
  (3, 'On-site', FALSE, '2024-01-01');

CREATE TABLE dim_location (
  location_id INT PRIMARY KEY,
  location_name VARCHAR(100) NOT NULL,
  state_code CHAR(2),
  country CHAR(2),
  region VARCHAR(50),
  created_date DATE
);

INSERT INTO dim_location VALUES
  (1, 'New York, NY', 'NY', 'US', 'Northeast', '2024-01-01'),
  (2, 'Austin, TX', 'TX', 'US', 'South', '2024-01-01');

-- Refactored fact table
ALTER TABLE job_postings_fact ADD work_arrangement_id INT;
ALTER TABLE job_postings_fact ADD location_id INT;

-- Query: now self-documenting
SELECT
  wa.work_arrangement_name,
  dl.region,
  COUNT(*) as posting_count,
  ROUND(AVG(salary_year_avg), 0) as avg_salary
FROM job_postings_fact jpf
JOIN dim_work_arrangement wa ON jpf.work_arrangement_id = wa.work_arrangement_id
JOIN dim_location dl ON jpf.location_id = dl.location_id
GROUP BY wa.work_arrangement_name, dl.region;
```

## Notes

- **Mistake: over-normalizing too early.** Don't create dimensions for attributes that change frequently or are truly unique to one fact table; you'll spend more time joining than you save on consistency.
- **Hierarchy matters.** Use hierarchical dimensions (location > state > region, job_category > subcategory) so analysts can drill without storing redundant parent keys in every row.
- **SCD Type 2 for dimensions.** When a dimension attribute changes (category renamed, location moved), use a versioning column (effective_date, is_current) so historical fact records still join to the correct meaning.
- **Connects to:** conformed dimensions (same dim_location used by HR, finance, recruiting), slowly changing dimensions (SCD), and star schema design.
- **Revisit:** lazy loading dimensions (populate on demand from source), surrogate vs. natural keys (use surrogate IDs, never business keys), and dimension-only queries (sometimes you need dims to exist independently for reporting).
