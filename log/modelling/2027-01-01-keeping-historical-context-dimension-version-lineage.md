---
date: 2027-01-01
phase: modelling
topic: Keeping historical context: dimension version lineage
---

# Keeping historical context: dimension version lineage

*Data modelling and warehousing*

## Concept

Dimension version lineage tracks *which version* of a slowly-changing dimension (SCD) was active when a fact occurred. Without it, you lose historical context: a job posting might reference a job title that was renamed three times, or a location code that was consolidated into another region. When you query six months later, you see the *current* dimension values, not what was true when the fact was recorded.

This matters most in slowly-changing dimensions—job titles, departments, product categories—where the business logic or naming changes over time. Without lineage, you either lose the original context forever (overwriting dimension records) or you can't connect facts to the right version of the dimension. Your analysts end up in Slack asking "wait, was this location called 'UK' or 'EMEA' in March?"

The solution is a surrogate key or effective/expiration date pair that lets you join facts to the exact dimension version that was active on the fact's date. This is the difference between querying "what was the job title?" and querying "what was the job title *at that moment*?"

## Practice

**Problem:** A job posting was created on 2024-01-15 with title "Software Engineer," but the canonical job title was updated to "Software Engineer (Full-Stack)" on 2024-02-01. When you query today, you see all postings linked to the new title, losing the original context of what candidates actually saw when they applied.

**Solution:** Add dimension versioning and use effective dates to join:

```sql
-- Dimension table with versioning
CREATE TABLE dim_job_title (
  job_title_key INT PRIMARY KEY,
  job_title_canonical VARCHAR,
  effective_date DATE,
  expiration_date DATE,
  is_current BOOLEAN
);

-- Fact table with surrogate key (not the natural job_title)
CREATE TABLE job_postings_fact (
  job_posting_id INT,
  job_title_key INT,  -- FK to specific dimension version
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR
);

-- Query: what title was active when this job posted?
SELECT 
  f.job_posting_id,
  f.job_posted_date,
  d.job_title_canonical,
  d.effective_date,
  f.salary_year_avg
FROM job_postings_fact f
JOIN dim_job_title d ON f.job_title_key = d.job_title_key
WHERE f.job_posted_date BETWEEN d.effective_date AND d.expiration_date;
```

## Notes

- **Type 1 vs. Type 2 SCD**: Type 1 overwrites (loses history). Type 2 creates a new row per change (preserves lineage). Always use Type 2 for dimensions analysts query historically.
- **Surrogate keys vs. natural keys**: A surrogate key (job_title_key) lets you version dimensions independently; a natural key (job_title_canonical) can't represent "same title, different meanings over time."
- **Effective/expiration dates vs. version numbers**: Dates are queryable ("what was true on X date?"). Version numbers require a lookup table. Prefer dates.
- **ETL complexity**: Detecting dimension changes (SCD logic) happens in the pipeline. When a title changes, you must insert a new dimension row *and* stamp the next fact with the new key. This is error-prone; test your SCD logic with edge cases (same value re-inserted, overlapping date ranges).
- **Adjacent concepts**: SCD is related to temporal tables (some databases handle this natively), data vault modeling (uses hubs/links/satellites to track lineage), and audit tables (schema versioning at the column level). Revisit when you need to support "as-of" queries or bi-temporal data.
