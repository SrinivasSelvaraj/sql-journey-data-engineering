---
date: 2026-12-18
phase: streaming
topic: Throughput optimization: batching and compression
---

# Throughput optimization: batching and compression

*Streaming and distributed processing*

## Concept

Batching and compression are two complementary strategies for maximizing throughput in streaming pipelines. Batching groups multiple small events together before processing or transmitting them, reducing per-message overhead and allowing vectorized operations; compression reduces the byte size of batches in transit, cutting network I/O and storage costs. Together they transform a pipeline bottlenecked by context-switching and network latency into one capable of moving large volumes efficiently.

The tradeoff is **latency**. Waiting to accumulate 10,000 records before processing introduces delay; compression adds CPU overhead. Without deliberate batching, each event triggers individual serialization, network packets, and deserialization—wasteful at scale. Without compression, network bandwidth becomes the ceiling. In streaming systems where data "never stops arriving," batching and compression become non-optional: they determine whether your pipeline can keep up or falls behind and starts buffering indefinitely.

Practically: a Kafka consumer pulling 1 MB compressed batches processes vastly more events per second than one polling individual 1 KB messages. A streaming aggregation that buffers 5 seconds of events before writing to storage sees 10–100× better throughput than one committing after every event. The choice of batch size, compression codec (gzip, snappy, lz4), and flush interval directly impacts resource utilization and cost.

## Practice

**Problem:** Job postings stream in continuously to Kafka. You need to load them into a data warehouse but want to minimize API calls and network transfers. Write a batch-and-compress strategy that collects postings by location, flushes every 10 seconds or 5,000 records, and compresses before upload.

```sql
-- Pseudo-code for streaming batch-and-compress logic (Spark Structured Streaming example)

val jobPostings = spark
  .readStream
  .format("kafka")
  .option("kafka.bootstrap.servers", "localhost:9092")
  .option("subscribe", "job_postings")
  .load()

val parsed = jobPostings
  .select(from_json(col("value").cast("string"), schema).as("data"))
  .select("data.*")

val batched = parsed
  .groupBy(
    window(col("job_posted_date"), "10 seconds"),
    col("job_location")
  )
  .agg(
    collect_list(struct("*")).as("batch")
  )

batched
  .writeStream
  .format("parquet")
  .option("checkpointLocation", "/tmp/checkpoint")
  .option("path", "/warehouse/job_postings_batched")
  .trigger(processingTime("10 seconds"))
  .option("compression", "snappy")
  .start()
```

The window ensures time-bounded batches; `collect_list` groups records; `trigger(processingTime("10 seconds"))` enforces the flush interval; Parquet + snappy compression handles the write efficiently.

## Notes

- **Batch-size paradox:** Too small (100 records) and you gain little; too large (1M records) and latency explodes. Start at 1–10K and tune by monitoring end-to-end latency vs. throughput.
- **Compression trade-off:** Snappy is fast but weaker; gzip compresses better but slower. For streaming, snappy or lz4 often better; gzip best for cold storage. Profile with your data.
- **Backpressure blindness:** Aggressive batching masks downstream bottlenecks. If the warehouse can't ingest batches fast enough, buffers grow silently. Monitor queue depth and consumer lag.
- **Out-of-order gotcha:** Batching by time window can lose events if clock skew exists. Use event time + watermarks, not processing time, in distributed systems.
- **Related:** Exactly-once semantics (need idempotent writes or deduplication at batch level), micro-batching vs. true streaming, and buffer memory management in resource-constrained environments.
