---
date: 2026-12-03
phase: modelling
topic: Dimension key management: surrogate vs natural keys
---

# Dimension key management: surrogate vs natural keys

*Data modelling and warehousing*

## Concept

A **surrogate key** is a system-generated identifier (usually an auto-incrementing integer or UUID) with no business meaning; a **natural key** is a business identifier that already exists in your source data (like a job ID or employee number). In dimension tables, surrogate keys are almost always preferable because they decouple your warehouse schema from upstream system changes.

When a natural key changes—a company rebrands, a job posting system migrates IDs, a product code is reused—your fact tables break or require messy backfills. Surrogate keys insulate you from this chaos. More importantly, they keep your fact tables lightweight: instead of storing `(company_name, region, employee_id, role_code)` as a composite key, you store one foreign key to the company dimension.

Without key discipline, analysts end up writing queries that join on business attributes instead of IDs, creating slow, fragile analytics. A well-keyed schema is self-documenting: `job_posting_key` tells you to look in the job_posting dimension; `job_id` leaves ambiguity about whether it's the natural key or already joined.

## Practice

**Problem:** Your `job_postings_fact` stores `job_id` (the natural key from the source job board API). When the API vendor changes their ID scheme next quarter, you either rewrite history or lose traceability. Meanwhile, analysts are querying `SELECT * FROM job_postings_fact WHERE job_id = 12345` and getting confused when IDs collide across API versions.

**Solution:** Create a job_posting dimension with a surrogate key, and reference it in fact tables:

```sql
CREATE TABLE job_posting_dim (
    job_posting_key INT PRIMARY KEY,
    job_posting_id VARCHAR(50) NOT NULL,  -- natural key from source
    job_title_short VARCHAR(100),
    job_work_from_home BOOLEAN,
    job_location VARCHAR(100),
    job_posted_date DATE,
    source_system VARCHAR(50),
    effective_date DATE,
    end_date DATE,
    is_current BOOLEAN,
    UNIQUE(job_posting_id, source_system, effective_date)
);

CREATE TABLE job_postings_fact (
    job_posting_fact_key INT PRIMARY KEY,
    job_posting_key INT NOT NULL REFERENCES job_posting_dim(job_posting_key),
    salary_year_avg DECIMAL(10, 2),
    applications_count INT,
    fact_date DATE
);

SELECT jpd.job_title_short, SUM(jpf.salary_year_avg)
FROM job_postings_fact jpf
JOIN job_posting_dim jpd ON jpf.job_posting_key = jpd.job_posting_key
WHERE jpd.job_posted_date >= '2024-01-01'
GROUP BY jpd.job_title_short;
```

The natural key `job_posting_id` is kept in the dimension as metadata; the fact table never touches it, so API changes only update the dimension.

## Notes

- **Composite natural keys are red flags:** If you're tempted to use `(company_name, region, year)` as a key, stop—extract it to a dimension and use a surrogate key instead.
- **SCD Type 2 requires surrogates:** When you track dimension changes over time (slowly changing dimensions), you need surrogates to maintain fact table stability while adding new dimension rows.
- **Natural keys belong in dimensions, not fact tables:** Store them for audits and reconciliation, but never use them as foreign keys; they're fragile and denormalize your facts.
- **UUIDs vs integers:** UUIDs are more portable across systems but slower to index; use integers for data warehouses unless you have a specific multi-system merge requirement.
- **Revisit: Conformed dimensions** and **fact table granularity**—surrogate key design is the foundation for both; get it wrong and your conforming breaks.
