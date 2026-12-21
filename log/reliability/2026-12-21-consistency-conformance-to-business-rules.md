---
date: 2026-12-21
phase: reliability
topic: Consistency: conformance to business rules
---

# Consistency: conformance to business rules

*Quality, reliability and the professional layer*

## Concept

Consistency is the enforcement of business rules that govern relationships and validity across your data warehouse. Unlike schema consistency (correct data types), this is about semantic correctness—ensuring that data *means* what the business expects it to mean. A job posting can't have a salary of -$50,000, a work-from-home flag shouldn't be NULL when it's mandatory, and a job title shouldn't be blank. These aren't database constraint failures; they're silent violations that corrupt downstream analytics and erode trust in your platform.

Without consistency checks, bad data propagates invisibly. A recruiter dashboard shows negative salaries in aggregations. A hiring report excludes 15% of records because they fail an implicit join condition. Stakeholders make decisions on incomplete or contradictory information and blame the data team, not the source system. Ownership means catching these problems *before* they reach consumers—writing tests, adding constraints, documenting acceptable ranges, and monitoring drift.

The difference between a pipeline operator and a data owner is proactive enforcement. Operators run jobs; owners ask "what could go wrong with this data?" and design safeguards.

## Practice

**Problem:** You're loading job postings daily. Business rules state: (1) salary_year_avg must be between 20,000 and 500,000, (2) job_posted_date cannot be in the future, (3) job_location cannot be NULL or empty string, (4) job_work_from_home must be explicitly TRUE or FALSE (never NULL). Data quality checks are missing. How do you catch violations before they hit the fact table?

```sql
-- Add a data quality check as a gate before INSERT
WITH incoming_data AS (
  SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
         job_posted_date, job_location
  FROM staging.job_postings_raw
),
validation AS (
  SELECT 
    *,
    CASE 
      WHEN salary_year_avg IS NULL THEN 'salary_null'
      WHEN salary_year_avg < 20000 OR salary_year_avg > 500000 THEN 'salary_out_of_range'
      WHEN job_posted_date > CURRENT_DATE THEN 'posted_date_future'
      WHEN job_location IS NULL OR TRIM(job_location) = '' THEN 'location_missing'
      WHEN job_work_from_home NOT IN (TRUE, FALSE) THEN 'wfh_invalid'
      ELSE 'valid'
    END AS quality_flag
  FROM incoming_data
)
SELECT * FROM validation
WHERE quality_flag != 'valid'
UNION ALL
INSERT INTO job_postings_fact
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
       job_posted_date, job_location
FROM validation
WHERE quality_flag = 'valid';

-- Log failures for investigation
INSERT INTO data_quality_log (table_name, failed_records, violation_type, check_timestamp)
SELECT 'job_postings_fact', COUNT(*), quality_flag, CURRENT_TIMESTAMP
FROM validation
WHERE quality_flag != 'valid'
GROUP BY quality_flag;
```

## Notes

- **Silently bad data is worse than pipeline failures.** A failed job alerts you. Rows with salary = -1000 get used in reports. Invest in observability over availability.
- **Document business rules as code.** Don't keep consistency rules in Slack or design docs. Materialize them in tests (dbt tests, SQL assertions, or Great Expectations) so they're versioned and enforced.
- **Connect this to idempotency and state management.** Consistency checks should be part of your SLA definition, not an afterthought. If you re-run a pipeline, do the same rules apply to both old and new data?
- **This is upstream of transformation logic.** Don't mask bad data with COALESCE or CASE statements in your dbt models. Reject it at the source layer. Transformation should assume clean input.
- **Revisit: data contracts, schema validation, monitoring drift over time.** Consistency is static rules; drift detection is about catching when rules *should* change because the source system changed.
