---
date: 2026-12-17
phase: streaming
topic: Schemaless messages: handling evolved data formats
---

# Schemaless messages: handling evolved data formats

*Streaming and distributed processing*

## Concept

Schemaless messages allow systems to handle data format changes without halting pipelines. Rather than enforcing a rigid schema at write-time, the schema evolves within the message itself (via self-describing formats like JSON, Avro with schema registry, or Protobuf) or is enforced lazily at read-time. This matters in streaming because data sources change unpredictably—a job posting service might add a `remote_work_policy` field, or deprecate `job_work_from_home`—and you cannot pause a stream to migrate schemas everywhere simultaneously.

Without schemaless handling, adding a new field upstream breaks downstream consumers immediately. Old producers and new producers collide in the same topic. You are forced into rigid compatibility modes or costly coordination windows. Schemaless designs let old and new code coexist: a schema registry tracks versions, readers ignore unknown fields, and writers include metadata. The pipeline remains live while schema debts accumulate and are paid down asynchronously.

The tradeoff is complexity: you need tooling to track schema lineage, validate compatibility rules (forward, backward, transitive), and handle null/default values. Schemaless is not "no schema"—it is schema-on-read with versioning and negotiation baked in.

## Practice

**Problem:** Your `job_postings_fact` table is consumed by three services. A new upstream source begins emitting `job_posting_salary_currency` (defaulting to `USD`) and `job_posting_benefits_json` (a nested object). Existing consumers expect the old schema. How do you ingest both old and new messages into a Kafka topic without breaking the pipeline?

```sql
-- Use Avro + Schema Registry (Confluent pattern)
-- Producer registers new schema with BACKWARD compatibility:
{
  "type": "record",
  "name": "JobPosting",
  "fields": [
    {"name": "job_id", "type": "string"},
    {"name": "job_title_short", "type": "string"},
    {"name": "salary_year_avg", "type": ["null", "int"], "default": null},
    {"name": "job_work_from_home", "type": ["null", "boolean"], "default": null},
    {"name": "job_posted_date", "type": ["null", "string"], "default": null},
    {"name": "job_location", "type": ["null", "string"], "default": null},
    -- NEW FIELDS with defaults, so old readers ignore them:
    {"name": "job_posting_salary_currency", "type": "string", "default": "USD"},
    {"name": "job_posting_benefits_json", "type": ["null", "string"], "default": null}
  ]
}

-- Consumer reads with schema resolution; old messages fill in defaults:
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location,
  COALESCE(job_posting_salary_currency, 'USD') as currency,
  job_posting_benefits_json
FROM kafka.job_postings
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 7 DAY;

-- Old producer continues sending old schema; registry allows both.
```

## Notes

- **Default values are mandatory:** Every new field must have a default; old messages will use it. Without defaults, old records become unreadable once a new schema is active.
- **Compatibility mode selection matters:** Backward compatibility (new schema reads old data) suits adding fields; forward compatibility (old schema reads new data) suits removing fields. Know which you need before registering.
- **Null-safety in unions:** Use `["null", "type"]` to allow optional fields; this forces explicit handling downstream and prevents silent data loss.
- **Schema registry is a bottleneck:** Schema validation and caching happen at the registry; network latency and registry downtime can stall producers. Use local caching and circuit breakers.
- **Connects to:** schema versioning strategies, dead-letter queues for incompatible messages, monitoring schema drift, and testing schema migrations before production rollout.
