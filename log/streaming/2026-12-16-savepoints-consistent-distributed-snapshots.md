---
date: 2026-12-16
phase: streaming
topic: Savepoints: consistent distributed snapshots
---

# Savepoints: consistent distributed snapshots

*Streaming and distributed processing*

## Concept

A savepoint is a consistent distributed snapshot of an entire streaming system's state at a specific logical point in time. It captures the positions of all input sources, operator states, and pending outputs simultaneously, allowing a system to resume processing from that exact moment after a failure. Without savepoints, a distributed streaming job cannot distinguish between "already processed" and "lost in transit"—retrying from the beginning causes duplicates, while skipping ahead loses data.

Savepoints matter most when your pipeline processes unbounded streams where late arrival and out-of-order events are normal. Consider a job posting ingestion pipeline: if a worker crashes mid-aggregation, you need to replay exactly the right subset of events to the right operator instances, not restart from the stream beginning (duplicates) or guess where you left off (gaps). Savepoints enforce a contract: every record is processed *exactly once*, not *at most once* or *at least once*.

Without consistent snapshots, distributed state becomes unrecoverable. If one operator checkpoints its state while another hasn't, a failure leaves you with a stale view of aggregate windows, join state, or deduplication buffers. The entire system must freeze momentarily (or use barrier coordination) to ensure all operators see the same logical cut-line across the streaming DAG.

## Practice

**Problem:** You ingest job postings from two Kafka topics (US postings, remote postings) and maintain a tumbling window that counts average salary per job title per hour. A worker crashes mid-window. How do you resume without double-counting or losing salary data?

```sql
-- Pseudo-code for savepoint-aware streaming job (Flink-style)

CREATE JOB count_avg_salary_by_title AS
SELECT
  TUMBLE_START(job_posted_date, INTERVAL '1' HOUR) AS window_start,
  job_title_short,
  COUNT(*) AS posting_count,
  AVG(salary_year_avg) AS avg_salary
FROM (
  SELECT job_id, job_title_short, salary_year_avg, job_posted_date FROM kafka_us_postings
  UNION ALL
  SELECT job_id, job_title_short, salary_year_avg, job_posted_date FROM kafka_remote_postings
)
GROUP BY
  TUMBLE(job_posted_date, INTERVAL '1' HOUR),
  job_title_short;

-- Restart from savepoint: system rewinds both Kafka offsets + rehydrates window state
-- Records between last savepoint and crash are replayed; duplicates are suppressed by window ID.
RESTORE JOB count_avg_salary_by_title FROM SAVEPOINT '/checkpoints/sp-2024-01-15-14-32-45';
```

The savepoint stores: (1) current offset in both Kafka topics, (2) in-flight window aggregates (partial sums, counts), (3) watermark progress. On restore, the job replays events from both topics starting at saved offsets, feeds them into the same window state, and produces results only once per window close.

## Notes

- **Savepoint vs. checkpoint:** Checkpoints are automatic, frequent, internal; savepoints are manual, durable snapshots meant for planned recovery or job version updates. Confusing them leads to incomplete state retention.
- **Barrier coordination:** All parallel instances must acknowledge they've seen the barrier token before the snapshot is considered complete; a straggler blocks progress and can trigger timeout failures.
- **State backends matter:** Savepoints stored only in TaskManager memory are lost on cluster shutdown. Use RocksDB or external state backends (S3, HDFS) for durability across deployments.
- **Idempotent sinks are non-negotiable:** Even with perfect savepoints, sinks must deduplicate on replay (write-deduplicate pattern, transactional updates to target table with unique constraints).
- **Related:** watermarks (logical time), state expiration (TTL), two-phase commit, exactly-once semantics (EOS), and distributed consensus algorithms underpin savepoint correctness.
