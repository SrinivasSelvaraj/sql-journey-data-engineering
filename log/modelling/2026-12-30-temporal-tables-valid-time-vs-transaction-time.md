---
date: 2026-12-30
phase: modelling
topic: Temporal tables: valid-time vs transaction-time
---

# Temporal tables: valid-time vs transaction-time

*Data modelling and warehousing*

## Concept

**Valid-time** (also called application-time) records *when a fact is true in the business reality*—when a salary was actually valid, when a job title genuinely applied. **Transaction-time** records *when you learned about or stored that fact*—when a row was inserted or updated in your system. Without distinguishing them, you lose the ability to audit historical accuracy and answer "what did we know when?"

A job posting's salary might be corrected two weeks after posting. Valid-time lets you model that the original salary was true from day 1–14, and the corrected salary from day 15 onward. Transaction-time shows when each version entered your warehouse. Without both, you either overwrite history (losing the original salary) or keep duplicate rows without clarity on which was current at any given moment.

This matters most in regulated domains (finance, healthcare, employment), when debugging data quality issues, and when stakeholders ask "did this metric really change, or did we just fix our data?" It also enables time-travel queries: "show me the job market as of March 1st, using only data we had by March 1st."

## Practice

**Problem:** Your `job_postings_fact` table has `job_posted_date`, but HR discovered that one job's `salary_year_avg` was entered wrong and corrected it three days later. You need to preserve both the original and corrected salary, and later queries must know which salary was "current" on any given date without ambiguity.

```sql
CREATE TABLE job_postings_fact (
    job_id INT,
    job_title_short VARCHAR(50),
    salary_year_avg INT,
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR(100),
    
    -- Valid-time: when this salary was actually true in the business
    salary_valid_from DATE,
    salary_valid_to DATE,
    
    -- Transaction-time: when we recorded this version
    dbt_scd_id VARCHAR(36),
    dbt_updated_at TIMESTAMP,
    dbt_valid_from TIMESTAMP,
    dbt_valid_to TIMESTAMP
);

-- Query: "What salary did we believe for job_id=42 on March 15?"
SELECT salary_year_avg
FROM job_postings_fact
WHERE job_id = 42
  AND salary_valid_from <= '2024-03-15'
  AND (salary_valid_to IS NULL OR salary_valid_to > '2024-03-15')
  AND dbt_valid_to IS NULL;  -- Current record in warehouse

-- Query: "What did we know about job_id=42 *on* March 10 (before the fix)?"
SELECT salary_year_avg
FROM job_postings_fact
WHERE job_id = 42
  AND dbt_valid_from <= '2024-03-10'::TIMESTAMP
  AND (dbt_valid_to IS NULL OR dbt_valid_to > '2024-03-10'::TIMESTAMP);
```

## Notes

- **Common mistake:** Conflating `job_posted_date` (valid-time start) with `dbt_updated_at` (transaction-time). They answer different questions: one is "when did this salary apply?" the other is "when did we learn it?"
- **SCD Type 2 connection:** Slowly Changing Dimensions naturally implement valid-time + transaction-time by keeping multiple rows per key. Use it as your scaffolding if you're new to temporal modeling.
- **Null semantics matter:** `salary_valid_to IS NULL` means "still valid today"; `dbt_valid_to IS NULL` means "still the current record." Don't mix them up in WHERE clauses.
- **Revisit:** Point-in-time (PIT) tables abstract over this complexity for specific analysis dates—useful when most queries ask "as of date X" rather than arbitrary ranges.
- **Downstream impact:** Dimension tables and fact tables both need temporal clarity, but dimension joins become fragile. Document valid-time grain (day? second?) so joiners know how to match facts to dimension versions.
