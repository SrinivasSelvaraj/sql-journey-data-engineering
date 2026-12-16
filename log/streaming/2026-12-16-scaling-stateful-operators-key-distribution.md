---
date: 2026-12-16
phase: streaming
topic: Scaling stateful operators: key distribution
---

# Scaling stateful operators: key distribution

*Streaming and distributed processing*

## Concept

Key distribution determines how streaming data is partitioned across parallel instances of a stateful operator. Without proper key distribution, one partition receives all traffic while others sit idle—a problem called *skew*. This matters because stateful operators (like aggregations, joins, or deduplication) must maintain local state keyed by some attribute; if keys concentrate on a single instance, that instance becomes a bottleneck and state grows unbounded.

The classic failure mode: choosing a key with low cardinality (e.g., `job_work_from_home` with only 2 values across millions of events) or a highly skewed natural distribution (e.g., 80% of job postings from one location). The operator parallelizes poorly, latency climbs, and you lose the throughput benefit of horizontal scaling. Effective key distribution requires both high cardinality and even frequency distribution across keys.

## Practice

**Problem:** You're building a real-time aggregation that tracks average salary by job title for the last hour. With 50 job titles but 90% of postings for "Data Analyst," a naive key on `job_title_short` will push all load to one partition. How do you redistribute?

```sql
-- ❌ Naive: creates severe skew on 'Data Analyst'
SELECT 
  job_title_short,
  AVG(salary_year_avg) as avg_salary,
  TUMBLE_END(event_time, INTERVAL '1' HOUR) as window_time
FROM job_postings_fact
GROUP BY job_title_short, TUMBLE(event_time, INTERVAL '1' HOUR);

-- ✅ Solution: add a secondary key to split hot keys
SELECT 
  job_title_short,
  job_location,  -- secondary key increases cardinality
  AVG(salary_year_avg) as avg_salary,
  TUMBLE_END(event_time, INTERVAL '1' HOUR) as window_time
FROM job_postings_fact
GROUP BY job_title_short, job_location, TUMBLE(event_time, INTERVAL '1' HOUR);

-- Or: salting (add random bucket to split single key)
SELECT 
  job_title_short,
  FLOOR(RAND() * 10) as salt_bucket,  -- distribute 'Data Analyst' across 10 buckets
  AVG(salary_year_avg) as avg_salary
FROM job_postings_fact
GROUP BY job_title_short, salt_bucket;
```

## Notes

- **Cardinality vs. distribution:** High cardinality alone isn't enough; a key with 1000 unique values distributed 99:1 is worse than 10 values distributed evenly. Inspect actual upstream data before choosing keys.
- **Salting trade-offs:** Adding a random salt bucket splits hot keys but requires a secondary aggregation to recombine results, doubling latency. Use only when secondary key composition isn't natural.
- **State size per instance:** Each partition holds state for only its assigned keys. Skewed keys mean one instance stores vastly more state, risking OOM while others have idle memory—monitor per-partition state metrics.
- **Repartitioning cost:** Changing the key mid-pipeline forces a network shuffle. Plan key distribution early; repartitioning is expensive in throughput-critical paths.
- **Adjacent: windowing and time skew.** Key distribution controls *logical* parallelism; *time skew* (events arriving out of order by hours) is separate and requires watermarking and allowed lateness tuning.
