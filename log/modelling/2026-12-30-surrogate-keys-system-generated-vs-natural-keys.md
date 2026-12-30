---
date: 2026-12-30
phase: modelling
topic: Surrogate keys: system-generated vs natural keys
---

# Surrogate keys: system-generated vs natural keys

*Data modelling and warehousing*

## Concept

A **surrogate key** is a system-generated identifier (usually auto-incrementing integer or UUID) added to a table purely to serve as a primary key, independent of the data's meaning. A **natural key** is a composite or single column that uniquely identifies a row based on business logic—like `(company_id, job_posting_reference_number)` or `email_address`. In data warehousing, surrogate keys matter because they remain stable even when business rules change, they compress foreign key joins (integers are smaller than multi-column text), and they isolate your schema from upstream source system volatility. Without surrogate keys, you're forced to query using fragile natural keys; if a business process redefines what makes a record unique, your dimensional tables and fact tables break downstream.

The critical failure case: imagine your `job_postings_fact` table uses `(company_id, job_reference_id)` as a natural key, then the company reuses reference IDs after a year. Your historical fact table now has collisions, your aggregations double-count, and analysts stop trusting the warehouse. A surrogate key (`job_posting_sk`) decouples the fact table from that risk—the natural key still exists as a *business key* for reconciliation, but the join relationships depend only on the immutable surrogate.

## Practice

**Problem:** Your fact table links to a `companies_dim` table using `company_id` from the source system. One night, the upstream system merges two company records and reassigns all jobs from company_id=5 to company_id=12. Your historical fact rows now point to the wrong company dimension record. How do you prevent this?

```sql
-- Add a surrogate key to companies_dim
CREATE TABLE companies_dim (
  company_sk INT PRIMARY KEY AUTO_INCREMENT,
  company_id INT NOT NULL,
  company_name VARCHAR(255),
  dbt_valid_from TIMESTAMP,
  dbt_valid_to TIMESTAMP,
  dbt_is_current BOOLEAN,
  UNIQUE KEY (company_id, dbt_valid_to)
);

-- Use the surrogate in fact table
CREATE TABLE job_postings_fact (
  job_posting_sk INT PRIMARY KEY AUTO_INCREMENT,
  company_sk INT NOT NULL,
  job_id INT NOT NULL,
  job_title_short VARCHAR(100),
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(100),
  FOREIGN KEY (company_sk) REFERENCES companies_dim(company_sk),
  UNIQUE KEY (job_id, job_posted_date)
);

-- Query remains clean; dimension changes don't break history
SELECT f.job_title_short, d.company_name, f.salary_year_avg
FROM job_postings_fact f
JOIN companies_dim d ON f.company_sk = d.company_sk
WHERE d.dbt_is_current = TRUE;
```

## Notes

- **Mistake:** Treating surrogate keys and natural keys as either/or. Keep both—surrogate for joins, natural key for uniqueness constraints and reconciliation audits.
- **SCD Type 2 dependency:** Surrogate keys enable Slowly Changing Dimensions (SCD Type 2), where the same business entity can have multiple dimension rows with different `valid_from`/`valid_to` dates. Without them, you can't preserve historical attribute states.
- **Compression & performance:** Surrogate keys (4–8 bytes) are cheaper to index and join than natural keys of VARCHAR(255) + DATE + INT; this scales dramatically in high-volume fact tables (billions of rows).
- **Source-to-target traceability:** Always maintain a column linking the surrogate back to the natural key (e.g., `company_id`). Data lineage and debugging demand it; never hide the source truth.
- **Revisit:** Research UUID vs. auto-increment trade-offs for distributed systems, and explore how dbt's `surrogate_key` macro automates this pattern.
