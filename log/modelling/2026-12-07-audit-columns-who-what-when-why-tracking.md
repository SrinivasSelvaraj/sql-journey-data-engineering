---
date: 2026-12-07
phase: modelling
topic: Audit columns: who, what, when, why tracking
---

# Audit columns: who, what, when, why tracking

*Data modelling and warehousing*

## Concept

Audit columns are metadata fields that track *who* changed data, *what* changed, *when* it changed, and ideally *why*. The core set includes `created_by`, `created_at`, `updated_by`, `updated_at`, and optionally `change_reason`. Without them, you lose the ability to debug data quality issues, trace the source of incorrect values, or answer compliance questions like "who deleted that record?" or "when did we last update salaries for this job?"

Audit columns become critical the moment your warehouse is queried by multiple teams or stakeholders outside your control. When someone reports that a salary value looks wrong, you need to know if it was a data pipeline error from three weeks ago, a manual correction yesterday, or a source system update this morning—and who made that decision. Without this trail, you'll spend hours investigating, and teams lose confidence in your data.

The common failure mode is treating the warehouse as "read-only truth" without tracking lineage. Teams then work around you, building shadow data or making decisions based on cached assumptions. Audit columns shift accountability and make the warehouse self-documenting: anyone querying the table can see when it last changed and trust the timestamp for their analysis.

## Practice

**Problem:** Your analytics team is reporting that salary figures for a batch of job postings dropped 15% overnight. You need to identify which records changed, when, who triggered the change, and whether it was a pipeline bug or a legitimate data correction.

```sql
-- Original schema (no audit trail)
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(255)
);

-- Enhanced schema with audit columns
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_by VARCHAR(100),
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_by VARCHAR(100),
  change_reason VARCHAR(500)
);

-- Query to find what changed and who changed it
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  updated_at,
  updated_by,
  change_reason
FROM job_postings_fact
WHERE updated_at >= CURRENT_DATE - INTERVAL 1 DAY
  AND salary_year_avg < 50000
ORDER BY updated_at DESC;
```

## Notes

- **Mistake: Forgetting `updated_by` and `change_reason`.** Timestamps alone don't answer "why?" or enable accountability. Always pair `updated_at` with the person/process and a reason field.
- **Mistake: Not setting defaults.** Use `DEFAULT CURRENT_TIMESTAMP` and trigger-based logic to populate audit columns automatically; manual entry is unreliable.
- **Adjacent topic: Change Data Capture (CDC).** Audit columns are a lightweight alternative to CDC; for high-volume tables, consider whether a separate audit log or slowly changing dimension (SCD Type 2) is more appropriate.
- **Adjacent topic: Data lineage and metadata.** Audit columns are row-level; pair them with pipeline-level logging (DAG run IDs, dbt model versions) to trace data end-to-end.
- **Revisit: Retention policies.** Audit trails grow fast; plan for archival or partitioning strategies before your fact table becomes unwieldy.
