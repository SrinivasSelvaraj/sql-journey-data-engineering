---
date: 2026-12-19
phase: streaming
topic: Broadcast joins: small reference side distribution
---

# Broadcast joins: small reference side distribution

*Streaming and distributed processing*

## Concept

A broadcast join copies a small reference table to all executor nodes in a distributed cluster, allowing each worker to perform local joins without shuffling the large fact table across the network. This is critical in streaming contexts where the reference data (dimensions, lookups, configuration tables) changes infrequently while the fact stream arrives continuously. Without broadcast joins, every incoming event would trigger a network shuffle to find matching reference rows, creating bottlenecks, latency spikes, and coordination overhead that defeats the purpose of distributed streaming.

The key trade-off is memory versus network: broadcast joins consume memory on every executor but eliminate the shuffle cost entirely. They work best when the reference side is small enough to fit comfortably in executor memory (typically <100 MB, sometimes up to 1 GB depending on cluster config). In a streaming job, you broadcast job titles, location mappings, or salary bands once at startup or on a refresh interval, then join millions of incoming events against that local copy without leaving the executor.

Without broadcast joins in streaming, you'd use shuffle-based joins (sort-merge or hash), which serialize and repartition data across the network for every microbatch or trigger window. For high-throughput streams with frequent joins, this becomes the dominant cost and prevents scaling.

## Practice

**Problem:** You ingest a stream of job applications arriving every second. Each application references a `job_id`. You need to enrich each application with the job title, location, and salary from the job postings table. The job postings table has ~50K rows and updates daily; the application stream has millions of events per day.

```sql
-- Broadcast the small job_postings_fact table (50K rows, ~10 MB)
-- Then join the application stream against it locally on each executor

SELECT 
  app.application_id,
  app.application_date,
  BROADCAST(jp.job_title_short) AS job_title,
  BROADCAST(jp.job_location) AS location,
  BROADCAST(jp.salary_year_avg) AS salary,
  BROADCAST(jp.job_work_from_home) AS remote_eligible
FROM applications_stream AS app
INNER JOIN BROADCAST(job_postings_fact) AS jp
  ON app.job_id = jp.job_id
```

In Spark Structured Streaming, the broadcast hint is automatic if the table is <10 MB, but explicit:
```sql
SELECT 
  app.application_id,
  jp.job_title_short,
  jp.salary_year_avg
FROM applications_stream AS app
INNER JOIN /*+ BROADCAST(jp) */ job_postings_fact AS jp
  ON app.job_id = jp.job_id
```

## Notes

- **Stale broadcast risk:** If the reference table updates but you don't refresh the broadcast, you serve stale enrichment data. Use a scheduled refresh or versioned broadcast keys to mitigate.
- **Memory limits bite hard:** If you miscalculate and broadcast a 500 MB table on a cluster with 256 MB executor memory, all executors OOM. Always profile reference table size upfront.
- **Asymmetry matters:** Broadcast only works when one side is genuinely small. If both tables are large or either grows unbounded, fall back to shuffle joins or change your join strategy (e.g., async enrichment).
- **Adjacent topics:** Shuffle joins, skew in hash joins, checkpoint management in streaming, and state store optimization all depend on recognizing when broadcast is *not* the answer.
- **Revisit:** Test broadcast effectiveness with metrics—compare shuffle bytes and task duration before/after. In some clusters, broadcasting large objects across slow networks can be slower than shuffling; measure, don't assume.
