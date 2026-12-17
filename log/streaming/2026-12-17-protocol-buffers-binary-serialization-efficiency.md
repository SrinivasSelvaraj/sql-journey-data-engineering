---
date: 2026-12-17
phase: streaming
topic: Protocol buffers: binary serialization efficiency
---

# Protocol buffers: binary serialization efficiency

*Streaming and distributed processing*

## Concept

Protocol buffers are a language-agnostic binary serialization format that encodes structured data more compactly than JSON or CSV. Each field is tagged with a field number and wire type, allowing the deserializer to skip unknown fields without parsing them fully. This matters in streaming pipelines because every byte saved on the wire reduces network I/O, storage churn, and deserialization latency—critical when you're ingesting millions of events per second across distributed systems.

Without efficient serialization, streaming systems accumulate debt quickly: JSON bloat multiplies network costs at scale, deserialization becomes a CPU bottleneck, and schema evolution breaks older consumers. Protocol buffers use variable-length encoding for integers and optional fields cost nothing if absent, so a sparse event stream doesn't pay the price of a fixed schema. In Kafka topics or gRPC streams where the same message repeats billions of times, switching from JSON to protobuf can halve storage and cut consumer lag by 20–30%.

## Practice

**Problem:** You're streaming job posting updates through Kafka. The raw JSON payload is ~800 bytes per record. Your topic receives 50k events/sec, and you're storing 7 days of raw data. At current rates, you're paying for ~27 TB/week. Schema includes optional fields (job_work_from_home, job_location) that are often null. Design a protobuf schema and calculate the savings.

```protobuf
syntax = "proto3";

message JobPosting {
  int32 job_id = 1;
  string job_title_short = 2;
  int32 salary_year_avg = 3;
  bool job_work_from_home = 4;
  string job_posted_date = 5;
  string job_location = 6;
}
```

```
Estimated protobuf size: 120–150 bytes (job_id: 2–5 bytes, strings 30–80 bytes each, bool: 1 byte, absent fields: 0 bytes).
Weekly savings: (800 - 140 bytes) × 50k/sec × 604,800 sec/week ≈ 21 TB/week ≈ 78% reduction.
Kafka storage cost: 27 TB → 6 TB; network egress: proportional cut; deserialization: ~3–5× faster.
```

## Notes

- **Common mistake:** Storing the entire `.proto` definition in every message. Use a schema registry (Confluent, AWS Glue) to store schemas centrally and embed only a schema ID in each record.
- **Field numbering is permanent:** Once field 1 is assigned, never reassign it. Use numbers 1–15 for hot fields (they encode in 1 byte); higher numbers take 2 bytes.
- **proto3 vs proto2:** proto3 omits fields with default values (0, false, empty string) by default, further shrinking sparse data; proto2 requires explicit `optional`.
- **Connects to:** schema evolution (backward/forward compatibility), Avro (another binary format with schema registry integration), and Parquet (columnar binary format for batch data at rest).
- **Revisit:** How field defaults interact with nullable types; protobuf doesn't natively distinguish "field absent" from "field set to default"—use `google.protobuf.StringValue` wrappers for true optionality in proto3.
