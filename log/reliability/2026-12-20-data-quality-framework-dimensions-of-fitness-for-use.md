---
date: 2026-12-20
phase: reliability
topic: Data quality framework: dimensions of fitness for use
---

# Data quality framework: dimensions of fitness for use

*Quality, reliability and the professional layer*

## Concept

A data quality framework organized by **dimensions of fitness for use** evaluates whether data serves its intended purpose, not whether it's "perfect." The main dimensions are accuracy (correctness against source truth), completeness (absence of nulls where values should exist), consistency (uniform format and logic across systems), timeliness (freshness relative to decision needs), and validity (conformance to schema and business rules). This framing matters because it separates cosmetic cleanliness from functional reliability—a dataset with 2% nulls might be unfit for real-time pricing but entirely fit for quarterly trend analysis. Without this lens, teams either over-engineer trivial problems or miss silent failures that corrupt downstream decisions. The professional data engineer owns data quality *by context*, not by perfection.

## Practice

**Problem:** Your analytics team reports that job salary analysis is unreliable. Some jobs show $0 salary, others are missing salary entirely. The business rule states: salary should be populated and positive for jobs posted after 2023-01-01, but nulls are acceptable for older posts or contract roles.

```sql
-- Data quality check: salary fitness for use
WITH quality_check AS (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_posted_date,
    CASE
      WHEN job_posted_date >= '2023-01-01' AND salary_year_avg IS NULL THEN 'incomplete'
      WHEN job_posted_date >= '2023-01-01' AND salary_year_avg <= 0 THEN 'invalid'
      WHEN salary_year_avg IS NOT NULL AND salary_year_avg <= 0 THEN 'anomalous'
      ELSE 'fit'
    END AS fitness_status
  FROM job_postings_fact
)
SELECT
  fitness_status,
  COUNT(*) AS record_count,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) AS pct
FROM quality_check
GROUP BY fitness_status
ORDER BY pct DESC;

-- Then: define SLA
-- Requirement: ≥95% of recent posts must be 'fit' or 'acceptable' for analysis to proceed
```

## Notes

- **Mistake:** Treating all nulls as failures. Context determines acceptability—legacy data, optional fields, and system limitations all justify nulls.
- **Mistake:** Measuring quality in isolation without tying it to downstream impact. A typo in job_title matters if reports use it; it doesn't matter if only job_id is consumed.
- **Connected to:** data contracts (codifying fitness rules upstream), observability (monitoring drift in these dimensions over time), and root cause analysis (why did accuracy drop?).
- **Revisit:** How to define SLAs for each dimension by use case; how to automate quality gates without blocking valid data; how to communicate quality status to non-technical stakeholders.
- **Professional marker:** The transition from "my pipeline runs" to "my pipeline is trusted" hinges on defining and monitoring fitness for use explicitly.
