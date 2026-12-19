---
date: 2026-12-19
phase: streaming
topic: Backlog sizing: storage for unprocessed messages
---

# Backlog sizing: storage for unprocessed messages

*Streaming and distributed processing*

## Concept

A backlog is unprocessed messages accumulating in a queue or buffer when ingestion rate exceeds processing rate. In streaming systems, messages arrive continuously and out of order; if your consumer can't keep pace, they stack up. Without deliberate backlog sizing, two failures occur: (1) memory exhaustion crashes the consumer, or (2) messages are silently dropped because the buffer is full, breaking data completeness guarantees.

Backlog sizing means allocating enough storage (in Kafka partitions, RabbitMQ queues, or cloud Pub/Sub topics) to absorb temporary surges without losing data, while monitoring depth to detect when processing is chronically slower than ingestion. It's not about infinite buffers—it's about right-sizing retention and alerting on growing lag so you catch bottlenecks before they become disasters.

Practical scenario: a job posting ingest stream receives 5,000 events/second during business hours but your SQL insert pipeline only handles 3,000/second. That 2,000/second gap compounds over hours. With no backlog strategy, either the queue fills and new postings get rejected, or the consumer process crashes under memory pressure. With backlog sizing, you provision for the peak surge (say, 1 hour at max rate = 18M events × avg message size) and alert when lag exceeds thresholds.

## Practice

**Problem:** Job postings stream into Kafka at variable throughput (peak 10k/min during US business hours). Your consumer batches 500 postings into warehouse inserts every 30 seconds. Plan backlog sizing: estimate partition retention, detect when lag is dangerous, and query to monitor lag.

```sql
-- 1. Estimate backlog size needed
-- Peak rate: 10,000 postings/min = 167/sec
-- Avg message size: ~1.2 KB (job_id, title, salary, location, date, etc.)
-- Safe backlog window: 2 hours (allow time to scale consumer)
-- Calculation: 167 msg/sec × 7200 sec × 1.2 KB = ~1.44 GB per partition

-- 2. Monitor consumer lag query
-- (Assumes Kafka metrics in a monitoring table)
SELECT 
  topic,
  partition,
  consumer_group,
  latest_offset,
  committed_offset,
  latest_offset - committed_offset AS lag_messages,
  ROUND(
    (latest_offset - committed_offset) * 1.2 / 1024 / 1024, 
    2
  ) AS lag_mb,
  CASE 
    WHEN (latest_offset - committed_offset) > 1000000 THEN 'CRITICAL'
    WHEN (latest_offset - committed_offset) > 500000 THEN 'WARNING'
    ELSE 'OK'
  END AS backlog_status,
  CURRENT_TIMESTAMP AS checked_at
FROM kafka_consumer_lag
WHERE topic = 'job_postings_stream'
ORDER BY lag_messages DESC;

-- 3. Alert threshold: if lag grows for 5+ minutes, page on-call
-- Set Kafka partition retention to 72 hours (time-based) or 10GB (size-based)
-- whichever is hit first
```

## Notes

- **Mistake: confusing lag with backlog.** Lag is distance behind head; backlog is total unprocessed queue depth. High lag with stable backlog = slow consumer. Growing backlog = ingestion outpacing processing.
- **Adjacent: consumer scaling and auto-scaling.** Backlog depth should trigger horizontal scaling decisions—add consumer replicas when lag > threshold for N minutes.
- **Storage vs. time retention tradeoff.** Kafka retention is usually both: 72 hours *or* 10 GB. For high-throughput streams like job postings, the size limit hits first; validate your numbers don't lose data before consumers recover.
- **Revisit: dead-letter queues.** When backlog mitigation fails (consumer crashes repeatedly), rejected messages need a DLQ. Without one, you lose those job postings entirely.
- **Connected: watermarking and late-arriving data.** Backlog sizing assumes eventual processing. Watermarks track how far behind the stream you've processed; they guide how long to hold state for late joins.
