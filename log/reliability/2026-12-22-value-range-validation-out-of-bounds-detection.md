---
date: 2026-12-22
phase: reliability
topic: Value range validation: out-of-bounds detection
---

# Value range validation: out-of-bounds detection

*Quality, reliability and the professional layer*

## Concept

Value range validation detects when a field contains a value outside its logical or business bounds—a salary of −$50,000, a posting date in 2087, or a boolean stored as 42. Without it, bad data silently corrupts downstream analytics and machine learning models. A single out-of-bounds row in 10 million records will skew aggregates, fail joins with dimension tables, or trigger silent NaN propagation in feature pipelines.

This is a professional responsibility because it's invisible in raw counts but lethal in results. A data engineer who catches "salary is negative" before the CFO's dashboard runs is trusted; one who lets it through is not. Range validation sits between schema validation (does the type match?) and business logic validation (is this value *reasonable*?), and it's your first line of defense against garbage-in-garbage-out.

The cost of skipping it is high: wasted compute on bad data, debugging sessions chasing phantom bugs, and loss of credibility when stakeholders discover systematic errors weeks later.

## Practice

**Problem:** The salary_year_avg column occasionally receives NULL values, negative numbers (data entry errors), and values above $500,000 (which should trigger a flag for executive roles). Your pipeline should reject rows with salary outside the range [0, 500000] and log which rows failed.

```sql
WITH validation AS (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_posted_date,
    CASE
      WHEN salary_year_avg IS NULL THEN 'null_salary'
      WHEN salary_year_avg < 0 THEN 'negative_salary'
      WHEN salary_year_avg > 500000 THEN 'executive_salary_flag'
      ELSE 'valid'
    END AS validation_status
  FROM job_postings_fact
)
SELECT *
FROM validation
WHERE validation_status != 'valid'
-- Send these to a quarantine table for review
```

Then use `WHERE validation_status = 'valid'` for your clean dataset, and monitor the quarantine table daily to catch systematic issues early.

## Notes

- **NULL ambiguity:** Decide upfront whether NULL means "unknown but valid" or "failed validation." Missing salary might be intentional (unpaid internship) or a data gap—handle each distinctly.
- **Range creep:** Business ranges change (minimum wage rises, executive comp grows). Store bounds in a metadata table, not hard-coded in SQL, so they're auditable and versioned.
- **Relativity matters:** A salary validation rule can't exist in isolation—it interacts with job_title_short (intern vs. CTO) and job_location (cost of living varies). Consider multi-column rules as your pipeline matures.
- **Log, don't drop:** Always quarantine failed records with timestamps and lineage. Deletion without investigation breeds conspiracy theories and audit failures.
- **Connect to cardinality checks:** Out-of-bounds detection complements row-count anomaly detection; together they catch both individual bad values and sudden influxes of garbage.
