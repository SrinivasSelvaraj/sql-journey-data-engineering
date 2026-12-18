---
date: 2026-12-18
phase: streaming
topic: Lag-based alerting: detecting processing delays
---

# Lag-based alerting: detecting processing delays

*Streaming and distributed processing*

## Concept

Lag-based alerting detects when data stops flowing or arrives slower than expected by measuring the time delta between when a record was generated (event time) and when it was processed or observed (processing time). In streaming systems, data arrival is never guaranteed to be continuous or in-order; network delays, backpressure, service outages, and queue buildup all cause lag to spike. Without lag monitoring, you won't know if your dashboard is stale, your real-time decisions are based on yesterday's data, or your pipeline has silently failed—the system may appear healthy while delivering hours-old information.

The lag metric is typically: `processing_time - event_time` or `max(event_time) in current window - now()`. It's essential in financial trading, fraud detection, and operational alerts where freshness is a contract, not a convenience. A 2-hour lag in job posting ingestion means hiring teams see opportunities a full business cycle too late; a silent lag spike often precedes data loss or cascading failures in downstream consumers.

## Practice

**Problem:** You ingest job postings from multiple sources with a `job_posted_date`. You need to alert if the median lag exceeds 30 minutes—meaning the pipeline is not keeping up with real-time postings.

```sql
WITH ingestion_lag AS (
  SELECT
    job_id,
    job_posted_date,
    CURRENT_TIMESTAMP AS processing_time,
    (EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - job_posted_date)) / 60) AS lag_minutes
  FROM job_postings_fact
  WHERE job_posted_date > CURRENT_TIMESTAMP - INTERVAL '1 hour'
),
lag_stats AS (
  SELECT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY lag_minutes) AS median_lag_minutes,
    MAX(lag_minutes) AS max_lag_minutes,
    COUNT(*) AS record_count,
    CURRENT_TIMESTAMP AS check_time
  FROM ingestion_lag
)
SELECT *
FROM lag_stats
WHERE median_lag_minutes > 30
  OR max_lag_minutes > 120;
```

Run this every 5 minutes; trigger an alert if any row is returned. Log results to a monitoring table to track lag trends over time.

## Notes

- **Confusing event time with ingestion time:** Always distinguish which timestamp you're measuring from. Event time (when the job was posted) is what matters for lag; arrival time in Kafka is not lag—it's already in the pipeline.
- **Ignoring lag drift:** Lag that grows linearly over hours signals a runaway process (consumer slower than producer), not a network hiccup. Set separate thresholds for spike alerts vs. drift alerts.
- **Connects to:** watermarking (tracking progress through out-of-order data), SLAs (committing to max lag as a service guarantee), and backpressure handling (what to do when lag is detected).
- **Common mistake:** Measuring lag only on successful records. If records fail silently, lag will appear normal while data is missing—instrument both lag *and* volume checks together.
- **Revisit:** How lag interacts with windowing (tumbling vs. sliding)—a 1-hour window with 45-minute lag means you're mixing "now" with the past; consider emitting early results or late-arriving-data policies.
