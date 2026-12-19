---
date: 2026-12-19
phase: streaming
topic: Interval joins: time-bounded event correlation
---

# Interval joins: time-bounded event correlation

*Streaming and distributed processing*

## Concept

An interval join correlates events from two streams based on their temporal proximity rather than exact timestamp equality. Instead of matching records only when timestamps are identical, interval joins define a time window—typically expressed as "within X seconds/minutes of each other"—and emit a result for every pair of events satisfying that constraint. This is essential in streaming because real-world events (user clicks, sensor readings, job postings and applications) rarely arrive synchronized; a job posting and application might be causally related even if they don't occur in the same millisecond.

Without interval joins, you lose the ability to reason about causality and correlation in asynchronous systems. You'd either miss legitimate relationships by requiring exact timestamp matches, or you'd have to buffer unbounded history and perform expensive outer joins, consuming memory and latency budgets. Interval joins are the streaming equivalent of a time-window join: they enforce a bounded state size and produce results promptly as new events arrive on either stream.

## Practice

**Problem:** Correlate job postings with applications to find how many applications arrive within 7 days of a posting. For each posting, emit a count of applications received in the [posting_date, posting_date + 7 days] window. Use two event streams: `postings` (job_id, job_posted_date) and `applications` (job_id, application_date, applicant_id).

```sql
SELECT
  p.job_id,
  p.job_posted_date,
  COUNT(a.applicant_id) AS applications_within_7_days
FROM postings p
LEFT JOIN applications a
  ON p.job_id = a.job_id
  AND a.application_date >= p.job_posted_date
  AND a.application_date <= p.job_posted_date + INTERVAL '7' DAY
GROUP BY p.job_id, p.job_posted_date;
```

In a streaming engine like Flink or Kafka Streams, you'd use a co-process function or interval join operator that maintains state windows for both streams, emitting results as applications arrive and the window closes.

## Notes

- **State explosion:** Always bound your interval window tightly; a 365-day window on high-volume streams can exhaust memory. Balance business need with operational feasibility.
- **Late arrivals:** Events often arrive out-of-order; set a grace period (allowed lateness) and decide whether to update previous results or discard late events.
- **Relates to:** watermarks (how the system knows a window is "complete"), sessionization (variable-length windows), and event-time vs. processing-time semantics.
- **Off-by-one traps:** Decide whether bounds are inclusive or exclusive (`<=` vs. `<`) and whether you want [start, end) or (start, end]—ambiguity causes silent correctness bugs.
- **Revisit:** How your streaming framework implements interval joins (e.g., Flink's `IntervalJoin` vs. manual state management); different backends have different memory and latency trade-offs.
