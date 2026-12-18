---
date: 2026-12-18
phase: streaming
topic: Hotkey detection: identifying bottleneck keys
---

# Hotkey detection: identifying bottleneck keys

*Streaming and distributed processing*

## Concept

A hotkey is a single key (or small set of keys) that receives a disproportionate volume of events in a streaming system, causing that partition or node to become a bottleneck while others remain underutilized. In distributed stream processing, data is typically partitioned by key so that all events with the same key go to the same worker—this guarantees ordering and state locality. When one key dominates the traffic, that worker becomes saturated while others are idle, defeating horizontal scalability.

Hotkeys matter most when you're aggregating or joining on a field that has skewed cardinality. Classic examples: a popular user_id receiving 10× more events than average, a default "unknown" location swallowing 40% of records, or a job category like "Engineer" dominating in a job posting stream. Without detection, you'll see one task at 100% CPU while the cluster idles, latency spikes, and backpressure building only on that partition.

Detection requires monitoring the distribution of key frequencies in real time. Sampling incoming events and tracking cardinality, skew metrics, or simply logging the top-N keys by event count will reveal which keys are pulling away from the median. Once identified, you can repartition, fan-out the hotkey to multiple sub-keys, or apply local pre-aggregation before shuffling.

## Practice

**Problem:** You're streaming job postings and need to count job postings by location. You notice that your aggregation job is falling behind on some days. You suspect a few locations are receiving most of the traffic. Write a query that identifies which locations are hotkeys (top 5 by volume) and their share of total traffic.

```sql
WITH location_counts AS (
  SELECT
    job_location,
    COUNT(*) AS event_count
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
  GROUP BY job_location
),
total_events AS (
  SELECT SUM(event_count) AS total FROM location_counts
)
SELECT
  lc.job_location,
  lc.event_count,
  ROUND(100.0 * lc.event_count / te.total, 2) AS pct_of_total,
  ROW_NUMBER() OVER (ORDER BY lc.event_count DESC) AS rank
FROM location_counts lc
CROSS JOIN total_events te
ORDER BY lc.event_count DESC
LIMIT 5;
```

## Notes

- **Detection vs. prevention:** Hotkey detection is diagnostic; remediation requires repartitioning strategy (e.g., add a random suffix to split "New York" into "New York_0", "New York_1") or salting at the application level before the shuffle.
- **Skew quantification matters:** Use percentile metrics (p99 key frequency vs. p50) or Gini coefficient to decide if a hotkey is truly problematic or just a natural long tail.
- **Adjacent topics:** connects to data skew mitigation, partition strategy design, and state backend pressure—hotkeys often cause out-of-memory errors on a single task before they spike latency.
- **Window timing is crucial:** A hotkey might only appear during certain hours or for a specific campaign; sample and profile over realistic time windows, not just peak minute.
- **Monitor the monitor:** Hotkey detection itself can become expensive; use sampling (e.g., 1-in-100 events) or approximate counting algorithms (HyperLogLog, Count-Min Sketch) to keep overhead low.
