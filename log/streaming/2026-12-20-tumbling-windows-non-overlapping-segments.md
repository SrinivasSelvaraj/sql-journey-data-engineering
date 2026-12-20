---
date: 2026-12-20
phase: streaming
topic: Tumbling windows: non-overlapping segments
---

# Tumbling windows: non-overlapping segments

*Streaming and distributed processing*

## Concept

A tumbling window divides a continuous stream into fixed-size, non-overlapping time buckets. Each event belongs to exactly one window; once a window closes, no new data can be added to it. For example, a 1-hour tumbling window on events arriving at 14:32, 14:47, and 15:15 would place the first two in the [14:00–15:00) bucket and the third in [15:00–16:00).

Tumbling windows matter when you need periodic aggregations that don't repeat or overlap—daily revenue totals, hourly error counts, or weekly user cohorts. Without them, you either collapse all historical data into one aggregate (losing time dimension) or manually partition by date/hour (error-prone and inflexible).

The key challenge in streaming contexts is *late arrival*: an event timestamped 14:30 may not reach your system until 15:45. Tumbling windows force you to decide: do you wait for a grace period, discard late data, or use a separate "late arrivals" sink? This decision directly impacts correctness and latency trade-offs.

## Practice

**Problem:** Calculate the average salary and count of job postings per week (Monday–Sunday, UTC) for remote work positions. Handle late-arriving records by allowing a 2-day grace period after window close.

```sql
WITH tumbled AS (
  SELECT
    DATE_TRUNC('week', job_posted_date)::DATE AS window_start,
    DATE_TRUNC('week', job_posted_date)::DATE + INTERVAL '7 days' AS window_end,
    job_id,
    salary_year_avg,
    job_posted_date,
    CURRENT_TIMESTAMP AS arrival_time
  FROM job_postings_fact
  WHERE job_work_from_home = TRUE
)
SELECT
  window_start,
  window_end,
  COUNT(DISTINCT job_id) AS posting_count,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  CASE 
    WHEN CURRENT_TIMESTAMP > window_end + INTERVAL '2 days' THEN 'closed'
    ELSE 'open'
  END AS window_status
FROM tumbled
GROUP BY window_start, window_end
ORDER BY window_start DESC;
```

## Notes

- **Late-arrival trap:** Rerunning the same tumbling window query hours later may yield different results if grace periods overlap. Use watermarks or arrival_time logic to track window finality.
- **Off-by-one boundaries:** Ensure consistency in whether windows are inclusive/exclusive at edges (e.g., [00:00, 01:00) vs. [00:00, 01:00]). Mixing conventions across pipelines causes silent data loss.
- **Relates to:** Sliding windows (overlapping), session windows (event-driven boundaries), and watermarking strategies—each solves different ordering and lateness problems.
- **Skew and hotspots:** If many events land in one window (e.g., midnight batch jobs), a single tumbling window aggregation becomes a bottleneck; consider pre-aggregation or salting keys.
- **State management:** In distributed systems, track which windows have been finalized to avoid re-emitting partial results; this is essential for exactly-once semantics.
