---
date: 2026-12-18
phase: streaming
topic: Burst capacity: handling traffic spikes
---

# Burst capacity: handling traffic spikes

*Streaming and distributed processing*

## Concept

Burst capacity is the system's ability to absorb sudden, temporary increases in data volume without dropping messages, degrading latency beyond acceptable thresholds, or cascading failures downstream. In streaming systems, traffic rarely arrives uniformly—a job board may see 100 postings/sec normally, but 10,000/sec when a major company posts openings. Without burst handling, your consumer lag grows unbounded, your queue fills and rejects messages, or your processing nodes become CPU-bound and stall.

The key distinction: steady-state throughput is what your system handles on average, but burst capacity determines whether you survive the spikes without data loss or unacceptable delays. This matters acutely in event-driven pipelines because backpressure (slowing the producer) is often impossible—the job board doesn't care if your Kafka cluster is full. Without explicit burst absorption (larger queues, autoscaling, rate-limiting early, or load shedding strategies), your system becomes a brittle bottleneck.

## Practice

**Problem:** Your streaming pipeline ingests job postings into Kafka. During mid-morning US business hours, posting volume spikes 5–10×. Your current consumer group processes ~500 postings/sec, but spikes exceed 3,000/sec. You want to absorb the spike without losing data, then catch up during calm periods.

```sql
-- Practical burst-handling pattern: use an intermediate staging table with 
-- partitioning and time-windowed aggregation to smooth ingest and defer heavy joins

-- 1. Land raw events into a partitioned staging table (high write throughput)
CREATE TABLE job_postings_staging (
    job_id INT,
    job_title_short VARCHAR,
    salary_year_avg INT,
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR,
    ingested_at TIMESTAMP,
    _process_flag INT DEFAULT 0  -- 0=unprocessed, 1=processed
)
PARTITION BY HASH(job_id) PARTITIONS 32;

-- 2. Batch insert from Kafka consumer (larger batch sizes reduce I/O contention)
-- Consumer: buffer 1,000 records, flush every 5 seconds or on burst threshold
INSERT INTO job_postings_staging 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location, ingested_at)
VALUES (?, ?, ?, ?, ?, ?, NOW());

-- 3. Deferred enrichment: process in controlled micro-batches during off-peak
INSERT INTO job_postings_fact
SELECT 
    s.job_id,
    s.job_title_short,
    s.salary_year_avg,
    s.job_work_from_home,
    s.job_posted_date,
    s.job_location
FROM job_postings_staging s
WHERE s._process_flag = 0
  AND s.ingested_at < NOW() - INTERVAL 10 SECOND  -- Allow buffering window
LIMIT 5000;

UPDATE job_postings_staging 
SET _process_flag = 1 
WHERE job_id IN (SELECT job_id FROM job_postings_fact 
                 WHERE ingested_at >= NOW() - INTERVAL 1 MINUTE);
```

## Notes

- **Queue depth monitoring is essential**: set alerts on consumer lag and partition queue size; a linearly growing lag signals insufficient burst capacity, not a downstream query bug.
- **Autoscaling ≠ burst absorption**: spinning up new consumer instances takes 30–60 seconds; spikes last 5–15 seconds. Combine autoscaling with explicit buffering (larger Kafka retention, staging tables, or in-memory queues).
- **Rate-limiting at the edge is a last resort**: if you drop job postings to protect your pipeline, your data is incomplete. Prefer capacity planning and load shedding of *derivatives* (e.g., skip real-time dashboards during spike, re-aggregate after).
- **Partition strategy for staging tables**: hash on the natural key (job_id) to distribute write load evenly; avoid partitioning by date during high-velocity ingestion—all traffic lands on today's partition.
- **Revisit: backpressure mechanisms (Kafka flow control, credit-based systems), time-windowed aggregations, and dead-letter queues** for handling poison records during recovery scans.
