---
date: 2026-12-18
phase: streaming
topic: Latency optimization: avoiding unnecessary buffering
---

# Latency optimization: avoiding unnecessary buffering

*Streaming and distributed processing*

## Concept

Unnecessary buffering in streaming systems accumulates data waiting for conditions that may never arrive or arrive much later than needed, inflating end-to-end latency. This happens when you collect events into windows, hold data pending joins that haven't materialized, or batch small amounts of data hoping more will arrive. In distributed processing, buffering is tempting—it feels safer and can improve throughput—but it directly opposes low-latency requirements.

The tension surfaces most sharply in real-time analytics: a dashboarding system that buffers 10 seconds of job postings to "fill out" a window will always lag by at least 10 seconds, even if the upstream producer sends data every 100ms. Without care, buffering hides under innocent names like "microbatching," "session windows," or "join grace periods," silently adding latency to every record.

The fix is aggressive: emit early, emit partial results, and emit often. Use tumbling windows with minimal duration, set join grace periods only as long as your SLA tolerates, and prefer immediate side-input lookups over waiting for broadcasted state. Measure the latency cost of each buffering decision explicitly.

## Practice

**Problem:** You have a streaming feed of job postings. You want to enrich each posting with the median salary for its job title category, calculated over the last 7 days. A naive approach buffers all 7 days of postings before computing and emitting results, delaying every new posting by up to 7 days.

```sql
-- Inefficient: waits for full 7-day window to close
SELECT 
  job_id,
  job_title_short,
  job_posted_date,
  salary_year_avg,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) 
    OVER (PARTITION BY job_title_short 
          ORDER BY job_posted_date 
          RANGE BETWEEN INTERVAL '7 days' PRECEDING AND CURRENT ROW) 
    AS median_salary_7d
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
-- Buffering hidden here: system must hold 7 days before sliding

-- Better: maintain a state store, emit immediately with current estimate
-- Pseudo-code for streaming context:
-- For each new posting:
--   1. Retrieve approximate median for job_title_short from state store (no wait)
--   2. Emit posting + median immediately
--   3. Asynchronously update state store median as new salary arrives
-- Grace period: 1 hour (allow late-arriving postings to update median)

WITH posting_with_median AS (
  SELECT 
    p.job_id,
    p.job_title_short,
    p.job_posted_date,
    p.salary_year_avg,
    s.median_salary_7d_current
  FROM job_postings_fact p
  LEFT JOIN salary_state_store s
    ON p.job_title_short = s.job_title_short
)
SELECT *
FROM posting_with_median
-- No global window; each record flows through immediately
-- State store updated out-of-band; grace period handles stragglers
```

## Notes

- **Microbatching anti-pattern:** Collecting 1000 events before processing feels efficient but adds predictable latency equal to the batch interval; prefer micro-windows (100–500ms) or trigger-based emission instead.
- **Join grace periods:** Setting a grace period of 1 hour on a stream-stream join when your SLA is 100ms defeats the purpose; align grace period tightly with acceptable lateness, not operational convenience.
- **State store vs. materialized view:** Streaming enrichment should query an external state store (Redis, RocksDB) rather than waiting for a side input broadcast; lookup latency is predictable, buffering latency is not.
- **Partial results and watermarks:** Emit best-effort answers immediately (e.g., median based on events seen so far), then refine as late data arrives; this requires clearly communicating data freshness downstream.
- **Relates to:** backpressure mechanisms, watermark propagation, checkpoint intervals, and the trade-off between consistency and latency—revisit these when tuning production systems.
