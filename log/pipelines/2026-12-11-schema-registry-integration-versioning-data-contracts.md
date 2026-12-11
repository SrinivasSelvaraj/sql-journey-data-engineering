---
date: 2026-12-11
phase: pipelines
topic: Schema registry integration: versioning data contracts
---

# Schema registry integration: versioning data contracts

*Pipelines and orchestration*

## Concept

A schema registry is a centralized system that stores and versions data schemas independently of the data itself. It enforces a contract between producers (data sources) and consumers (downstream processes), ensuring both sides agree on field names, types, and compatibility rules before data flows. When a producer adds a field or changes a type without coordination, pipelines break silently—queries return nulls, type mismatches cause runtime errors, or worse, bad data propagates before anyone notices.

Schema versioning matters because real systems evolve. A job posting schema might add a `remote_work_level` enum after `job_work_from_home` boolean exists. Without a registry, some producers send the new field while consumers still expect the old one. With versioning and compatibility rules (forward, backward, or full compatibility), you can declare whether old consumers must accept new data, new consumers must read old data, or both must hold. This turns silent failures into deliberate, documented changes.

Without a schema registry, each pipeline team maintains their own assumptions about structure. A new analyst writes SQL expecting `salary_year_avg` to be an integer; an ETL process suddenly casts it to string. Data quality breaks, debugging takes days, and trust in the pipeline evaporates. A registry makes the contract explicit and versioned, so changes are audited and incompatible updates are caught at publish time, not production query time.

## Practice

**Problem:** Your `job_postings_fact` table is consumed by three downstream services: a reporting dashboard, a machine learning model, and a real-time alerting system. The source system wants to add a new field `salary_currency` and change `salary_year_avg` from INTEGER to DECIMAL(12,2) to handle international pay scales. Without coordination, the dashboard breaks on NULL currency values, the ML model retrains on corrupted salary data, and the alerting system crashes on type mismatch. Design a schema versioning strategy and show how to safely roll this out.

```sql
-- Schema Registry Entry (Avro format, versioned)
-- Version 1 (current, used by dashboard & alerting)
{
  "type": "record",
  "name": "JobPostingsFact",
  "namespace": "data.jobs",
  "fields": [
    {"name": "job_id", "type": "string"},
    {"name": "job_title_short", "type": "string"},
    {"name": "salary_year_avg", "type": "int"},
    {"name": "job_work_from_home", "type": "boolean"},
    {"name": "job_posted_date", "type": "string", "logicalType": "date"},
    {"name": "job_location", "type": "string"}
  ]
}

-- Version 2 (new, backward compatible)
-- Strategy: Add new field with default, don't change existing field yet
{
  "type": "record",
  "name": "JobPostingsFact",
  "namespace": "data.jobs",
  "fields": [
    {"name": "job_id", "type": "string"},
    {"name": "job_title_short", "type": "string"},
    {"name": "salary_year_avg", "type": "int"},
    {"name": "salary_year_avg_decimal", "type": ["null", {"type": "bytes", "logicalType": "decimal", "precision": 12, "scale": 2}], "default": null},
    {"name": "salary_currency", "type": ["null", "string"], "default": null},
    {"name": "job_work_from_home", "type": "boolean"},
    {"name": "job_posted_date", "type": "string", "logicalType": "date"},
    {"name": "job_location", "type": "string"}
  ]
}

-- Consumer-side: handle both versions safely
SELECT
  job_id,
  job_title_short,
  COALESCE(
    CAST(salary_year_avg_decimal AS DECIMAL(12,2)),
    CAST(salary_year_avg AS DECIMAL(12,2))
  ) AS salary_year_avg,
  COALESCE(salary_currency, 'USD') AS salary_currency,
  job_work_from_home,
  job_posted_date,
  job_location
FROM job_postings_fact
WHERE _schema_version IN (1, 2);  -- Explicitly accept both versions

-- Producer-side: publish new schema with compatibility check
-- (via Confluent Schema Registry or equivalent)
-- POST /subjects/job_postings_fact-value/versions
-- Payload: Version 2 schema with compatibility mode = BACKWARD
```

## Notes

- **Compatibility modes matter:** backward means old consumers read new data (safe for adding optional fields), forward means new consumers read old data (safe for deprecation), full means both directions. Choose based on your rollout sequence.
- **Schema evolution is not data migration:** adding a nullable field is cheap; backfilling historical data with the new field, then removing the old field, requires a separate migration phase and coordination window.
- **Connect this to data contracts:** a schema registry enforces the
