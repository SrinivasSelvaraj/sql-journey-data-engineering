---
date: 2026-12-20
phase: streaming
topic: Repartition: changing key distribution
---

# Repartition: changing key distribution

*Streaming and distributed processing*

## Concept

Repartitioning redistributes data across partitions based on a new key, changing how records flow through a streaming pipeline. In distributed systems, data arrives unsorted and must be grouped by meaningful keys—user ID, region, product category—so that all related records reach the same processor. Without repartitioning, you lose co-location: joins fail, aggregations become incomplete, and stateful operations cannot see the full picture of their key space.

In streaming contexts, repartitioning is expensive because it triggers a shuffle: every record must be serialized, sent over the network to its destination partition, and deserialized. It is unavoidable for correctness when your current partition key (or lack thereof) prevents you from performing the operation you need. For example, if data arrives partitioned by `job_location` but you need to aggregate by `job_title_short`, you must repartition to group all records with the same title together.

Repartitioning is also a synchronization point—a barrier where the pipeline must reorder potentially infinite data. Stream processors like Kafka Streams or Flink use repartition topics or shuffle stages to materialize this boundary and allow the next stage to operate on correctly grouped data.

## Practice

**Problem:** You receive a stream of job postings, currently partitioned by `job_location`. You need to compute the rolling 7-day average salary by `job_title_short`. Salary aggregation must group all postings with the same title, so you must repartition on title first.

```sql
-- Pseudo-code for Kafka Streams / Flink SQL

-- Repartition (shuffle) by job_title_short
SELECT
  job_title_short,
  job_id,
  salary_year_avg,
  job_posted_date,
  job_work_from_home
FROM job_postings_fact
PARTITION BY job_title_short  -- Forces shuffle; all records with same title go to same partition

-- Then aggregate in a windowed manner
SELECT
  job_title_short,
  TUMBLE_END(job_posted_date, INTERVAL '1' DAY) AS window_end,
  COUNT(*) AS posting_count,
  AVG(salary_year_avg) AS avg_salary_7day
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_TIMESTAMP - INTERVAL '7' DAY
GROUP BY
  job_title_short,
  TUMBLE(job_posted_date, INTERVAL '1' DAY)
ORDER BY window_end DESC, avg_salary_7day DESC;
```

## Notes

- **Repartition is not grouping:** repartitioning physically moves data; `GROUP BY` is a logical aggregation that assumes data is already co-located. Always repartition *before* grouping on a new key.
- **Stateful operations (joins, windowed aggregates) implicitly repartition:** if you join `job_postings_fact` with `applications_fact` on `job_id`, the stream processor automatically repartitions both sides by `job_id`. Knowing this avoids surprising bottlenecks.
- **Choose partition key carefully:** cardinality matters. Partitioning by `job_title_short` (low cardinality) is safer than by `job_id` (high cardinality); low cardinality risks hot partitions where one processor does all the work.
- **Monitor shuffle overhead:** repartitioning is a network-bound operation. Log latency and throughput before and after to catch runaway shuffles; consider whether you can restructure the pipeline to avoid early repartitions.
- **Connects to:** co-partitioning (pre-aligning two streams on the same key to avoid double-shuffle on join), change data capture (CDC), and state store design in event streaming platforms.
