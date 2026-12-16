---
date: 2026-12-16
phase: streaming
topic: Stateful processing: keyed state management
---

# Stateful processing: keyed state management

*Streaming and distributed processing*

## Concept

Keyed state management assigns a persistent memory slot to each distinct key (e.g., user_id, job_id) within a streaming job, allowing you to aggregate, deduplicate, or enrich events without reprocessing history. Without it, each record arrives as an island—you lose context about what came before and cannot compute running totals, detect state changes, or join late-arriving events to their context.

The practical tension: streaming data is unbounded and unordered. A job posting might arrive out of sequence, or salary corrections might trickle in hours later. Keyed state lets you hold intermediate results (e.g., "the highest salary we've seen for this job_id") in a queryable, recoverable way. When the stream restarts after a failure, you replay from the last checkpoint and rebuild state from the event log, ensuring exactly-once semantics.

This matters most when you need to correlate events by an identifier, detect anomalies (salary spike for a job), or maintain a live view (active job count by location). Without keyed state, you're forced into batch windows or external databases, losing the responsiveness that makes streaming valuable.

## Practice

**Problem:** Track the maximum salary ever posted for each job_id, and emit an alert only when a new posting for that job exceeds the previous maximum by more than 20%.

```sql
-- Pseudo-code for a stream processor (Flink/Spark Structured Streaming pattern)
-- Input: stream of job_postings_fact events

SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  job_posted_date,
  CASE 
    WHEN salary_year_avg > MAX(salary_year_avg) OVER (
      PARTITION BY job_id 
      ORDER BY job_posted_date 
      ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
    ) * 1.2
    THEN 'SALARY_SPIKE_ALERT'
    ELSE NULL
  END AS alert_flag,
  MAX(salary_year_avg) OVER (
    PARTITION BY job_id 
    ORDER BY job_posted_date 
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS running_max_salary
FROM job_postings_fact
WHERE alert_flag IS NOT NULL
  OR ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY job_posted_date DESC) = 1
```

The key state here is the running maximum per job_id, held in memory and updated with each new event. Only events that break the threshold are emitted downstream.

## Notes

- **State size explosion:** Keyed state grows unbounded if keys are high-cardinality (every user_id ever seen). Set TTL (time-to-live) policies and monitor state backend memory.
- **Checkpoint vs. savepoint:** Understand the difference. Automatic checkpoints recover from crashes; savepoints are manual snapshots for upgrades. Both serialize keyed state.
- **Exactly-once illusion:** Keyed state gives you exactly-once *within the processor*. External side effects (writes to a database) still need idempotency or transactions to avoid duplication.
- **Connects to windowing:** Keyed state underlies all windowed aggregations (tumbling, sliding, session windows). Windows are time-scoped views of keyed state.
- **Revisit: State backends** (RocksDB vs. in-memory) and serialization overhead when state values are complex objects. These choices dominate latency and throughput at scale.
