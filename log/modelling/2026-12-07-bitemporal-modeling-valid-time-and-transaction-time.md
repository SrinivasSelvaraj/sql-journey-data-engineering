---
date: 2026-12-07
phase: modelling
topic: Bitemporal modeling: valid time and transaction time
---

# Bitemporal modeling: valid time and transaction time

*Data modelling and warehousing*

## Concept

Bitemporal modeling tracks two independent timelines: **valid time** (when a fact was true in the business) and **transaction time** (when you learned or recorded it). Valid time answers "when did this salary apply?" Transaction time answers "when did we update our database?" Without this distinction, you lose the ability to correct historical data, replay past states, or audit when you discovered changes—all critical for regulatory compliance and debugging.

This matters most in slowly changing dimensions (employee roles, pricing, job postings) and fact tables where corrections are common. If you only record transaction time, correcting last month's salary retroactively overwrites history. If you only record valid time, you can't tell whether the data was always wrong or became available later.

The practical cost of omission: a recruiter corrects a job posting's salary from $80k to $95k on day 5, but you need to know what candidates saw on day 2. Without valid time, you've lost that truth. Without transaction time, you can't prove when the correction happened or who made it.

## Practice

**Problem:** Job postings are frequently corrected after posting (salary ranges adjusted, locations clarified). Your analytics team needs to answer: "What salary range was visible to candidates on date X?" and "When did we discover/correct this salary?"

```sql
CREATE TABLE job_postings_fact (
    job_id INT,
    job_title_short VARCHAR,
    salary_year_avg DECIMAL,
    job_work_from_home BOOLEAN,
    job_location VARCHAR,
    
    -- Valid time: when this salary was true in the business
    valid_from_date DATE,
    valid_to_date DATE,
    
    -- Transaction time: when this record entered/changed in the warehouse
    dbt_valid_from TIMESTAMP,
    dbt_valid_to TIMESTAMP,
    
    -- Surrogate key to track lineage
    dbt_scd_id VARCHAR PRIMARY KEY,
    
    PRIMARY KEY (job_id, valid_from_date, dbt_valid_from)
);

-- Query: What salary was posted for job_id 42 on 2024-01-15?
SELECT salary_year_avg
FROM job_postings_fact
WHERE job_id = 42
  AND valid_from_date <= '2024-01-15'
  AND valid_to_date > '2024-01-15'
  AND dbt_valid_to IS NULL; -- Current record

-- Query: When did we discover/correct the salary for job_id 42?
SELECT salary_year_avg, valid_from_date, dbt_valid_from
FROM job_postings_fact
WHERE job_id = 42
ORDER BY dbt_valid_from;
```

## Notes

- **Mistake:** Using `updated_at` timestamp alone and overwriting old records; you need *both* timelines to separate "when was this true" from "when did we find out."
- **Mistake:** Backdating valid_from without recording the transaction_time the backdated change arrived; auditors can't distinguish intentional corrections from data quality issues.
- **Connects to:** Type 2 slowly changing dimensions (SCD2), bi-temporal data vaults, and event sourcing—all track history but bitemporal adds the second timeline.
- **Revisit:** How to handle late-arriving corrections (a salary is corrected 6 months late); ensure valid_from can precede dbt_valid_from.
- **Tool note:** dbt's `dbt_valid_from` / `dbt_valid_to` are transaction-time markers; pair them explicitly with business-logic valid_from/valid_to in your ERD.
