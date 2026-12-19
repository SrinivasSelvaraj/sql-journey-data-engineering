---
date: 2026-12-19
phase: streaming
topic: Compacted topics: keeping only latest value per key
---

# Compacted topics: keeping only latest value per key

*Streaming and distributed processing*

## Concept

A compacted topic in Kafka retains only the most recent value for each key, discarding historical versions. This is configured via `cleanup.policy=compact` and is essential when you need a stream to act like a table—where each key represents an entity and you care only about its current state, not its full audit trail. Without compaction, topics grow indefinitely even when tracking mutable entities like user profiles, job postings, or inventory levels.

Compaction matters in distributed systems because state changes arrive out of order and in high volume. If you're streaming job posting updates (title changes, salary adjustments, remote status flips), you don't want your consumer replaying every historical edit; you want to materialize the latest snapshot efficiently. Without it, downstream systems waste storage and processing power on stale records, and recovery or rebalancing becomes prohibitively slow.

The log compaction process runs asynchronously in the broker, using a "head" and "tail" segment strategy. It scans from the beginning and keeps only the latest offset for each key, then truncates older entries. This guarantees eventual consistency: at any point, a consumer starting from offset 0 will see one record per key (the most recent), enabling reliable state rebuilds.

## Practice

**Problem:** Job postings are updated frequently—salary corrections, location changes, remote work policy shifts. You need a system where a new data engineer can subscribe to the job_postings topic and immediately materialize the current state of all jobs without replaying months of edits.

```sql
-- Write compacted topic data to a materialized view
-- Assume topic 'job_postings' is compacted (cleanup.policy=compact)
-- and each message has job_id as key

CREATE TABLE job_postings_latest AS
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location,
  ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY __timestamp DESC) AS rn
FROM job_postings
WHERE rn = 1;

-- For real-time Kafka Streams application:
-- StreamsBuilder builder = new StreamsBuilder();
-- KStream<String, JobPosting> postings = builder.stream("job_postings");
-- KTable<String, JobPosting> latest = postings.toTable(
--   Materialized.as("job-postings-state-store")
--   .withKeySerde(Serdes.String())
--   .withValueSerde(jobPostingSerde)
-- );
-- latest.toStream().to("job_postings_latest");
```

## Notes

- **Compaction lag:** The broker doesn't compact instantly; there's a lag between when a new value arrives and when old values are eligible for deletion. Plan for this when designing retention guarantees.
- **Not a replacement for changelog capture:** Compacted topics suit state snapshots, but if you need audit trails or temporal queries ("what was the salary on date X?"), use a separate append-only topic or CDC pipeline.
- **Key design is critical:** Every record *must* have a key for compaction to work. Missing keys cause records to be treated as tombstones and deleted. Always validate key cardinality.
- **Tombstones for deletes:** To signal deletion in a compacted topic, send a null value with the key. This marks the key for eventual removal after retention period expires.
- **Related concepts:** State stores in Kafka Streams, event sourcing vs. state snapshots, segment merging heuristics, and the `min.insync.replicas` configuration for durability during compaction.
