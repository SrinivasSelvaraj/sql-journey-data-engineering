---
date: 2026-12-10
phase: pipelines
topic: Multi-tenancy: isolating pipelines per customer
---

# Multi-tenancy: isolating pipelines per customer

*Pipelines and orchestration*

## Concept

Multi-tenancy isolation in data pipelines means keeping each customer's data, compute, and pipeline logic completely separate—no row leakage, no shared state, no cross-contamination. This matters because a failed transformation for Customer A must not corrupt Customer B's warehouse, and a malicious or buggy query from one tenant should not access another's data. Without isolation, you risk compliance violations (GDPR, HIPAA), data breaches, and cascading failures where one customer's bad data or logic breaks the entire platform. Practical isolation happens at multiple layers: schema/database separation, row-level filtering in every query, separate compute resources or at minimum tagged job runs, and audit logging that ties every pipeline execution to a specific tenant_id.

## Practice

**Problem:** You ingest job postings for multiple customers. Customer A pays for US-only roles; Customer B wants global data. Without isolation, a buggy pipeline might load Customer B's international roles into Customer A's warehouse, or a rerun of Customer A's pipeline overwrites Customer B's freshly loaded data. How do you structure the fact table and orchestration to guarantee separation?

```sql
-- Schema: add tenant_id to every table as first column, part of composite key
CREATE TABLE job_postings_fact (
  tenant_id INT NOT NULL,
  job_id INT NOT NULL,
  job_title_short VARCHAR(100),
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(255),
  inserted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (tenant_id, job_id)
);

-- Orchestration: parameterize every query with tenant_id
-- Pipeline step 1: Load only this tenant's raw data
DELETE FROM job_postings_fact 
WHERE tenant_id = :TENANT_ID 
  AND job_posted_date = :RUN_DATE;

INSERT INTO job_postings_fact (tenant_id, job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT 
  :TENANT_ID,
  id,
  title,
  salary,
  remote,
  posted_date,
  location
FROM raw_staging.jobs_api_response
WHERE tenant_id = :TENANT_ID 
  AND posted_date = :RUN_DATE;

-- Always filter: no query should omit tenant_id WHERE clause
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
WHERE tenant_id = :TENANT_ID
GROUP BY job_title_short;
```

## Notes

- **Composite key trap:** including tenant_id in PRIMARY KEY prevents accidental upserts across tenants; forgetting it is a common source of silent data corruption.
- **Query guardrails:** use database roles + row-level security (RLS) policies or view-layer filters; relying only on application-level parameter binding is fragile when analysts query directly.
- **Rerun safety:** idempotent deletes (DELETE WHERE tenant_id AND date) ensure reruns for one tenant don't touch others; timestamp-based partitioning helps isolate blast radius.
- **Audit & observability:** log tenant_id, pipeline run_id, and row counts per tenant in every DAG task; this surfaces isolation violations and helps debug tenant-specific failures fast.
- **Adjacent:** connects to data lineage tracking (which tenant's data touched which tables), cost allocation (charge compute per tenant), and failure domain design (can you kill one tenant's job without stopping others?).
