---
date: 2026-12-31
phase: modelling
topic: Late-arriving dimensions: handling out-of-order arrivals
---

# Late-arriving dimensions: handling out-of-order arrivals

*Data modelling and warehousing*

## Concept

A late-arriving dimension occurs when a fact record arrives in your data warehouse before its associated dimension record. For example, a job application fact might reference a job posting that hasn't yet been loaded into the job_postings dimension. Without handling this, you either lose the fact (referential integrity violation), create orphaned records, or populate dimension rows with incomplete or placeholder data.

This matters most in real-time and near-real-time pipelines where facts and dimensions arrive on different schedules. A hiring system might log applications immediately but batch-load job metadata nightly. It also matters in distributed data sources where network delays cause out-of-order arrival—a job posting dimension from one API endpoint may lag 2 hours behind application facts from another.

Without explicit handling, late-arriving dimensions break dimensional consistency. You end up with either corrupted grain (facts pointing to non-existent or wrong dimension keys), incomplete historical context (missing job titles or salary info on early applications), or manual rework to backfill and re-process.

## Practice

**Problem:** Applications arrive in real-time, but the job_postings_fact table needs job_title_short, salary_year_avg, and job_work_from_home. The job metadata dimension loads every 6 hours. An application for job_id=542 arrives at 2pm, but the job_postings dimension record doesn't load until 8pm. How do you capture the application without losing it or breaking the fact table?

```sql
-- Solution: Use a bridge/helper table or ELT pattern with placeholder handling

-- 1. Inbound applications land in a staging table with minimal dimensions resolved
CREATE TABLE applications_staging (
    application_id INT,
    job_id INT,
    applicant_id INT,
    applied_date TIMESTAMP,
    job_title_short STRING NULL,  -- populated later
    salary_year_avg DECIMAL NULL,
    job_work_from_home BOOLEAN NULL
);

-- 2. On initial insert, populate what you know; leave dimension fields NULL
INSERT INTO applications_staging
SELECT application_id, job_id, applicant_id, applied_date,
       NULL, NULL, NULL
FROM raw_applications WHERE applied_date > CURRENT_TIMESTAMP - INTERVAL 6 HOUR;

-- 3. After job_postings dimension refreshes, backfill the staging table
UPDATE applications_staging s
SET job_title_short = j.job_title_short,
    salary_year_avg = j.salary_year_avg,
    job_work_from_home = j.job_work_from_home
FROM job_postings_dimension j
WHERE s.job_id = j.job_id
  AND s.job_title_short IS NULL;

-- 4. Move to fact table only when dimensions are resolved
INSERT INTO applications_fact
SELECT application_id, job_id, applicant_id, applied_date,
       job_title_short, salary_year_avg, job_work_from_home
FROM applications_staging
WHERE job_title_short IS NOT NULL;

-- 5. Log unresolved records for monitoring
SELECT application_id, job_id, applied_date
FROM applications_staging
WHERE job_title_short IS NULL
  AND applied_date < CURRENT_TIMESTAMP - INTERVAL 24 HOUR;
```

## Notes

- **Mistake:** Waiting for all dimensions before loading facts. This introduces unacceptable latency; instead, load facts eagerly and backfill dimensions asynchronously.
- **Mistake:** Using hard-coded placeholders (e.g., "UNKNOWN" job_title_short). This pollutes queries and makes it hard to find incomplete records. Use NULL and track age in staging.
- **Connection:** Late-arriving dimensions relate closely to Slowly Changing Dimensions (SCDs), especially SCD Type 2 (versioned history). Both require deciding *when* a record becomes "valid" for queries.
- **Revisit:** Monitoring. Set up alerts for applications in staging longer than 24 hours; this signals either API failures or schema mismatches worth investigating.
- **Pattern:** Consider a "effective_date" and "expiration_date" on dimension records so you can join facts to the *correct* dimension version even if the fact arrives late.
