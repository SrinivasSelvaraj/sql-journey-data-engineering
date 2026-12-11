---
date: 2026-12-11
phase: cloud
topic: Spot instance interruption: handling eviction gracefully
---

# Spot instance interruption: handling eviction gracefully

*Cloud platforms and storage*

## Concept

Spot instances on cloud platforms (AWS EC2, GCP Compute Engine, Azure VMs) offer 50–90% cost savings but can be interrupted with minimal notice when capacity is reclaimed. Without graceful handling, long-running jobs fail mid-execution, losing progress and wasting compute spend on partial work. Interruption is not a network blip—your process terminates abruptly, so any uncommitted state, in-flight writes, or temporary tables vanish.

Graceful eviction means: detecting the interruption signal (typically a 2-minute warning via metadata service), checkpointing your work state, and cleanly shutting down before forcible termination. This is critical for data pipelines where resumability matters: ETL jobs that can restart from the last committed batch, model training that saves intermediate weights, or long-running queries that can be retried without full recomputation.

Without this pattern, you either overpay for on-demand instances to guarantee availability, or you accept silent failures that corrupt incremental processes (duplicate rows from retried inserts, incomplete aggregations) and become expensive to debug in production.

## Practice

**Problem:** You run a nightly ETL that loads job postings into a data warehouse using spot instances. The job inserts batches of 10,000 rows into `job_postings_fact` and marks a checkpoint after each batch. If interrupted mid-batch, you lose that batch and must restart the entire pipeline the next night.

**Solution:** Checkpoint after each batch commit, then query the max `job_posted_date` to resume:

```sql
-- Checkpoint: after each successful batch insert, record the high watermark
INSERT INTO etl_checkpoint (pipeline_name, last_processed_date, checkpoint_time)
VALUES ('job_postings_load', CAST(MAX(job_posted_date) AS DATE), NOW())
FROM job_postings_fact
WHERE etl_batch_id = CURRENT_BATCH_ID;

-- Resume logic: start from last checkpoint, not from beginning
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location
FROM raw_job_postings
WHERE job_posted_date > (
  SELECT COALESCE(MAX(last_processed_date), '1900-01-01')
  FROM etl_checkpoint
  WHERE pipeline_name = 'job_postings_load'
)
ORDER BY job_posted_date
LIMIT 10000;
```

This ensures that if interrupted, the next retry skips already-loaded data and resumes from the last committed checkpoint.

## Notes

- **Metadata service polling is mandatory**: on AWS, query the [EC2 Instance Metadata Service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-two-token-required.html) every 5–10 seconds in a background thread to catch the 2-minute termination notice; treat it as part of your SLA, not optional instrumentation.
- **Exactly-once semantics require idempotency**: use `INSERT INTO … WHERE NOT EXISTS` or upsert patterns (MERGE/ON CONFLICT) to allow safe retries without duplicating rows if a batch partially completes before eviction.
- **State management is cheaper than recomputation**: always separate checkpoint logic from business logic; a small checkpoint table is negligible cost versus re-running 2 hours of transformation on a failed job.
- **Spot fleet and diversification**: use multiple instance types and zones (via Spot Fleet on AWS) to reduce correlated eviction risk; a single instance type in one zone can see coordinated interruptions during peak reclaim cycles.
- **Adjacent: retry logic and dead-letter queues**—graceful eviction pairs with exponential backoff retries and monitoring to alert when a spot instance cannot converge (indicating a systematic issue, not just bad luck).
