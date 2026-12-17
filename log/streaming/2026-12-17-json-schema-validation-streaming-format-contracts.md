---
date: 2026-12-17
phase: streaming
topic: JSON schema validation: streaming format contracts
---

# JSON schema validation: streaming format contracts

*Streaming and distributed processing*

## Concept

JSON schema validation in streaming contexts establishes a contract between producers and consumers before data enters the pipeline, preventing silent corruption and downstream failures. Unlike batch processes where schema mismatches are caught at read time, streaming systems process data continuously—a malformed record can poison hours of aggregation or trigger cascading failures across dependent services before detection.

Streaming format contracts define expected field types, required fields, nested structures, and allowed value ranges at the point of ingestion. Tools like Apache Avro, Protobuf, and JSON Schema enable schema evolution (adding optional fields, deprecating others) without breaking consumers. Without validation, a producer that suddenly sends `salary_year_avg` as a string instead of an integer will cause type coercion errors, NULLs, or silent data loss depending on your framework.

The critical difference from batch: in streaming, you cannot replay the entire dataset if validation fails mid-pipeline. Schema validation must happen at the boundary (Kafka topic, Pub/Sub subscription) before transformation, ensuring only conforming records enter the DAG.

## Practice

**Problem:** Job postings stream into Kafka. A downstream consumer calculates average salary by location, but producers occasionally omit `salary_year_avg` or send it as a string (e.g., `"$95000"`). Null values corrupt aggregations; type mismatches cause job failures.

```sql
-- Kafka topic schema (Avro)
{
  "type": "record",
  "name": "JobPosting",
  "fields": [
    {"name": "job_id", "type": "string"},
    {"name": "job_title_short", "type": "string"},
    {"name": "salary_year_avg", "type": ["null", "long"], "default": null},
    {"name": "job_work_from_home", "type": "boolean", "default": false},
    {"name": "job_posted_date", "type": "string", "logicalType": "date"},
    {"name": "job_location", "type": "string"}
  ]
}

-- Consumer validation in Flink/Spark Streaming
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_location,
  CAST(CURRENT_TIMESTAMP AS TIMESTAMP) AS processed_at
FROM job_postings_stream
WHERE salary_year_avg IS NOT NULL
  AND salary_year_avg > 0
  AND salary_year_avg < 1000000  -- detect outliers early
GROUP BY job_location
  HAVING COUNT(*) > 10;  -- filter low-volume locations
```

## Notes

- **Schema evolution misstep:** Adding a *required* field breaks all existing producers. Use `"default"` values or `["null", "type"]` unions to maintain backward compatibility.
- **Late validation is expensive:** Validate at ingestion (Kafka Connect, Confluent Schema Registry) rather than downstream—rejected records are cheaper to handle at the source.
- **Adjacent topics:** schema registry (Confluent, AWS Glue), Avro vs. Protobuf trade-offs, logical types (dates, decimals), dead-letter queues for failed records.
- **Common mistake:** conflating nullable fields with optional producers—always use unions `["null", "type"]` explicitly in Avro; silently coercing missing fields hides bugs.
- **Revisit when:** adding real-time alerting on schema violations, implementing multi-version schema support for gradual rollouts, or debugging silent data quality degradation.
