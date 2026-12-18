---
date: 2026-12-18
phase: streaming
topic: Key distribution: avoiding skewed partitions
---

# Key distribution: avoiding skewed partitions

*Streaming and distributed processing*

## Concept

Skewed partitions occur when streaming data clusters heavily on certain partition keys, causing some partitions to process vastly more data than others. In distributed systems, the slowest partition determines end-to-end latency—a phenomenon called the "straggler problem." When a key like `job_location` has a power-law distribution (e.g., 60% of postings from "New York"), that partition becomes a bottleneck while others sit idle, negating parallelism gains.

This matters in streaming because data arrives continuously and out-of-order; you cannot simply rebalance after the fact like you might in batch processing. Without addressing skew early, your throughput plateaus regardless of cluster size, latency becomes unpredictable, and resource utilization becomes poor. Common culprits: geographic or categorical dimensions with natural hotspots, user IDs in social networks, or timestamp-based bucketing that lumps peak hours into single partitions.

## Practice

**Problem:** You partition `job_postings_fact` by `job_location` to aggregate salary statistics per region. However, 55% of postings are from "Remote" and 20% from "New York"; the remaining 25% scatter across 200+ locations. The "Remote" partition processes ~11x more records per second than the median partition, causing severe latency skew and CPU throttling on one node.

```sql
-- Skewed: partition by location directly
SELECT 
  job_location,
  AVG(salary_year_avg) as avg_salary,
  COUNT(*) as posting_count
FROM job_postings_fact
GROUP BY job_location;

-- Solution: salt the hot keys with a random suffix
-- Step 1: Identify hot keys (run this analysis offline)
SELECT 
  job_location,
  COUNT(*) as cnt,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) as pct
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY job_location
ORDER BY cnt DESC;

-- Step 2: Distribute hot keys across N sub-partitions (e.g., N=10)
SELECT 
  CASE 
    WHEN job_location IN ('Remote', 'New York') 
    THEN CONCAT(job_location, '_', CAST(RAND() * 10 AS INT))
    ELSE job_location
  END as partitioned_location,
  AVG(salary_year_avg) as avg_salary,
  COUNT(*) as posting_count
FROM job_postings_fact
GROUP BY partitioned_location;

-- Step 3: Recombine results downstream if needed
SELECT 
  SUBSTR(partitioned_location, 1, INSTR(partitioned_location, '_') - 1) as job_location,
  AVG(avg_salary) as avg_salary,
  SUM(posting_count) as posting_count
FROM (previous_aggregation)
GROUP BY job_location;
```

## Notes

- **Salting trade-off:** Adding random suffixes increases partition count and requires a secondary aggregation step; use only on keys above a threshold (e.g., >5% of volume).
- **Hot key detection must be continuous:** Skew patterns shift with time (e.g., hiring surges in certain regions). Re-profile periodically, especially after business changes.
- **Connects to:** window functions and watermarking for late-arriving data; backpressure and consumer lag in Kafka/Pulsar; cardinality estimation.
- **Common mistake:** salting *all* keys indiscriminately; this bloats state and defeats compression, making things worse. Only salt confirmed hotspots.
- **Alternative approaches:** consider adaptive partitioning (dynamic re-partitioning based on observed rates), or broadcasting small dimensions and using a fact table's secondary key for distribution.
