---
date: 2026-12-17
phase: streaming
topic: Avro schema evolution: forward and backward compatibility
---

# Avro schema evolution: forward and backward compatibility

*Streaming and distributed processing*

## Concept

Schema evolution is the managed process of changing data structure while keeping systems operational. In streaming contexts, forward compatibility allows newer code to read data written by older schemas; backward compatibility allows older code to read data written by newer schemas. Without deliberate compatibility rules, schema changes break consumers mid-stream: a Kafka consumer expecting the old schema crashes when it encounters new fields, or critical fields disappear silently.

Avro handles this through nullable fields, default values, and type coercion rules. When a producer adds a field with a default value, old consumers see the default; new consumers see the actual value. When a consumer expects a field the producer hasn't added yet, the default fills the gap. This matters because streaming pipelines have no "deployment window"—data continuously flows through multiple systems that may update at different times.

The key principle: *never remove fields without defaults, never change types without coercion rules, always provide sensible defaults for new fields.* This keeps producers and consumers loosely coupled in time.

## Practice

**Problem:** Your `job_postings_fact` table is consumed by three services. Service A is running old code. You need to add a `job_seniority_level` field and rename `job_work_from_home` to `job_remote_eligible` without breaking Service A.

```sql
-- Old schema (what Service A expects)
CREATE TABLE job_postings_fact_v1 (
    job_id INT,
    job_title_short VARCHAR,
    salary_year_avg DECIMAL,
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR
);

-- New schema (what Service B/C produce)
-- Add new field with default, keep old field for backward compatibility
CREATE TABLE job_postings_fact_v2 (
    job_id INT,
    job_title_short VARCHAR,
    salary_year_avg DECIMAL,
    job_work_from_home BOOLEAN,  -- keep for backward compatibility
    job_remote_eligible BOOLEAN DEFAULT FALSE,  -- new field, forward compatible
    job_seniority_level VARCHAR DEFAULT 'UNSPECIFIED',  -- new field, forward compatible
    job_posted_date DATE,
    job_location VARCHAR
);

-- Service A (old code) reads v2 data: ignores new fields, sees old fields with defaults for missing
-- Service B (new code) reads v2 data: sees all fields
-- Transition: map old boolean to new field via view or transform
CREATE VIEW job_postings_fact AS
SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_remote_eligible AS job_work_from_home,  -- backward-compatible alias
    job_remote_eligible,
    job_seniority_level,
    job_posted_date,
    job_location
FROM job_postings_fact_v2;
```

## Notes

- **Mistake: removing fields without a deprecation period.** Always keep old fields for 2–3 schema versions, communicating removal dates to downstream teams.
- **Mistake: changing type without understanding Avro coercion.** Some type upgrades (int → long) work; others (string → int) silently fail. Test coercion paths explicitly.
- **Adjacent: schema registry.** Confluent Schema Registry or similar enforces compatibility rules at publish time, preventing incompatible schemas from entering the topic.
- **Adjacent: idempotent consumers.** Even with backward compatibility, design consumers to handle missing or duplicate fields gracefully.
- **Revisit: union types.** Avro unions (nullable fields) are the primary tool for adding optional fields; understand their serialization overhead and when to use `["null", "type"]` vs. defaults.
