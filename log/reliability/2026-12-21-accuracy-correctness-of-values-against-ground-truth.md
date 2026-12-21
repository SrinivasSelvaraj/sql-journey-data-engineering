---
date: 2026-12-21
phase: reliability
topic: Accuracy: correctness of values against ground truth
---

# Accuracy: correctness of values against ground truth

*Quality, reliability and the professional layer*

## Concept

Accuracy is the degree to which recorded values match the true state of the domain they represent. Unlike completeness (does the data exist?) or consistency (do related values align?), accuracy asks: *is this value correct?* A salary_year_avg of $500k for a junior role, or a job_posted_date in 2050, are both present and consistent—but inaccurate. Accuracy failures often hide in plain sight because they pass basic validation checks.

Accuracy matters most when data drives business decisions or customer trust. A recruiter relying on inaccurate salary ranges sends candidates to wrong-fit roles. A hiring team seeing inflated location diversity metrics makes wrong resource allocation decisions. Accuracy is expensive to fix retroactively: you must trace back to source, re-extract, re-validate, and often re-notify stakeholders.

Accuracy breaks without domain knowledge, source validation, and continuous monitoring. Many teams skip it because there's no single "accuracy metric"—you must define ground truth for each field, then build checks against it. This requires owning the pipeline deeply: knowing where data originates, what transforms it, and when it should be questioned.

## Practice

**Problem:** Your `job_postings_fact` table is populated from web scrapes and job board APIs. You notice salary values occasionally include bonuses mixed with base salary, locations sometimes list headquarters instead of job site, and dates occasionally reflect *when the posting was indexed* rather than when it was live. These errors accumulate silently, breaking downstream hiring analytics.

```sql
-- Step 1: Define ground truth checks with domain rules
WITH accuracy_checks AS (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_location,
    job_posted_date,
    -- Flag salary outliers (domain knowledge: realistic range is $30k–$300k for most roles)
    CASE 
      WHEN salary_year_avg < 30000 OR salary_year_avg > 300000 THEN 'SALARY_OUTLIER'
      ELSE NULL 
    END AS salary_flag,
    -- Flag location mismatches (cross-reference against known HQ vs job site lookup table)
    CASE 
      WHEN job_location IN (SELECT headquarters_city FROM company_ref WHERE job_id = c.job_id)
        AND job_work_from_home = FALSE THEN 'LOCATION_LIKELY_HQ'
      ELSE NULL 
    END AS location_flag,
    -- Flag date anomalies (posted date should be recent, not future)
    CASE 
      WHEN job_posted_date > CURRENT_DATE THEN 'FUTURE_DATE'
      WHEN job_posted_date < DATE_SUB(CURRENT_DATE, INTERVAL 2 YEAR) THEN 'STALE_DATE'
      ELSE NULL 
    END AS date_flag
  FROM job_postings_fact c
)
-- Step 2: Quarantine inaccurate records and log for investigation
SELECT
  job_id,
  COALESCE(salary_flag, location_flag, date_flag, 'PASS') AS accuracy_issue,
  COUNT(*) AS record_count
FROM accuracy_checks
WHERE salary_flag IS NOT NULL 
   OR location_flag IS NOT NULL 
   OR date_flag IS NOT NULL
GROUP BY accuracy_issue
ORDER BY record_count DESC;

-- Step 3: Optionally, tag records for manual review or conditional downstream use
ALTER TABLE job_postings_fact ADD COLUMN accuracy_status VARCHAR(50);

UPDATE job_postings_fact
SET accuracy_status = 'QUARANTINED'
WHERE job_id IN (
  SELECT job_id FROM accuracy_checks 
  WHERE salary_flag IS NOT NULL OR location_flag IS NOT NULL OR date_flag IS NOT NULL
);
```

## Notes

- **Don't conflate completeness with accuracy.** A field can be populated but wrong. Accuracy is harder—it requires external validation or domain logic, not just null checks.
- **Ground truth is your responsibility.** You must define it. For salary, is it base only or total comp? For location, is it where the hire reports or where interviews happen? Document these rules in your data dictionary.
- **Accuracy monitoring is continuous.** Build alerting into your pipeline: if 10% of salaries suddenly fall outside historical ranges, your data source has changed. Log it, investigate, adapt.
- **Connects to data lineage and testing.** Accuracy failures often trace back to transforms or source API changes. Version your validation rules and tag data with the extraction timestamp.
- **Consider cost vs. impact.** Some accuracy issues warrant manual review; others justify rejecting the record entirely. Quarantine-and-escalate is a safer default than silently pushing bad data downstream.
