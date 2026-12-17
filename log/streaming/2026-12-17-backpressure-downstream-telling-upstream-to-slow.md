---
date: 2026-12-17
phase: streaming
topic: Backpressure: downstream telling upstream to slow
---

# Backpressure: downstream telling upstream to slow

*Streaming and distributed processing*

## Concept

Backpressure is the mechanism by which a slow downstream consumer signals to an upstream producer to reduce or pause the rate of data arrival. In streaming systems, data arrives continuously and unpredictably—if a producer generates events faster than a consumer can process them, the consumer's queue grows unbounded, memory fills, and the system crashes. Without backpressure, you have no way to tell the producer "slow down, I'm still processing."

Backpressure matters most when producer and consumer operate at different speeds: a high-volume Kafka topic flowing into a heavy aggregation job, or millions of IoT sensor events queued for real-time ML inference. Without it, the consumer drowns in a backlog and either OOMs or silently drops messages. With it, the producer throttles automatically, maintaining a healthy queue depth and preventing cascading failures across the pipeline.

In practice, most modern streaming frameworks (Kafka, Pulsar, Flink, Spark Streaming) implement backpressure by having the consumer control its fetch rate or the framework controlling batch size. If you use naive polling or manual message pulling without respecting system capacity, you bypass backpressure entirely and reintroduce the risk of overload.

## Practice

**Problem:** A job posting ingestion stream from Kafka produces 50,000 events/second, but your enrichment job (joining with salary history and location lookup) can only process 5,000 events/second. The queue grows to millions of records within minutes. Write a consumer that respects backpressure.

```sql
-- Pseudo-code showing consumer-driven backpressure pattern
-- In practice, implemented via Kafka consumer groups and max.poll.records

SELECT 
    job_id,
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location
FROM job_postings_fact
WHERE 
    -- Consume only as many records as the downstream can handle
    -- Kafka consumer fetches batch_size = 1000 (not 50000)
    -- and respects fetch.max.bytes and session.timeout.ms
    job_posted_date >= CURRENT_DATE - INTERVAL 1 HOUR
ORDER BY job_posted_date DESC
LIMIT 1000;  -- Explicit batch limit enforces backpressure
```

**Solution approach:** Set `max.poll.records=1000` and `fetch.max.bytes=5242880` in your Kafka consumer config, ensuring the consumer only pulls what it can process within `session.timeout.ms`. The broker automatically pauses partition assignment if the consumer falls too far behind, forcing the producer to wait. For Flink/Spark, use `maxRatePerPartition` and `minPartitions` to limit throughput at the source.

## Notes

- **Mistake:** Polling without limits (fetching 50K records at once) floods memory; always set explicit batch sizes and honor them in your processing loop.
- **Mistake:** Ignoring consumer lag metrics; monitor offset lag in Kafka—if it grows continuously, backpressure isn't working and you need to scale consumers or optimize the enrichment query.
- **Adjacent topic:** Flow control differs from backpressure; flow control is about retries and circuit breakers within a request, while backpressure is about the rate at which data enters the system.
- **Adjacent topic:** Relate to idempotency—if backpressure causes retries or replays, your transformations must be idempotent to avoid duplicate job posting records.
- **Revisit:** Test backpressure under chaos; simulate downstream slowness (e.g., add `SLEEP()` to enrichment query) and verify that Kafka lag stabilizes rather than growing unbounded.
