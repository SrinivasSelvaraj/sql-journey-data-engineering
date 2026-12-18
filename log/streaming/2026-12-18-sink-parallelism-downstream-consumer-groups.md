---
date: 2026-12-18
phase: streaming
topic: Sink parallelism: downstream consumer groups
---

# Sink parallelism: downstream consumer groups

*Streaming and distributed processing*

## Concept

Sink parallelism refers to how many parallel instances of a downstream consumer (or sink operator) can process records independently from a source stream. In distributed streaming systems like Kafka or Flink, a single topic or stream partition can be consumed by multiple consumer instances running in parallel, each handling a subset of records. Without proper sink parallelism configuration, a single consumer becomes a bottleneck—even if your source produces data faster than one instance can consume, you cannot scale horizontally. The number of parallel instances is typically bounded by the number of partitions; if you have 10 partitions but only 3 consumer instances, 7 partitions sit idle or are handled sequentially.

When sink parallelism matters most: (1) when downstream latency is critical and a single consumer cannot keep up, (2) when your sink is I/O-bound (database writes, API calls) and benefits from concurrent requests, and (3) when you need fault tolerance—if one consumer dies, others continue processing. Without it, your pipeline becomes synchronous and fragile. For example, if you're writing job postings to a data warehouse and a single writer can only handle 1,000 records/sec but your stream produces 10,000 records/sec, records will back up in the queue regardless of upstream speed.

## Practice

**Problem:** You're ingesting job postings into a warehouse in real time. The source topic has 6 partitions, and each record requires a database INSERT plus an enrichment call to an external API (average 50ms per record). A single consumer instance can only process ~20 records/sec. Your target is to ingest 100 records/sec without backlog. How many consumer instances do you need, and how should you configure parallelism?

```sql
-- Configuration for Kafka consumer group (e.g., Flink or Kafka Streams)
-- Set parallelism to match partition count for optimal distribution

CREATE CONSUMER GROUP job_postings_sink WITH (
  num_consumers = 6,
  partition_assignment = 'RoundRobin'
);

-- Each consumer handles 1 partition; with 50ms per record and 6 parallel writers:
-- 6 consumers × 20 records/sec = 120 records/sec throughput
-- This exceeds your 100 records/sec target

-- If using Flink, configure:
-- parallelism = 6 (matches partition count)
-- sink_parallelism = 6 (parallel write operations)

INSERT INTO job_postings_warehouse
SELECT job_id, job_title_short, salary_year_avg, 
       job_work_from_home, job_posted_date, job_location,
       current_timestamp() as ingested_at
FROM job_postings_fact
WHERE job_posted_date >= current_date - interval '1 day'
-- Runs with 6 parallel instances, each writing its partition's records
```

## Notes

- **Partition count bottleneck**: You cannot have more effective sink parallelism instances than source partitions without causing uneven load—extra instances will sit idle. Repartition upstream if needed.
- **Backpressure vs. parallelism**: Parallelism prevents backpressure buildup by distributing work; monitoring queue depth tells you if you need more instances.
- **Stateful sinks complicate scaling**: If your sink maintains state (e.g., deduplication, windowing), adding parallelism requires careful state management; consider keyed partitioning.
- **Consumer group rebalancing**: Adding/removing consumers triggers a rebalance, causing temporary processing stalls—plan scaling changes during low-traffic windows.
- **Adjacent topics**: Resource allocation (CPU, memory per instance), exactly-once semantics (how parallelism interacts with idempotent writes), and monitoring lag per partition (reveals uneven distribution).
