---
date: 2026-12-31
phase: modelling
topic: Generalized linear dimensions for attribute reuse
---

# Generalized linear dimensions for attribute reuse

*Data modelling and warehousing*

## Concept

A generalized linear dimension is a reusable dimension table that standardizes how you represent similar attributes across multiple fact tables. Instead of embedding `job_title_short`, `job_location`, and `job_work_from_home` as denormalized columns in your fact table, you extract them into shared dimension tables that can be joined by any process that needs them. This matters because it prevents the same business logic (how to categorize a job title, what constitutes a valid location) from being reimplemented in every query or ETL pipeline.

Without this structure, teams either duplicate column definitions (causing inconsistency when "Remote" becomes "Work from Home"), or they ask you questions about what `job_title_short` actually represents instead of reading a single source of truth. A generalized dimension also makes it trivial to add rich attributes later—if you need job title seniority levels or location regions, you add them to the dimension once, and all downstream queries benefit immediately.

The key is *linearity*: each dimension record maps to exactly one value in the fact table's foreign key. This is distinct from conformed dimensions (which may be shared across multiple subject areas) or junk dimensions (which combine unrelated flags). A generalized linear dimension is simply a cleaned, documented lookup table that one or more fact tables can reference without ambiguity.

## Practice

**Problem:** Your `job_postings_fact` table has `job_title_short` as text and `job_location` as text. Two different ETL processes populate these columns inconsistently—one uses "NYC" and another uses "New York City". Analysts writing queries can't reliably group by location, and you're flooded with questions about what values exist.

**Solution:** Extract location into a dimension and normalize the fact table:

```sql
CREATE TABLE dim_job_location (
  job_location_id SERIAL PRIMARY KEY,
  location_raw VARCHAR(255),
  location_city VARCHAR(100),
  location_state VARCHAR(50),
  location_country VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE job_postings_fact (
  job_id BIGINT PRIMARY KEY,
  job_location_id INT REFERENCES dim_job_location(job_location_id),
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE
);

-- Query: group by clean location
SELECT 
  dl.location_city,
  COUNT(*) as posting_count,
  AVG(jpf.salary_year_avg) as avg_salary
FROM job_postings_fact jpf
JOIN dim_job_location dl ON jpf.job_location_id = dl.job_location_id
GROUP BY dl.location_city
ORDER BY posting_count DESC;
```

## Notes

- **Don't over-generalize early:** A dimension table is only worth maintaining if the attribute will be queried or filtered by multiple fact tables or processes. A single boolean like `job_work_from_home` doesn't need its own dimension; keep it denormalized until reuse pressure proves otherwise.

- **This connects to conformed dimensions:** When you build a second fact table (e.g., `applicant_interactions_fact`) that also references locations or job titles, those same dimension tables enforce consistency across your warehouse. Plan for reuse from the start.

- **Watch for slowly changing dimensions:** If job titles or location hierarchies evolve (e.g., job_title_short is renamed), you need a strategy (Type 1 overwrite, Type 2 history rows, Type 3 alternate columns) or your historical queries break.

- **Common mistake—treating it as a junk dimension:** Don't combine unrelated attributes into one dimension. `job_work_from_home` and `job_location` belong separate; combining them creates a brittle, hard-to-maintain cartesian explosion.

- **Revisit naming discipline:** Use clear prefixes like `dim_` and `fk_` so queries and documentation self-explain. Ambiguous names like `location_id` or `title_id` force readers to trace relationships instead of reading them.
