---
date: 2026-12-29
phase: modelling
topic: Junk dimensions: low-cardinality attribute grouping
---

# Junk dimensions: low-cardinality attribute grouping

*Data modelling and warehousing*

## Concept

A junk dimension groups low-cardinality boolean or categorical attributes into a single dimension table, keeping fact tables lean and queries fast. Instead of storing `is_remote BOOLEAN`, `is_entry_level BOOLEAN`, `is_urgent BOOLEAN` as separate fact columns, you combine them into a single `junk_dim_job_flags` table with a surrogate key. This matters because fact tables balloon with dozens of small flags, each adding join overhead and cluttering the logical model. Without junk dimensions, analysts either write repetitive WHERE clauses filtering scattered columns, or the fact table becomes so wide it's slow to scan and unclear to query without asking what each flag means.

The practical consequence: a fact table with 15 boolean attributes becomes 15 columns that could instead become one foreign key to a 32-row junk dimension (2^5 possible combinations). Queries run faster, the schema is easier to document, and new team members don't wonder if `job_work_from_home` and `remote_eligible` are synonyms.

## Practice

**Problem:** You have job_postings_fact with scattered boolean columns (`job_work_from_home`). A new analyst wants to find "entry-level, remote jobs posted in Q4" but doesn't know if there's an `entry_level` flag, a `seniority_level` text field, or neither—they have to ask you.

**Solution:** Create a junk dimension and refactor the fact table:

```sql
-- Create junk dimension grouping low-cardinality flags
CREATE TABLE dim_job_flags (
  job_flags_key INT PRIMARY KEY,
  is_work_from_home BOOLEAN,
  is_entry_level BOOLEAN,
  is_urgent BOOLEAN
);

-- Populate all 8 possible combinations (2^3)
INSERT INTO dim_job_flags VALUES
(1, FALSE, FALSE, FALSE),
(2, TRUE, FALSE, FALSE),
(3, FALSE, TRUE, FALSE),
(4, TRUE, TRUE, FALSE),
(5, FALSE, FALSE, TRUE),
(6, TRUE, FALSE, TRUE),
(7, FALSE, TRUE, TRUE),
(8, TRUE, TRUE, TRUE);

-- Refactored fact table now has one key instead of three columns
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_flags_key INT REFERENCES dim_job_flags(job_flags_key),
  job_title_short VARCHAR,
  salary_year_avg DECIMAL,
  job_posted_date DATE,
  job_location VARCHAR
);

-- Query is now self-documenting
SELECT jf.is_work_from_home, COUNT(*) as count
FROM job_postings_fact jpf
JOIN dim_job_flags jf ON jpf.job_flags_key = jf.job_flags_key
WHERE jf.is_work_from_home = TRUE
  AND jf.is_entry_level = TRUE
  AND jpf.job_posted_date >= '2024-10-01'
GROUP BY jf.is_work_from_home;
```

## Notes

- **Cardinality threshold:** Use junk dimensions when you have 3+ boolean/low-cardinality (~5 unique values) attributes. Below that, keep them in the fact table; above that, consider a separate dimension.
- **Sparse combinations:** If only 2 of 32 possible flag combinations exist in reality, populate only those rows in the junk dimension—don't force all 2^n combinations.
- **Naming consistency:** Prefix junk dimensions clearly (`dim_flags`, `dim_attributes`) so they're not confused with real entity dimensions; document the combinations to prevent logic drift.
- **Adjacent to slowly-changing dimensions (SCD):** If a flag behavior changes (e.g., "entry-level" redefined), junk dimensions need versioning like any SCD Type 2.
- **Revisit:** Compare against denormalizing small flags back into the fact table if storage is cheap and your cardinality stays below ~5; dimensional purity is a means, not an end.
