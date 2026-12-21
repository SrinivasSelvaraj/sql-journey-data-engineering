---
date: 2026-12-21
phase: reliability
topic: Validity: conformance to domain and format rules
---

# Validity: conformance to domain and format rules

*Quality, reliability and the professional layer*

## Concept

Validity is the enforcement of domain and format rules at the point of data entry or ingestion, not downstream. A domain rule defines *what values are allowed* (e.g., job_work_from_home must be TRUE or FALSE, not 'yes'/'no' or NULL). A format rule defines *how those values are structured* (e.g., job_posted_date must be ISO 8601, salary_year_avg must be a positive integer). Without validity checks, invalid data propagates through the pipeline, causing silent failures: reports that sum 'unknown' salary values, job postings marked as remote that actually contain text like 'hybrid preferred', or dates stored as strings that can't be compared. The difference between a junior pipeline builder and someone trusted to own one is this: juniors assume upstream data is clean; owners validate it before it enters their system.

Validity catches errors early and cheaply—during load, not during analysis. It shifts responsibility from the analyst ("Is this data trustworthy?") to the engineer ("Did I make it trustworthy?"). This is especially critical in multi-team environments where your pipeline's output becomes another team's input. A single invalid record in a fact table can corrupt aggregations across dozens of downstream reports.

## Practice

**Problem:** The job_postings_fact table receives data from multiple job boards with inconsistent formats. Some send salary_year_avg as NULL (unknown), some send 0, some send negative values from data entry errors. job_work_from_home arrives as TRUE/FALSE, 'Y'/'N', and sometimes 'remote'/'office'/'hybrid'. job_posted_date comes as both YYYY-MM-DD and MM/DD/YYYY strings. Without validation, your fact table becomes a dumping ground.

```sql
-- Validation layer: catch and reject invalid records before INSERT
WITH raw_data AS (
  SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
         job_posted_date, job_location
  FROM staging.job_postings_raw
),
validated AS (
  SELECT 
    job_id,
    job_title_short,
    CASE 
      WHEN salary_year_avg > 0 THEN salary_year_avg
      WHEN salary_year_avg IS NULL THEN NULL
      ELSE NULL -- reject: 0 or negative values marked invalid
    END AS salary_year_avg,
    CASE 
      WHEN job_work_from_home IN (TRUE, FALSE) THEN job_work_from_home
      WHEN LOWER(job_work_from_home) = 'y' THEN TRUE
      WHEN LOWER(job_work_from_home) = 'n' THEN FALSE
      ELSE NULL -- reject: unmappable values
    END AS job_work_from_home,
    TRY_TO_DATE(job_posted_date, 'YYYY-MM-DD') AS job_posted_date,
    job_location,
    CASE 
      WHEN salary_year_avg <= 0 OR job_posted_date IS NULL THEN 'invalid'
      ELSE 'valid'
    END AS validity_check
  FROM raw_data
)
INSERT INTO job_postings_fact
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
       job_posted_date, job_location
FROM validated
WHERE validity_check = 'valid';

-- Log rejects for investigation
INSERT INTO job_postings_validation_log
SELECT job_id, 'salary out of range or date parse failed' AS reason, 
       CURRENT_TIMESTAMP AS logged_at
FROM validated
WHERE validity_check = 'invalid';
```

## Notes

- **Coercion vs. rejection:** Coercing 'Y' to TRUE is pragmatic; silently dropping negative salaries is dangerous. Know which invalid values are typos (fix) and which are red flags (reject and alert).
- **NULL handling:** Distinguish between "value unknown" (valid NULL) and "value missing due to error" (invalid NULL). Schema constraints and NOT NULL rules encode this choice.
- **Adjacent topics:** Validity underlies *completeness* (are required fields present?), *consistency* (do values align across tables?), and *accuracy* (do they match the real world?). It's the foundation of data quality.
- **Testing:** Write tests for boundary conditions—edge cases at domain limits. A negative salary test takes 30 seconds; debugging a corrupted fact table takes 30 hours.
- **Revisit:** As schemas evolve or new data sources join, re-examine validation rules. What was "obviously invalid" for job board A may be normal for board B. Document rule rationale, not just the rules themselves.
