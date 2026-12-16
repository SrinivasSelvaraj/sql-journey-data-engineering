---
date: 2026-12-16
phase: streaming
topic: Allowed lateness: late data tolerance windows
---

# Allowed lateness: late data tolerance windows

*Streaming and distributed processing*

## Concept

Allowed lateness is a configurable time window that tells a streaming processor to wait for and accept data arriving after the watermark has passed. Without it, any record that arrives after the system marks an event-time window as "complete" gets dropped—a severe data loss problem in real systems where network delays, retries, and out-of-order delivery are common.

In practice, you set an allowed lateness duration (e.g., 1 hour, 1 day) based on your SLA and infrastructure. A job posting ingestion system might tolerate 24 hours of lateness because posting timestamps can lag behind ingestion. If you set it to zero and a record arrives 2 hours late due to Kafka consumer lag, it silently disappears; if you set it to 24 hours and the record arrives within that window, it triggers a late pane and updates your aggregations.

Without allowed lateness, you must either discard late data (acceptable for telemetry, catastrophic for financial transactions) or buffer indefinitely (which defeats the purpose of streaming). The window is your safety valve: define what "too late" means for your domain.

## Practice

**Problem:** You're computing daily salary statistics by job location. A posting with `job_posted_date = 2024-01-15` arrives at the processor at 2024-01-16 23:50 UTC, after the 2024-01-15 window should have closed. Without allowed lateness, this salary figure is lost. Define a solution using 24-hour allowed lateness.

```sql
-- Pseudo-code for Apache Flink / Beam-style streaming aggregation
SELECT
  job_location,
  DATE(job_posted_date) AS posting_day,
  COUNT(*) AS job_count,
  AVG(salary_year_avg) AS avg_salary,
  MAX(salary_year_avg) AS max_salary
FROM job_postings_fact
GROUP BY
  job_location,
  TUMBLE(job_posted_date, INTERVAL '1' DAY)
EMIT
  EARLY ROW COUNT >= 10,          -- emit when 10 jobs posted
  ON TIME,                          -- emit at window boundary (00:00 UTC next day)
  ALLOWED LATENESS INTERVAL '1' DAY -- accept data up to 24h after window close
```

The `ALLOWED LATENESS` clause means: even if a record arrives on 2024-01-17, if its `job_posted_date` falls in the 2024-01-15 window, process it and emit an updated pane for that day. Without it, the same record would be sidelined into a dead-letter queue.

## Notes

- **Common mistake:** Confusing allowed lateness with watermark delay. The watermark is the system's confidence frontier; allowed lateness is how far *behind* the watermark you'll still accept data. Set them independently based on your infrastructure resilience (lateness) and aggregation completeness needs (watermark).

- **Interacts with:** session windows (where late data can merge sessions across time), panes (early/on-time/late), and watermark advancement strategies. Late data always triggers an extra output pane, so monitor downstream compute costs if lateness is very high.

- **Domain-specific calibration:** Financial transactions often use 0–5 minute lateness (strict SLA); user event analytics might tolerate hours; data warehouse backfills can use days. Measure your infrastructure's p99 delivery time and set lateness 1.5–2× that value.

- **State storage:** Allowed lateness keeps window state in the processor's RocksDB or equivalent. Very large windows + very long lateness = very large state. Trade-off between completeness and resource consumption.

- **Testing gap:** Easy to miss in unit tests because they use fake time. Always test with actual delay injection or historical replay to validate lateness tuning.
