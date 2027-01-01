---
date: 2027-01-01
phase: modelling
topic: Factless fact tables for student registrations
---

# Factless fact tables for student registrations

*Data modelling and warehousing*

## Concept

A factless fact table records the occurrence of events or relationships without numeric measures—only dimensional keys and contextual attributes. For student registrations, this captures *who registered for what course in which semester* without aggregating enrollment counts or grades. The table structure is `(student_id, course_id, semester_id, registration_date, status)`, where each row documents a single registration event.

This matters because it decouples the event itself from derived metrics. Without a factless table, you either duplicate data across multiple fact tables (one per metric) or stuff unrelated measures into a single bloated table. It breaks the moment you need to answer: "How many students registered but never attended?" or "What's the registration-to-completion funnel?"—questions that don't fit into pre-aggregated snapshots.

The practical win: business users can join directly to dimension tables and self-serve on questions like cohort analysis, temporal trends, or status distributions. You avoid the false choice between building ten different fact tables or compromising grain and consistency.

## Practice

**Problem:** You have a `job_postings_fact` table but need to answer: "For each work-from-home status, how many unique jobs were posted each month, and what was the average salary among those jobs?"

The current table mixes a grain violation (job-level details with aggregated salary) and makes it hard to distinguish "jobs posted" from "salary observations." Refactor into a factless table:

```sql
-- Factless fact table
CREATE TABLE job_posting_events_fact (
    job_id INT,
    job_posted_date DATE,
    job_work_from_home BOOLEAN,
    PRIMARY KEY (job_id)
);

-- Dimension tables
CREATE TABLE dim_job (
    job_id INT PRIMARY KEY,
    job_title_short VARCHAR(100)
);

CREATE TABLE dim_job_salary (
    job_salary_id INT PRIMARY KEY,
    job_id INT,
    salary_year_avg INT,
    FOREIGN KEY (job_id) REFERENCES dim_job(job_id)
);

CREATE TABLE dim_location (
    location_id INT PRIMARY KEY,
    job_id INT,
    job_location VARCHAR(100),
    FOREIGN KEY (job_id) REFERENCES dim_job(job_id)
);

-- Query: jobs posted by month and work-from-home status with avg salary
SELECT
    DATE_TRUNC('month', f.job_posted_date) AS post_month,
    f.job_work_from_home,
    COUNT(DISTINCT f.job_id) AS unique_jobs_posted,
    AVG(s.salary_year_avg) AS avg_salary
FROM job_posting_events_fact f
LEFT JOIN dim_job_salary s ON f.job_id = s.job_id
GROUP BY DATE_TRUNC('month', f.job_posted_date), f.job_work_from_home
ORDER BY post_month DESC;
```

## Notes

- **Grain confusion is the #1 mistake:** mixing job-level events with salary aggregates. Factless tables force you to declare what the event *is* before adding measures.
- **Adjacent concept—bridge tables:** when one registration belongs to multiple cohorts, use a factless bridge between `student_registration_fact` and `dim_cohort` to avoid Cartesian explosions.
- **Common trap—temptation to add measures:** resist adding `COUNT(*)` or `SUM(credit_hours)` into the factless table; those live in separate aggregate fact tables or computed on the fly via joins.
- **Revisit dimensional conformance:** ensure `student_id`, `course_id`, and `semester_id` are truly foreign keys to consistent dimension tables; if they drift, your queries break silently.
- **Cardinality matters:** if every registration has a unique `registration_date`, the factless table is just denormalized detail; add temporal or status dimensions to make it usable for grouping and filtering.
