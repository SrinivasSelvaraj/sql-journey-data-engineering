---
date: 2026-12-03
phase: modelling
topic: Junk dimensions: low-cardinality flag combinations
---

# Junk dimensions: low-cardinality flag combinations

*Data modelling and warehousing*

## Concept

A junk dimension is a small dimension table that holds low-cardinality flag combinations—typically Boolean or small enumeration columns that would otherwise clutter your fact table. Instead of storing `job_work_from_home`, `job_full_time`, `job_visa_sponsored` directly in `job_postings_fact`, you create a single `junk_dim` row for each unique combination (e.g., `true, true, false`) and reference it via foreign key.

This matters because Boolean and small categorical columns are easy to leave in the fact table, but they pollute the fact grain and make dimension browsing awkward. Without a junk dimension, analysts either filter on scattered flag columns in the fact table—losing the semantics of "what combinations exist?"—or you end up with six single-column dimensions, each with two rows, fragmenting your schema.

The junk dimension also forces you to name combinations explicitly and version them. If the business later needs "contract_to_hire" as a separate flag, you regenerate the junk table with new IDs, ensuring historical queries remain stable and audit trails stay clean.

## Practice

**Problem:** Your job_postings_fact has Boolean columns `job_work_from_home` and—if you add one—`job_full_time`. Analysts constantly filter on combinations (e.g., "remote AND full-time") but have no semantic place to document what combinations mean or how many jobs match each. The fact table becomes a catch-all for miscellaneous flags.

**Solution:**

```sql
-- Create junk dimension
CREATE TABLE junk_work_arrangement_dim (
  junk_work_arrangement_key INT PRIMARY KEY,
  work_from_home BOOLEAN,
  full_time BOOLEAN,
  combination_name VARCHAR(100)
);

INSERT INTO junk_work_arrangement_dim VALUES
  (1, FALSE, FALSE, 'On-site Part-time'),
  (2, FALSE, TRUE,  'On-site Full-time'),
  (3, TRUE,  FALSE, 'Remote Part-time'),
  (4, TRUE,  TRUE,  'Remote Full-time');

-- Refactored fact table
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(50),
  salary_year_avg DECIMAL(10,2),
  junk_work_arrangement_key INT NOT NULL,
  job_posted_date DATE,
  job_location VARCHAR(100),
  FOREIGN KEY (junk_work_arrangement_key) REFERENCES junk_work_arrangement_dim
);

-- Query: remote full-time jobs by location
SELECT 
  jl.job_location,
  COUNT(*) AS job_count,
  AVG(jpf.salary_year_avg) AS avg_salary
FROM job_postings_fact jpf
JOIN junk_work_arrangement_dim jwa ON jpf.junk_work_arrangement_key = jwa.junk_work_arrangement_key
GROUP BY jl.job_location
WHERE jwa.work_from_home = TRUE AND jwa.full_time = TRUE;
```

## Notes

- **Cardinality rule:** Junk dimensions work best for 2–20 combinations. Beyond 50 rows, revisit whether you're really capturing flag data or should normalize further.
- **Naming conflict:** Don't confuse junk dimensions with conformed dimensions (e.g., Date, Geography). Junk dims are throwaway helpers; conformed dims are reusable across domains.
- **Regeneration and versioning:** When business logic changes, create a *new* junk table with a date suffix (`junk_work_arrangement_dim_v2`) and backfill historical fact keys slowly to avoid query breaks.
- **Adjacent pattern—bridge tables:** If flags need many-to-many relationships (e.g., one job has multiple certifications), use a bridge table instead; junk dims assume fixed combinations.
- **Revisit:** Test whether your combination truly exists (don't create ghost rows). Query row counts in production monthly to prune unused combinations.
