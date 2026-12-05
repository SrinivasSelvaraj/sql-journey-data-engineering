---
date: 2026-12-05
phase: modelling
topic: Slowly changing dates: effective-from, effective-to pattern
---

# Slowly changing dates: effective-from, effective-to pattern

*Data modelling and warehousing*

## Concept

Slowly changing dimensions (SCDs) track how attributes change over time without losing history. The effective-from and effective-to pattern—adding two date columns to every row—lets you answer "what was true on this date?" without rewrites or complex temporal logic. Each row represents one version of an entity during a time window; queries filter by a point-in-time date to reconstruct past states.

This matters because business attributes shift: job titles get renamed, salaries adjust, remote policies change. Without temporal columns, you either lose history (overwrite), duplicate data (track versions manually), or build brittle audit tables. With effective-from/effective-to, your fact and dimension tables become self-documenting: a analyst sees immediately that row validity is bounded, and they know to filter correctly.

Break without it: you can't answer "how many remote jobs existed on 2023-06-15?" or "when did we start calling this role 'Senior Engineer'?" You'll also create silent bugs—analysts comparing 2023 and 2024 salary data won't know some rows shifted.

## Practice

**Problem:** `job_postings_fact` tracks job postings, but the same job_id gets updated: title changes from "Engineer" to "Senior Engineer", remote policy flips, salary increases. How do you preserve history so you can compare the job as it was posted vs. how it looks today?

```sql
CREATE TABLE job_postings_fact (
    job_id INT,
    job_title_short VARCHAR(100),
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR(100),
    effective_from DATE NOT NULL,
    effective_to DATE NOT NULL,
    PRIMARY KEY (job_id, effective_from)
);

-- Insert v1: original posting
INSERT INTO job_postings_fact VALUES
  (101, 'Engineer', 85000, FALSE, '2024-01-15', 'NYC', '2024-01-15', '9999-12-31');

-- Update: title and remote status change on 2024-03-01
-- Close old row
UPDATE job_postings_fact 
SET effective_to = '2024-02-28' 
WHERE job_id = 101 AND effective_to = '9999-12-31';

-- Insert new version
INSERT INTO job_postings_fact VALUES
  (101, 'Senior Engineer', 95000, TRUE, '2024-01-15', 'NYC', '2024-03-01', '9999-12-31');

-- Query: what was this job on 2024-02-01?
SELECT job_title_short, salary_year_avg, job_work_from_home
FROM job_postings_fact
WHERE job_id = 101 
  AND '2024-02-01' BETWEEN effective_from AND effective_to;
-- Returns: Engineer, 85000, FALSE

-- Query: audit trail of all versions
SELECT job_title_short, salary_year_avg, job_work_from_home, effective_from, effective_to
FROM job_postings_fact
WHERE job_id = 101
ORDER BY effective_from;
```

## Notes

- **Use '9999-12-31' for open-ended rows** (current state) so point-in-time queries work consistently; avoid NULLs in effective_to or they'll leak from BETWEEN logic.
- **Distinguish effective-from/effective-to from created_at/updated_at**: temporal columns track business validity, timestamps track ETL lineage—track both when you need audit compliance.
- **This is SCD Type 2**; Type 1 overwrites (loses history), Type 3 stores only previous+current (limits depth). Type 2 is the standard for analytics because it's query-friendly and audit-safe.
- **Watch for overlaps**: if you update twice on the same day or close a row before opening a new one, queries break. Use transactions and validate constraints at load time.
- **Connects to**: surrogate keys (use job_id + effective_from as composite key or add job_posting_sk), conformed dimensions (share temporal structure across fact tables), and time-travel queries (crucial for ML training data consistency).
