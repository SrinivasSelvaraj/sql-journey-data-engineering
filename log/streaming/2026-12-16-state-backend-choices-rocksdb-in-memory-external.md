---
date: 2026-12-16
phase: streaming
topic: State backend choices: RocksDB, in-memory, external
---

# State backend choices: RocksDB, in-memory, external

*Streaming and distributed processing*

## Concept

State backends determine how Apache Flink (or similar stream processors) persist operator state during computation. In streaming, state is the memory holding aggregates, windows, deduplication sets, or join buffers—data that must survive task failures and checkpoint cycles. Without a state backend, your job loses intermediate results on any restart, forcing recomputation or data loss.

RocksDB is an embedded key-value store that spills to disk, allowing state larger than heap memory and providing durability. In-memory backends keep everything in RAM, offering low latency but limiting scale and fault tolerance. External backends (e.g., Redis, DynamoDB) offload state to remote systems, trading network latency for horizontal scalability and isolation from compute crashes.

Choosing the wrong backend causes either runaway memory consumption (in-memory on large aggregations), network bottlenecks (external on high-frequency updates), or slow recovery times (RocksDB on underprovisioned disk I/O). The decision hinges on state size, latency tolerance, failure frequency, and whether your infrastructure prefers embedded or distributed state management.

## Practice

**Problem:** A stream processor ingests job postings and maintains a 7-day rolling window of average salary by job title. The state can grow to 10 GB during peak hours. You need recovery time under 2 minutes and query latency under 500 ms per window update.

```sql
-- Flink SQL job configuration (conceptual)
CREATE TABLE job_postings (
    job_id BIGINT,
    job_title_short STRING,
    salary_year_avg DECIMAL(10, 2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location STRING,
    event_time TIMESTAMP(3),
    WATERMARK FOR event_time AS event_time - INTERVAL '5' SECOND
) WITH (
    'connector' = 'kafka',
    'topic' = 'postings',
    'format' = 'json'
);

-- State backend: RocksDB (spill to disk, checkpoint to blob store)
SET state.backend=rocksdb;
SET state.backend.rocksdb.checkpoint.dir=s3://my-bucket/flink-checkpoints;
SET state.checkpoints.dir=s3://my-bucket/flink-checkpoints;
SET state.backend.incremental.checkpoints=true;

-- Query: 7-day window aggregation (holds ~10 GB state)
SELECT
    TUMBLE_START(event_time, INTERVAL '1' DAY) as window_start,
    job_title_short,
    AVG(salary_year_avg) as avg_salary,
    COUNT(*) as posting_count
FROM job_postings
WHERE event_time >= CURRENT_TIMESTAMP - INTERVAL '7' DAY
GROUP BY
    TUMBLE(event_time, INTERVAL '1' DAY),
    job_title_short;
```

**Why RocksDB here:** 10 GB state exceeds typical heap sizes; disk spill + S3 checkpoints enable recovery in <2 min. Incremental checkpoints reduce overhead. Latency stays <500 ms because RocksDB's local disk I/O is faster than network round-trips to Redis.

## Notes

- **Checkpoint alignment matters:** RocksDB checkpoints are atomic snapshots; misaligned windows in distributed setups can delay state consistency. Use `execution.checkpointing.mode = EXACTLY_ONCE` to guarantee.
- **TTL and cleanup:** Set `StateTtlConfig` to auto-expire old entries (e.g., after 7 days). Without it, state grows unbounded even with windowing—a common silent killer.
- **Hybrid approaches exist:** Use in-memory for fast-path aggregates (<100 MB), RocksDB for large windows, and external stores only for cross-job state sharing (e.g., feature stores).
- **Checkpoint size ≠ state size:** State includes metadata and serialization overhead. Monitor actual checkpoint size in Flink UI; it often exceeds raw estimates by 20–40%.
- **Cold start penalty:** Restoring large RocksDB state from S3 is slow (minutes); pre-warm with a savepoint or run a catch-up window on replay if SLA demands <30 s startup.
