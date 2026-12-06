---
date: 2026-12-06
phase: modelling
topic: Late-arriving facts: handling out-of-order transactions
---

# Late-arriving facts: handling out-of-order transactions

*Data modelling and warehousing*

## Concept

Late-arriving facts occur when a transaction or event record arrives in your data warehouse *after* a later transaction has already been loaded. For example, a job posting edit timestamp from yesterday arrives today, after you've already processed today's postings. Without handling this, your fact table becomes inconsistent—queries run at different times return different answers, and dimension keys may not exist yet when you try to insert a fact.

This matters most in operational warehouses and real-time analytics where stakeholders expect point-in-time accuracy. A sales fact arriving three days late with a corrected amount breaks revenue reports; a job posting salary correction breaks hiring dashboards. The core problem: your ETL assumes facts arrive in chronological order, so your keys, surrogate IDs, and slowly-changing dimensions haven't caught up.

The fix is deliberate: validate dimension keys exist before inserting facts, use error tables to quarantine late arrivals, and optionally implement versioned fact tables or correction flags. This transforms "data mysteriously changed" into "we tracked and explained every update."

## Practice

**Problem:** Job postings sometimes arrive with corrections to `salary_year_avg` and `job_work_from_home` up to 7 days after the original `job_posted_date`. Your reporting dashboard shows conflicting salary figures depending on when it last refreshed. You need a schema that lets analysts see both the original posted salary and any corrections, without duplicate rows breaking aggregations.

```sql
-- Add tracking columns to your fact table
ALTER TABLE job_postings_fact ADD COLUMN (
    salary_year_avg_original INTEGER,
    salary_year_avg_current INTEGER,
    is_corrected BOOLEAN DEFAULT FALSE,
    correction_date DATE,
    dw_load_date DATE DEFAULT CURRENT_DATE
);

-- Separate correction logic from initial load
-- On initial load:
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg_original, salary_year_avg_current, 
   job_work_from_home, job_posted_date, job_location, is_corrected, dw_load_date)
VALUES (?, ?, ?, ?, ?, ?, ?, FALSE, CURRENT_DATE);

-- On correction arrival (late-arriving fact):
UPDATE job_postings_fact
SET salary_year_avg_current = ?,
    is_corrected = TRUE,
    correction_date = CURRENT_DATE
WHERE job_id = ?
  AND job_posted_date < DATEADD(day, -7, CURRENT_DATE);

-- Query guidance for analysts (self-documenting schema):
-- Use salary_year_avg_current for active reporting
-- Filter WHERE is_corrected = FALSE for original-posted analysis
-- Check correction_date to understand data freshness
```

## Notes

- **Quarantine first:** Route suspicious arrivals (posted_date > load_date, missing dimension keys) to a staging/error table before attempting fact insertion. Manual review beats corrupting your fact table.
- **Dimension key timing:** If a job posting correction references a job_title that doesn't exist in your dimension yet, your foreign key fails silently or breaks the load. Load dimensions *first*, or use type-2 SCD with effective dates.
- **Fact correction vs. SCD:** Late-arriving facts differ from slowly-changing dimensions. Facts usually update (correction flags, amendment rows); dimensions track history (type-1: overwrite; type-2: new row with effective dates).
- **Idempotency matters:** If the same correction arrives twice, your UPDATE should be safe. Use `WHERE dw_load_date < X` or checksum logic to avoid double-applying corrections.
- **Audit trail:** `correction_date`, `is_corrected`, and `dw_load_date` are not noise—they're part of your schema contract. Document these in your column glossary so users query confidently.
