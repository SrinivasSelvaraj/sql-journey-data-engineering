---
date: 2026-12-18
phase: streaming
topic: Source parallelism: topic partition count strategy
---

# Source parallelism: topic partition count strategy

*Streaming and distributed processing*

## Concept

Source parallelism refers to the degree to which a Kafka topic's partitions can be processed in parallel by downstream consumers. The partition count determines the maximum parallelism of your data pipeline—you cannot have more parallel tasks than partitions. When ingesting job posting events into Kafka, if you create a topic with only 1 partition, only 1 consumer can read from it at a time, regardless of how many worker nodes you deploy in your Flink or Spark cluster. Without adequate partitions, you create a bottleneck where expensive compute resources sit idle.

The partition count strategy requires balancing three concerns: expected throughput (events/sec), desired parallelism level (number of consumer tasks), and partition rebalancing cost during scaling. A topic with too few partitions cannot scale horizontally and becomes a single point of contention. Too many partitions increases metadata overhead in the broker and consumer groups, and makes rebalancing slower. The partition count should roughly match your target parallelism, typically set at or slightly above your expected number of parallel consumer instances.

## Practice

**Problem:** Your data platform ingests 50,000 job posting events per second during peak hours. Your Flink cluster has 10 worker nodes available, and each job posting event must be enriched with historical salary data by `job_id`. Without correct partitioning, job postings for the same role scatter across consumer tasks, breaking join logic and creating duplicate state.

**Solution:**

```sql
-- Create topic with partition count aligned to parallelism + headroom
CREATE TOPIC job_postings_events (
  PARTITIONS 15,  -- 10 workers + 5 for headroom/rebalancing
  REPLICATION_FACTOR 3
);

-- Partition by job_id to ensure same job always goes to same partition/task
-- (Kafka producer must set key = job_id; Flink uses job_id as join key)

-- Consumer group scales to 10 tasks:
-- flink run --parallelism 10 enrichment_job.jar

-- Monitor: if consumer lag grows despite available partitions,
-- increase parallelism. If partition count < parallelism, add partitions:
ALTER TOPIC job_postings_events SET PARTITIONS 20;
```

## Notes

- **Partition count is immutable after creation** in most systems; plan for 1.5–2× expected parallelism to avoid costly repartitioning later.
- **Key selection determines distribution**: if you don't set a key (or use null), Kafka round-robins events across partitions, making stateful joins impossible; always partition by the join/grouping column.
- **Rebalancing latency** grows with partition count; moving from 100 to 1,000 partitions can add 10–60 seconds of stop-the-world pause per rebalance—size accordingly.
- **Adjacent topics:** consumer group lag monitoring (how far behind consumers are relative to producer), and watermarking in event time semantics (managing late-arriving events across shuffled partitions).
- **Revisit periodically:** as throughput patterns change, audit actual throughput per partition and adjust parallelism; under-parallelized pipelines waste infrastructure.
