---
date: 2026-12-19
phase: streaming
topic: Message routing: choosing destination partition
---

# Message routing: choosing destination partition

*Streaming and distributed processing*

## Concept

Message routing determines which partition receives each message in a distributed streaming system, directly affecting data locality, throughput, and correctness. Without a consistent routing strategy, identical events scatter unpredictably across partitions, breaking stateful operations that depend on grouping (like counting job applications per location or detecting duplicate postings). The partition key—typically derived from your data—acts as the routing rule: messages with the same key always land on the same partition, preserving order within that logical stream.

Choosing the wrong partition key causes data skew, where one partition processes 90% of traffic while others idle, bottlenecking your entire pipeline. It also breaks join operations and aggregations that assume related records co-locate. For example, if you route all job postings by `job_id` but later need to aggregate salaries by location, you'll lose the ability to do that efficiently within a single partition's state store.

## Practice

**Problem:** You're ingesting job postings into a streaming topic. Analytics needs to detect duplicate postings per company and rolling-window statistics of average salaries by location. Which partition key should you use?

```sql
-- Route by company_id or extracted company identifier
-- This keeps all postings from one company together,
-- enabling efficient deduplication logic within partition state.
-- Trade-off: location-based aggregation requires cross-partition shuffling.

-- If location-based stats are primary, route by job_location instead:
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location as partition_key  -- All records for one city → same partition
FROM job_postings_fact;

-- For balanced trade-off: composite key (location, company_segment)
-- prevents single-location hot partitions while keeping related records together.
```

## Notes

- **Hot partition trap:** Routing by boolean fields (e.g., `job_work_from_home`) or low-cardinality attributes causes severe skew; prefer high-cardinality keys like `job_location` or multi-part keys.
- **Statelessness cost:** Keyless (round-robin) routing simplifies scaling but kills all windowed aggregations and joins; only use when messages are truly independent.
- **Rekey and shuffle:** Some operations require repartitioning mid-pipeline (e.g., Kafka Streams `selectKey()`, Flink `keyBy()`); this is expensive but necessary when downstream logic needs different grouping.
- **Cardinality changes:** Job locations might grow or concentrate seasonally; monitor partition size distribution and re-evaluate key strategy if skew exceeds 10:1 ratio.
- **Adjacent: state management and changelog topics**—the partition key determines which state store instance holds your deduplication set or window; understand your state backend's persistence model.
