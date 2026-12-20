---
date: 2026-12-20
phase: streaming
topic: Sliding windows: overlapping time aggregation
---

# Sliding windows: overlapping time aggregation

*Streaming and distributed processing*

## Concept

A sliding window aggregates data over a moving time interval, producing new results as fresh data arrives—without waiting for a fixed period to end. Unlike tumbling windows (non-overlapping), sliding windows overlap: a 7-day sliding window measured every 1 day produces 7 overlapping results at any point. This matters in streaming contexts because you need continuous, up-to-date aggregates (e.g., "average salary over the last 30 days, recalculated hourly") rather than discrete bucketed snapshots.

Sliding windows break when you either (1) wait for all historical data to arrive before computing results, losing real-time responsiveness, or (2) recompute the entire window from scratch each time, wasting CPU on redundant arithmetic. They're essential in distributed stream processors (Spark Structured Streaming, Kafka Streams, Flink) because late or out-of-order data can be incorporated into multiple overlapping windows simultaneously, and state must be efficiently maintained for only the active window interval.

## Practice

**Problem:** Calculate the rolling 7-day average salary and job count for each unique job title, with results updated daily. Only include work-from-home positions posted in the last 60 days.

```sql
WITH filtered_jobs AS (
  SELECT
    job_title_short,
    salary_year_avg,
    job_posted_date
  FROM job_postings_fact
  WHERE job_work_from_home = TRUE
    AND job_posted_date >= CURRENT_DATE - INTERVAL '60 days'
),
daily_windows AS (
  SELECT
    job_title_short,
    DATE(job_posted_date) AS window_date,
    AVG(salary_year_avg) AS avg_salary,
    COUNT(*) AS job_count
  FROM filtered_jobs
  GROUP BY job_title_short, DATE(job_posted_date)
)
SELECT
  job_title_short,
  window_date,
  ROUND(AVG(avg_salary) OVER (
    PARTITION BY job_title_short
    ORDER BY window_date
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
  ), 2) AS rolling_7day_avg_salary,
  SUM(job_count) OVER (
    PARTITION BY job_title_short
    ORDER BY window_date
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
  ) AS rolling_7day_job_count
FROM daily_windows
ORDER BY job_title_short, window_date DESC;
```

## Notes

- **State explosion:** holding 7 days of raw job records in memory per partition is expensive; pre-aggregate to daily summaries first, then window the aggregates.
- **Allowed lateness:** in true streaming, define how late a job posting can arrive and still update past windows (e.g., 2-day grace period); data beyond that triggers a correction or is dropped.
- **Confuse ROWS BETWEEN with RANGE BETWEEN:** ROWS counts physical rows; RANGE counts by value (e.g., timestamp intervals), which handles duplicate timestamps better in streaming contexts.
- **Connect to:** watermarks (signaling "no more data before X"), session windows (event-driven boundaries), and event time vs. processing time (timestamps in data vs. when processor sees them).
- **Revisit:** understand your stream processor's window assignment strategy; Spark defaults to tumbling, requiring manual ROWS BETWEEN for sliding; Flink/Kafka Streams have native sliding window operators that handle late data automatically.
