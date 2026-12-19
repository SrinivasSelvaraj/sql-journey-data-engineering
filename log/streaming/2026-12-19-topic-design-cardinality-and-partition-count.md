---
date: 2026-12-19
phase: streaming
topic: Topic design: cardinality and partition count
---

# Topic design: cardinality and partition count

*Streaming and distributed processing*

## Concept

Cardinality is the number of unique values in a column or key; partition count is how many logical segments you divide your data stream into. In streaming systems, these two directly determine how evenly load distributes across workers and whether your system bottlenecks. High-cardinality columns (e.g., user_id with millions of unique values) make natural partition keys because they spread data widely; low-cardinality columns (e.g., country with ~200 values) concentrate records into few partitions, starving most workers. Without careful cardinality reasoning, you risk hot partitions where one worker processes 90% of the traffic while others idle.

Partition count must match cardinality: if you partition a stream by country on 50 partitions but only have 3 countries in your data, you're wasting 47 partitions. Conversely, if you use a low-cardinality key but create many partitions, some will sit empty. This becomes critical in Kafka, Spark Streaming, or Flink where partition assignment is static—you can't rebalance mid-stream if your cardinality assumption was wrong. The mismatch also affects ordering guarantees; records with the same key *must* go to the same partition to maintain sequence.

## Practice

**Problem:** You're ingesting job postings into a streaming pipeline. You need to aggregate salary statistics per job_title_short and ensure no single partition is overwhelmed. The cardinality of job_title_short is roughly 50 unique values (Data Analyst, Software Engineer, etc.). How many partitions should you use, and what's the query to handle skew?

```sql
-- Cardinality check: 50 unique job titles
SELECT COUNT(DISTINCT job_title_short) AS title_cardinality
FROM job_postings_fact;

-- Set partition count ≤ cardinality; use 50 partitions (Kafka topic creation)
-- In Spark Streaming / Flink: partition by job_title_short with 50 partitions

-- Aggregate with skew handling (repartition if needed)
SELECT 
  job_title_short,
  COUNT(*) AS posting_count,
  AVG(salary_year_avg) AS avg_salary,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) AS median_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 7 DAY
GROUP BY job_title_short;

-- If one title dominates (e.g., "Software Engineer" = 70% of posts),
-- add salt to spread it: CONCAT(job_title_short, '_', MOD(HASH(job_id), 3))
```

## Notes

- **Cardinality ≠ partition count:** Use `COUNT(DISTINCT col) ≈ P` as your starting rule; go lower if you want safety margin, never go higher than actual cardinality.
- **Hot partition anti-pattern:** Partitioning by date alone in a streaming context creates one "today" partition; everyone writes there while yesterday's partition idles. Combine with a higher-cardinality column.
- **Salting for skew:** When one value dominates (e.g., "unknown" location), artificially increase cardinality by appending `MOD(hash, N)` to the partition key; then aggregate twice (once per salt shard, then merge).
- **Adjacent topics:** understand Kafka leader rebalancing, consumer lag, and sink parallelism; also revisit data skew in join operations and bucketing strategies in batch warehouses.
- **Revisit:** Measure actual partition size and lag in production; cardinality estimates from sample data can drift as new titles emerge or traffic patterns shift.
