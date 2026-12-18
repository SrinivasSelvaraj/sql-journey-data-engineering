---
date: 2026-12-18
phase: streaming
topic: Catch-up speed: estimating time to clear backlog
---

# Catch-up speed: estimating time to clear backlog

*Streaming and distributed processing*

## Concept

Catch-up speed is the rate at which a streaming system processes backlog relative to the rate at which new data arrives. When a system falls behind (ingestion rate > processing rate), you need to know *how long* until it catches up, or *if* it ever will. This matters most when:
- A pipeline crashes and thousands of events queue up
- A downstream system goes down temporarily, creating a spike
- Peak traffic overwhelms normal throughput

Without estimating catch-up speed, you operate blind: you don't know if a 10-minute delay will resolve in 5 minutes or 5 hours. If processing rate ≤ ingestion rate, your backlog never clears—you've hit a structural limit and need to scale.

## Practice

**Problem:** Job posting records arrive continuously. On a given day, 500 new postings arrive per hour (steady state). After a database maintenance window, 2,000 postings queued up. Your pipeline processes 800 postings per hour. How long until backlog clears?

**Solution:**

```sql
WITH metrics AS (
  SELECT
    2000 AS backlog_size,
    800 AS processing_rate_per_hour,
    500 AS ingestion_rate_per_hour
),
catch_up AS (
  SELECT
    backlog_size,
    processing_rate_per_hour,
    ingestion_rate_per_hour,
    (processing_rate_per_hour - ingestion_rate_per_hour) AS net_catch_up_rate_per_hour,
    CASE 
      WHEN processing_rate_per_hour <= ingestion_rate_per_hour 
        THEN NULL -- Will never catch up
      ELSE CEIL(backlog_size::FLOAT / (processing_rate_per_hour - ingestion_rate_per_hour))
    END AS hours_to_clear_backlog
  FROM metrics
)
SELECT 
  backlog_size,
  processing_rate_per_hour,
  ingestion_rate_per_hour,
  net_catch_up_rate_per_hour,
  hours_to_clear_backlog,
  CASE 
    WHEN hours_to_clear_backlog IS NULL THEN 'System overloaded; cannot catch up'
    ELSE 'Backlog clears in ' || hours_to_clear_backlog || ' hours'
  END AS status
FROM catch_up;
```

**Result:** `4 hours` (2000 backlog ÷ 300 net rate = 6.67, rounded up to 4).

## Notes

- **Net rate is what matters:** Always subtract ingestion from processing. A 1,000/hr processor with 999/hr ingestion only nets 1/hr catch-up—backlog grows if ingestion spikes.
- **Rates are averages:** Real streaming has variance. Use P50 or P95 processing rates, not peak. Conservative estimates prevent false confidence.
- **Backlog visibility:** You must instrument *how much* is queued (Kafka consumer lag, SQS ApproximateNumberOfMessagesDelayed, watermark delay). Without visibility, you're guessing.
- **Scale-out is the lever:** If catch-up speed is unacceptable, increase processing parallelism (more workers/partitions) or optimize the job itself. Catch-up speed math exposes when scaling is mandatory.
- **Connects to:** consumer lag monitoring, autoscaling triggers, SLO/SLA design, and backpressure strategies.
