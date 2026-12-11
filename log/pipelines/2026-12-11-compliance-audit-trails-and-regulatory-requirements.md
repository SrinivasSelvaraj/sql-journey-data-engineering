---
date: 2026-12-11
phase: pipelines
topic: Compliance: audit trails and regulatory requirements
---

# Compliance: audit trails and regulatory requirements

*Pipelines and orchestration*

## Concept

Audit trails are immutable records of *who* changed *what*, *when*, and *why* in a data pipeline. They answer regulatory questions: "Can you prove this salary figure was correct on hire date?" or "Who modified the job location last week?" Without audit trails, you lose lineage, can't debug data corruption, and fail compliance audits (GDPR, SOX, HIPAA all require them).

In pipelines, audit trails capture transformation checkpoints—schema versions, row counts at each stage, failed runs with error messages, and lineage from source through load. When a job posting record changes, you need to know if it was an ETL correction, a manual override, or data drift. Broken audit trails mean you can't rerun safely (you don't know what state you're recovering from) and you can't explain yourself (regulators reject "we don't know").

Practically: add `loaded_at` (when record entered warehouse), `updated_at` (last transformation), `dbt_updated_at` (last dbt run), `data_source`, and a hash of the record content. Log pipeline runs with status, row counts, and transformation SQL. This overhead is non-negotiable in regulated industries.

## Practice

**Problem:** Your `job_postings_fact` table needs to track when salaries changed, detect corrections vs. real updates, and prove lineage for a wage audit.

```sql
-- Add audit columns to fact table
ALTER TABLE job_postings_fact ADD COLUMN (
  loaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  dbt_updated_at TIMESTAMP,
  data_source VARCHAR(50),
  record_hash VARCHAR(64),
  previous_salary_year_avg DECIMAL(10,2),
  change_reason VARCHAR(255)
);

-- Create audit log table (append-only)
CREATE TABLE job_postings_audit_log (
  audit_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  job_id INT NOT NULL,
  field_name VARCHAR(50),
  old_value VARCHAR(1000),
  new_value VARCHAR(1000),
  changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  changed_by VARCHAR(100),
  pipeline_run_id VARCHAR(50),
  FOREIGN KEY (job_id) REFERENCES job_postings_fact(job_id)
);

-- Log salary correction in pipeline
INSERT INTO job_postings_audit_log 
  (job_id, field_name, old_value, new_value, changed_by, pipeline_run_id)
SELECT 
  job_id, 
  'salary_year_avg',
  previous_salary_year_avg,
  salary_year_avg,
  'etl_process',
  '{{ run_id }}'
FROM job_postings_fact 
WHERE previous_salary_year_avg != salary_year_avg
  AND dbt_updated_at = CURRENT_DATE;
```

## Notes

- **Mistake:** Logging only successes. Log failures *louder*—include full error stack, input row counts, and transformation SQL that failed. This is how you rerun safely.
- **Mistake:** Trusting `updated_at` alone. Use content hashing (`MD5(CONCAT(job_title_short, salary_year_avg, job_location))`) to detect actual changes from timestamp drifts.
- **Connection:** Audit trails enable data contracts—you can validate that transformations respect SLAs and schema expectations, failing the pipeline early if they don't.
- **Connection:** Ties to observability (monitoring row counts, schema changes) and idempotency (audit logs prove whether a run already executed, so reruns don't duplicate).
- **Revisit:** How to implement in cloud (BigQuery audit logs, Snowflake `query_history`); how to balance compliance cost vs. storage; using dbt's `meta` tags to mark audit-critical fields.
