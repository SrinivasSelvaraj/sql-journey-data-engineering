---
date: 2026-12-09
phase: pipelines
topic: Fair queuing: preventing pipeline starvation
---

# Fair queuing: preventing pipeline starvation

*Pipelines and orchestration*

## Concept

Fair queuing in data pipelines ensures that resource allocation doesn't allow high-priority or high-volume tasks to starve lower-priority ones. Without it, a single expensive transformation can monopolize CPU, memory, or I/O, leaving dependent downstream tasks in queue indefinitely. This becomes critical when multiple teams or business units share orchestration infrastructure—a marketing analytics job shouldn't block finance reporting, and a backfill shouldn't prevent real-time ingestion.

The problem manifests as unexplained latency spikes, missing SLAs on "less important" jobs, and cascading failures where delayed outputs trigger downstream timeouts. Fair queuing uses techniques like weighted round-robin scheduling, priority buckets with guaranteed minimum throughput, or token-bucket rate limiting to prevent any single job class from consuming all available slots.

Practically, this means declaring job weight/priority at submission time, enforcing queue depth limits per priority tier, and monitoring queue wait times as a first-class metric—as important as job duration itself.

## Practice

**Problem:** A job that aggregates `job_postings_fact` for executive dashboards (heavy GROUP BY, low frequency) is consuming all available Airflow worker slots, causing real-time job posting incremental loads to queue indefinitely and miss their 15-minute SLA.

**Solution:** Implement priority-based slot pools and task weight assignments:

```sql
-- Hypothetical Airflow DAG configuration (pseudo-code/YAML logic)
-- Define slot pools by priority tier
pools:
  high_priority_pool:
    slots: 5          -- Real-time ingestion, alerts
    weight_rule: "absolute"
  
  normal_priority_pool:
    slots: 3          -- Standard batch jobs
  
  low_priority_pool:
    slots: 2          -- Backfills, ad-hoc analysis

-- Assign task to pool and set priority weight
task_aggregate_postings = PythonOperator(
  task_id="aggregate_job_postings",
  pool="low_priority_pool",
  priority_weight=1,
  queue_priority=50,  -- Lower priority value = lower queue priority
  ...
)

task_incremental_load = PythonOperator(
  task_id="load_new_postings",
  pool="high_priority_pool",
  priority_weight=10,
  queue_priority=1,   -- Higher priority in queue
  ...
)
```

## Notes

- **Mistake:** Setting all jobs to high priority; this defeats queuing discipline and masks resource contention. Reserve high priority for SLA-critical or operational paths only.
- **Mistake:** Ignoring queue depth monitoring; fair queuing only works if you alert on queue lag > threshold, not just on task failure.
- **Connection:** Ties directly to backpressure mechanisms—fair queuing pairs with max concurrency limits and circuit breakers to prevent pipeline collapse.
- **Connection:** Related to cost optimization in cloud environments; prioritizing small, fast tasks over sprawling backfills reduces runner provisioning waste.
- **Revisit:** Periodic review of pool slots and weights as team load patterns evolve; a "normal" job that suddenly runs 10× larger will silently starve others without adjustment.
