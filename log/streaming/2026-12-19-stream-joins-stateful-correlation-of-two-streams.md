---
date: 2026-12-19
phase: streaming
topic: Stream joins: stateful correlation of two streams
---

# Stream joins: stateful correlation of two streams

*Streaming and distributed processing*

## Concept

Stream joins correlate events from two independent, continuous data sources by matching them on a key within a time window. Unlike batch joins that have complete datasets upfront, stream joins must decide when and how long to hold state in memory—if you wait too long, you waste resources; if you don't wait long enough, matching events arrive "too late" and are dropped. The core challenge is managing the **state store** (usually a hash table per join key) while handling out-of-order arrivals and ensuring exactly-once semantics under failure.

Stream joins matter most when you need real-time correlation: matching job applications to postings, linking user clicks to impressions, or correlating errors across service logs. Without proper stream join logic, late-arriving events silently disappear, duplicate matches occur after restarts, or memory grows unbounded. The difference between a correct join and a broken one is often invisible until production scale or chaos engineering reveals missing correlations.

## Practice

**Problem:** You have two streams: `job_postings` (arriving as events when posted) and `job_applications` (arriving when submitted). You need to correlate them to find which applications matched which postings within a 90-day window, capturing posting details with each application.

```sql
-- Pseudo-code for stream join logic (Flink/Kafka Streams style)
SELECT 
    app.application_id,
    app.user_id,
    app.application_timestamp,
    jp.job_id,
    jp.job_title_short,
    jp.salary_year_avg,
    jp.job_work_from_home
FROM job_applications AS app
INNER JOIN job_postings FOR SYSTEM_TIME AS OF app.application_timestamp AS jp
    ON app.job_id = jp.job_id
    AND app.application_timestamp >= jp.job_posted_date
    AND app.application_timestamp <= jp.job_posted_date + INTERVAL '90' DAY
EMIT CHANGES;
```

The join maintains state for both sides: postings are buffered until 90 days pass, applications are matched against buffered postings on arrival. Only matches within the window are emitted; older postings are evicted from state.

## Notes

- **State timeout pitfall:** Setting too short a retention (e.g., 1 day) causes real matches to drop if applications arrive after that window; too long (e.g., 1 year) explodes memory and latency. Document your business SLA for "acceptable staleness."
- **Out-of-order and late arrivals:** A posting may arrive *after* an application referencing it. Use allowed lateness / grace period to handle clock skew, not just a hard cutoff; Kafka Streams and Flink both support this via `grace()` or `allowedLateness`.
- **Exactly-once semantics require coordination:** Checkpoint the join state atomically with offset commits. If your stream processor crashes mid-join, restoring from an earlier checkpoint may cause duplicate matches or lost matches depending on what was committed.
- **Hot keys and skew:** If one job_id receives millions of applications, that partition becomes a bottleneck. Consider key redistribution or bloom filters for early filtering before stateful join.
- **Related topics:** stream windowing (tumbling vs. session windows change how state is grouped), co-partitioning (both streams must be keyed and partitioned identically), and changelog streams (some platforms emit retraction records when join state is updated).
