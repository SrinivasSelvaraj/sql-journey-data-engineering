---
date: 2026-12-18
phase: streaming
topic: Consumer lag: measuring processing backlog
---

# Consumer lag: measuring processing backlog

*Streaming and distributed processing*

## Concept

Consumer lag measures the delay between when a message is produced to a streaming topic and when a consumer processes it. In Kafka and similar systems, lag = latest offset in partition − current consumer offset. It directly reflects your processing backlog: high lag means events are piling up faster than you can consume them, while zero lag means you're keeping pace in real time.

Lag matters because it determines how fresh your downstream decisions are. A job posting platform with 10-minute lag might serve stale salary data or miss time-sensitive roles. Without monitoring lag, you won't know if your consumer crashed silently, got stuck on a poisoned message, or simply can't scale to incoming volume. It's the operational heartbeat of any streaming pipeline.

Breaking without it means you deploy a consumer, assume it's working, and discover six hours later that you've accumulated 2 million unprocessed messages—or worse, that your analytics dashboard has been frozen on stale data. Lag is your early warning system before data becomes inconsistent.

## Practice

**Problem:** You ingest job postings in real time to Kafka. Your consumer reads each posting and loads it into a fact table. You need to identify which job postings have not yet been processed (still in the consumer lag backlog).

```sql
-- Assuming you track consumer state in a metadata table:
-- consumer_offsets(topic, partition, consumer_group, current_offset, committed_at)
-- And Kafka broker partition metadata is available as a view:
-- kafka_partition_offsets(topic, partition, latest_offset)

SELECT 
  j.job_id,
  j.job_title_short,
  j.job_posted_date,
  kpo.latest_offset - co.current_offset AS messages_behind
FROM job_postings_fact j
INNER JOIN kafka_partition_offsets kpo 
  ON kpo.topic = 'job-postings'
LEFT JOIN consumer_offsets co 
  ON co.topic = 'job-postings' 
  AND co.partition = kpo.partition
  AND co.consumer_group = 'posting-loader'
WHERE (kpo.latest_offset - COALESCE(co.current_offset, 0)) > 0
ORDER BY messages_behind DESC
LIMIT 100;
```

## Notes

- **Lag ≠ latency:** Lag is the offset distance; latency is how long a single message takes end-to-end. High lag with low latency means you're processing fast but fell behind earlier.
- **Commit strategy matters:** If you commit offsets too early (before processing), lag looks good but you lose messages on crash. Commit after success, and lag will spike during failure recovery—both are correct behaviors.
- **Partition skew:** One partition may lag while others keep pace. Always segment lag monitoring by partition, not just by topic.
- **Rebalancing and cold starts:** Consumer group rebalancing and new consumer initialization can reset offset tracking; lag monitors should ignore transient spikes during these events.
- **Adjacent:** dead-letter queues (where do failed messages go?), consumer backpressure (how to slow down producers), and checkpoint/savepoint strategies in stateful streaming (e.g., Flink, Spark Streaming).
