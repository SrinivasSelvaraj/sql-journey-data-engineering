---
date: 2026-12-16
phase: streaming
topic: Queryable state: accessing intermediate results
---

# Queryable state: accessing intermediate results

*Streaming and distributed processing*

## Concept

Queryable state is the ability to access intermediate results and aggregations that have been computed during stream processing, without waiting for the stream to end or requiring a separate batch job. In a streaming context, state is typically maintained in an in-memory or persistent store (like RocksDB, Redis, or a state backend) that tracks running counts, sums, windows, or joined records. Without queryable state, you lose visibility into what has been computed so far—you can only see final results after some arbitrary trigger, making real-time monitoring and debugging nearly impossible. This matters most when you need to answer questions like "how many jobs have been posted in the last hour?" or "what is the current average salary for data engineers?" *while the stream is still running*, not after it completes.

Queryable state solves the gap between event-driven processing and interactive analytics. Stream processors like Apache Flink expose queryable state APIs that let external applications query the internal state store synchronously, treating intermediate aggregations as a quasi-database. Without this capability, you either resort to materializing results to an external system (adding latency and infrastructure), or you blind-fold yourself to what's happening mid-stream.

## Practice

**Problem:** You are processing a stream of job postings in real-time. You want to answer the question "What is the current rolling average salary for remote positions posted in the last 24 hours?" at any moment, without having to wait for a batch window to close or recompute from scratch.

```sql
-- Flink SQL with queryable state pattern (pseudo-code for concept)
CREATE TABLE job_postings_stream (
  job_id STRING,
  job_title_short STRING,
  salary_year_avg DECIMAL(10, 2),
  job_work_from_home BOOLEAN,
  job_posted_date TIMESTAMP(3),
  job_location STRING,
  WATERMARK FOR job_posted_date AS job_posted_date - INTERVAL '5' SECOND
) WITH (
  'connector' = 'kafka',
  'topic' = 'jobs'
);

-- Define queryable state: rolling 24-hour average for remote roles
CREATE VIEW remote_salary_state AS
SELECT
  job_title_short,
  COUNT(*) as posting_count,
  AVG(salary_year_avg) as avg_salary,
  MAX(job_posted_date) as last_posted
FROM job_postings_stream
WHERE job_work_from_home = true
  AND job_posted_date > CURRENT_TIMESTAMP - INTERVAL '24' HOUR
GROUP BY job_title_short;

-- External application queries this state synchronously:
-- queryableStateClient.getState("remote_salary_state")
--   .where(job_title_short = "Data Engineer")
```

The view maintains running aggregations that can be queried on-demand; the state store backs this without requiring a sink.

## Notes

- **Common mistake:** Confusing queryable state with result materialization—materializing to Kafka/database on every micro-batch is expensive and not the same as exposing internal state directly.
- **State backend choice matters:** RocksDB is fast but local to one task manager; external stores (Redis) add latency but are queryable across the cluster.
- **Watermarks and late data:** Queryable state reflects what has been seen so far; late-arriving events may not appear in state queries immediately if they fall behind the watermark.
- **Connects to:** State management, exactly-once semantics, and checkpoint recovery—queryable state is only reliable if the underlying state backend is durable and consistent.
- **Revisit:** How to co-partition state queries with stream tasks to avoid network bottlenecks, and how to handle state expiration (TTL) for long-running streams.
