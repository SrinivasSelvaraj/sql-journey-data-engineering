---
date: 2026-12-20
phase: streaming
topic: Process function: custom stateful logic
---

# Process function: custom stateful logic

*Streaming and distributed processing*

## Concept

Process functions enable custom, stateful transformations on streaming data by maintaining state across events within time windows or session boundaries. Unlike simple map operations, they let you accumulate facts—counts, sums, deduplications, or complex business logic—while processing an unbounded stream. This matters because real-world data arrives out of order and with delays; a process function lets you hold intermediate results, correlate late-arriving events with earlier ones, and emit results only when you have enough context.

Without process functions, you're forced into stateless transformations (map, filter) or rigid windowing (tumbling, sliding). This breaks when you need to: detect job posting trends that depend on historical salary patterns, deduplicate duplicate postings by job_id across disorder, or trigger alerts based on accumulated conditions (e.g., "if 3+ remote jobs posted in one hour"). You'd either lose information or build fragile workarounds that don't scale.

Process functions abstract away the complexity of managing keyed state in distributed systems. They handle serialization, fault tolerance via checkpointing, and ensure exactly-once semantics—so your stateful logic runs correctly even if workers fail and restart.

## Practice

**Problem:** Track the average salary for each job title over a 1-hour sliding window, but only emit a result once you've seen at least 3 postings. Reject duplicates by job_id.

```sql
WITH deduplicated AS (
  SELECT DISTINCT ON (job_id) 
    job_id, job_title_short, salary_year_avg, job_posted_date
  FROM job_postings_fact
  ORDER BY job_id, job_posted_date DESC
),
windowed_agg AS (
  SELECT
    job_title_short,
    COUNT(*) as posting_count,
    AVG(salary_year_avg) as avg_salary,
    TUMBLE_START(job_posted_date, INTERVAL '1' HOUR) as window_start
  FROM deduplicated
  GROUP BY job_title_short, TUMBLE(job_posted_date, INTERVAL '1' HOUR)
  HAVING COUNT(*) >= 3
)
SELECT
  window_start,
  job_title_short,
  posting_count,
  ROUND(avg_salary, 2) as avg_salary
FROM windowed_agg
ORDER BY window_start, job_title_short;
```

*(Note: In stream processors like Flink/Kafka Streams, this would be a `KeyedProcessFunction` or `ProcessWindowFunction` that maintains a `ValueState<Set<JobId>>` for dedup and emits only when count threshold is met.)*

## Notes

- **State size risk:** Process functions hold state in memory per key. If job_title_short has millions of unique values or your window never closes, state grows unbounded—use state TTL and size limits.
- **Out-of-order handling:** Process functions alone don't fix disorder; pair them with allowed lateness, watermarks, or session windows to decide when to finalize results.
- **Exactly-once semantics:** Relies on checkpointing; ensure your sink is idempotent (or transactional) to avoid duplicates if recovery occurs.
- **Adjacent topics:** Understand window types (tumbling, sliding, session) before process functions; also study state backends and queryable state for operational debugging.
- **Common mistake:** Assuming process functions are always cheaper than windowed aggregations—they're more flexible but often slower; use windows first unless you need custom triggering logic.
