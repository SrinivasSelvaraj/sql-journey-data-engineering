---
date: 2026-12-16
phase: streaming
topic: State TTL: garbage collecting abandoned keys
---

# State TTL: garbage collecting abandoned keys

*Streaming and distributed processing*

## Concept

State TTL (Time-To-Live) is a mechanism in stateful stream processors that automatically removes keys from state storage after a period of inactivity. In streaming systems where state can grow indefinitely—such as tracking user sessions, tracking job applications per posting, or deduplicating events—keys may never naturally expire. Without TTL, state memory bloats and eventually causes out-of-memory failures or severe performance degradation.

The critical moment TTL matters is when you have unbounded cardinality in your grouping key: if you group by `user_id` or `job_id`, and new unique values arrive constantly, the state store accumulates entries indefinitely. Without cleanup, a week-long job processing millions of daily events could fail on day 3 from memory pressure. TTL bridges the gap between logical correctness (keeping state "as long as needed") and operational reality (finite hardware).

## Practice

**Problem:** You're building a real-time aggregation that tracks the total number of applications per job posting and counts how many days each posting has been active. Job postings are never explicitly closed—they just stop receiving applications. Your state is growing unbounded because old job IDs accumulate. After 30 days with no new applications, a posting should be forgotten.

```sql
-- Flink SQL example with State TTL
CREATE TABLE job_postings_stream (
  job_id INT,
  job_title_short STRING,
  salary_year_avg DECIMAL(10, 2),
  event_time TIMESTAMP(3),
  WATERMARK FOR event_time AS event_time - INTERVAL '5' SECOND
) WITH (
  'connector' = 'kafka',
  'topic' = 'postings'
);

CREATE TABLE job_application_stats AS
SELECT
  job_id,
  job_title_short,
  COUNT(*) as total_applications,
  CURRENT_TIMESTAMP as last_updated
FROM job_postings_stream
GROUP BY job_id, job_title_short;

-- Enable state TTL in Flink configuration
-- state.backend.rocksdb.ttl.compaction.filter.enabled: true
-- pipeline.state-ttl: 2592000000  -- 30 days in milliseconds
-- After 30 days of no updates to a job_id group, that state is garbage collected
```

## Notes

- **Confusing TTL with watermarks:** TTL measures wall-clock or event-time inactivity of a *specific key*, not global progress; watermarks signal when late data can be dropped across all keys.
- **Tradeoff between accuracy and cost:** Shorter TTL saves memory but risks re-aggregating the same key twice if it reappears; longer TTL is safer but wastes space on truly abandoned keys.
- **State backend matters:** RocksDB with incremental checkpoints can compact TTL-expired entries asynchronously; in-memory backends may need explicit cleanup logic.
- **Monitor state size metrics:** Always expose state size and eviction counts; a sudden spike usually signals either misconfigured TTL or an unexpected surge in key cardinality.
- **Adjacent: Session windows and idle timeout patterns** both solve similar problems but differently—session windows group events close in time, while TTL removes state; use session windows for application logic, TTL for resource management.
