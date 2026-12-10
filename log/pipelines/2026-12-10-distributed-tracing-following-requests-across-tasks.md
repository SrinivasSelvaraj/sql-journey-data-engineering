---
date: 2026-12-10
phase: pipelines
topic: Distributed tracing: following requests across tasks
---

# Distributed tracing: following requests across tasks

*Pipelines and orchestration*

## Concept

Distributed tracing assigns a unique identifier to a request (or DAG execution) and propagates it through every task, service, and system it touches. Each component logs or emits events tagged with this trace ID, letting you reconstruct the full path a single piece of work took across worker nodes, databases, APIs, and queues. Without it, when a job fails at scale, you see only local logs—you cannot correlate which task wrote what, or whether failure in task C was caused by task A's output or by a timeout in task B.

In data pipelines, distributed tracing becomes critical once you have more than one task running (sequentially or in parallel). A job posts ingestion might spawn 50 parallel extractors, each calling an API; if the final load fails, you need to know which extractor timed out, what it received, and whether the transformer ever saw its output. Without trace IDs, you must grep across 50 log files and guess at timing.

Tracing infrastructure (Jaeger, Datadog, cloud-native observability tools) makes this automatic, but the pattern starts simple: generate a trace ID at pipeline entry, pass it through task context (environment variables, function arguments, message metadata), and include it in every log line and metric.

## Practice

**Problem:** A daily `job_postings_fact` load runs in three stages—extract from API, deduplicate, then insert to warehouse. Some days the final count is 15% lower than expected, but logs show no errors. You need to trace where records are lost.

```sql
-- Add trace columns to staging table
CREATE TABLE job_postings_staging (
  trace_id VARCHAR,
  task_name VARCHAR,
  event_timestamp TIMESTAMP,
  job_id INT,
  job_title_short VARCHAR,
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR,
  record_count INT,
  status VARCHAR -- 'extracted', 'deduplicated', 'inserted'
);

-- Log record counts at each stage with same trace ID
INSERT INTO job_postings_staging
SELECT 
  'trace_2025_01_15_load_001' as trace_id,
  'extract' as task_name,
  NOW() as event_timestamp,
  job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location,
  COUNT(*) OVER () as record_count,
  'extracted' as status
FROM external_api_staging;

-- Later, deduplicate and log again
INSERT INTO job_postings_staging
SELECT 
  'trace_2025_01_15_load_001' as trace_id,
  'deduplicate' as task_name,
  NOW() as event_timestamp,
  job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location,
  COUNT(*) OVER () as record_count,
  'deduplicated' as status
FROM job_postings_staging WHERE trace_id = 'trace_2025_01_15_load_001' AND status = 'extracted';

-- Query to find drop-off
SELECT 
  trace_id,
  task_name,
  record_count,
  LAG(record_count) OVER (PARTITION BY trace_id ORDER BY event_timestamp) as prior_count,
  record_count - LAG(record_count) OVER (PARTITION BY trace_id ORDER BY event_timestamp) as records_lost
FROM job_postings_staging
WHERE trace_id = 'trace_2025_01_15_load_001'
ORDER BY event_timestamp;
```

## Notes

- **Trace ID propagation is easy to forget:** Set it in environment variables or config at pipeline start, then read it in each task. If a child task spawns workers, they must inherit the trace ID or generate a parent–child trace link.
- **Connects to structured logging:** Tracing only works if every log line includes the trace ID; use JSON logs or key=value pairs so aggregators can parse and index it. Unstructured text logs defeat the purpose.
- **Sampling vs. full capture:** At scale, logging every request is expensive. Use probabilistic sampling (e.g., trace 10% of runs) for production, but always capture traces for jobs that fail or take >95th percentile time.
- **Revisit: correlation IDs and span hierarchies.** A trace ID is the root; spans are individual operations within a trace. For pipelines, each task = one span; span parents/children let you visualize DAG structure in a UI.
- **Watch for clock skew:** If tasks run on different machines, timestamp ordering can break. Use logical clocks (sequence numbers) or rely on a central time server.
