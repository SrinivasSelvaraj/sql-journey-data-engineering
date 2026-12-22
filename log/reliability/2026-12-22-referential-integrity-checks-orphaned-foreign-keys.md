---
date: 2026-12-22
phase: reliability
topic: Referential integrity checks: orphaned foreign keys
---

# Referential integrity checks: orphaned foreign keys

*Quality, reliability and the professional layer*

## Concept

Referential integrity checks validate that every foreign key value in a child table has a matching primary key in its parent table. An orphaned foreign key is a row in the child table that references a non-existent parent record—a data anomaly that indicates either a deletion without cascade rules, a failed ETL step, or corrupted source data.

This matters because orphaned keys create silent failures: queries may still execute, aggregations may still run, but your analysis becomes unreliable. A fact table with orphaned dimension keys can lead to unmatched joins, dropped rows in downstream reports, and—worse—no one notices until someone runs a specific query and finds missing data. In production pipelines, this is the difference between a pipeline that "works" and one you can actually trust.

Without referential integrity checks, you won't know your data is broken until a stakeholder or model training fails. Catching these before they reach downstream systems is a core responsibility of a data engineer who owns reliability, not just throughput.

## Practice

**Problem:** You have a `job_postings_fact` table and a `companies_dim` table. After a nightly company dimension refresh, 47 job postings still reference company IDs that no longer exist in `companies_dim`. Your reporting joins will silently drop these rows. How do you detect and quarantine them?

```sql
-- Detect orphaned foreign keys
SELECT 
  COUNT(*) as orphaned_count,
  job_id,
  company_id
FROM job_postings_fact jpf
LEFT JOIN companies_dim cd ON jpf.company_id = cd.company_id
WHERE cd.company_id IS NULL
GROUP BY job_id, company_id;

-- Quarantine: load only valid postings
INSERT INTO job_postings_fact_trusted
SELECT jpf.*
FROM job_postings_fact jpf
INNER JOIN companies_dim cd ON jpf.company_id = cd.company_id
WHERE jpf.load_timestamp = CURRENT_DATE();

-- Log failures for investigation
INSERT INTO data_quality_log
SELECT 
  'job_postings_fact' as table_name,
  'orphaned_foreign_key' as check_type,
  COUNT(*) as failure_count,
  CURRENT_TIMESTAMP as check_time
FROM job_postings_fact jpf
LEFT JOIN companies_dim cd ON jpf.company_id = cd.company_id
WHERE cd.company_id IS NULL;
```

## Notes

- **Don't assume cascade deletes exist.** Many data warehouses don't enforce constraints at the database level; your pipeline must check programmatically in every load.
- **Timing matters.** Check referential integrity *after* both tables load but *before* dependent jobs run; a one-hour delay can ripple through 20 downstream models.
- **Connects to:** test-driven data development (write the check before the load), idempotency (reruns must not duplicate quarantine logs), and SLA contracts (define acceptable orphan thresholds with stakeholders).
- **Common mistake:** Logging orphaned keys but not stopping the pipeline—logging without action is theater. Either fail loudly or redirect to a "suspect" table and alert, never silently poison production.
- **Revisit:** dimensional slowly-changing dimensions (SCD) introduce time-bound referential integrity—a key may be valid *at load time* but not *at query time*. This requires snapshot tables or effective-dating logic, not just foreign key checks.
