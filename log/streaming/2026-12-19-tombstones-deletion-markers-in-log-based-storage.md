---
date: 2026-12-19
phase: streaming
topic: Tombstones: deletion markers in log-based storage
---

# Tombstones: deletion markers in log-based storage

*Streaming and distributed processing*

## Concept

A tombstone is a deletion marker—a special record (often with a null value or a flag) written to a log-based storage system to indicate that a previous record has been deleted. In append-only logs like Kafka, Iceberg, or Delta Lake, you cannot actually erase historical data; instead, you mark it as deleted. Without tombstones, a consumer replaying the log or compacting state would have no way to know a record was removed, leading to incorrect aggregations, stale data in materialized views, and inconsistent downstream systems.

Tombstones become critical in streaming contexts where multiple consumers operate independently and at different rates. If you delete a job posting from your source system, a real-time pipeline must signal that deletion to all downstream consumers—a data warehouse, a cache, a search index—without requiring them to query the source system. The tombstone propagates the deletion intent through the entire architecture, ensuring eventual consistency across the platform.

Without tombstones, you face silent correctness bugs: a job posting marked as inactive in production might still appear in aggregated reports, recommendation engines might return stale listings, and replicated databases might diverge. The cost of discovering this in production is high, especially when the gap between source deletion and downstream cleanup grows large.

## Practice

**Problem:** You maintain a streaming pipeline that ingests job postings into a fact table. When a posting is deleted or expires in the source system, you need to ensure it is removed from analytics queries and downstream caches. Write a solution that uses tombstones to represent deletions in an append-only log, then show how to compact the log and apply deletions to a materialized table.

```sql
-- Step 1: Define the log table with a tombstone marker
CREATE TABLE job_postings_log (
  job_id INT,
  job_title_short VARCHAR,
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR,
  _operation VARCHAR,  -- 'INSERT', 'UPDATE', or 'DELETE'
  _log_timestamp TIMESTAMP,
  _version INT
);

-- Step 2: Insert initial job posting
INSERT INTO job_postings_log VALUES
(101, 'Data Engineer', 95000, TRUE, '2024-01-15', 'Remote', 'INSERT', '2024-01-15 10:00:00', 1);

-- Step 3: Emit a tombstone when the job is deleted
INSERT INTO job_postings_log VALUES
(101, NULL, NULL, NULL, NULL, NULL, 'DELETE', '2024-02-20 14:30:00', 2);

-- Step 4: Compact the log by taking the latest state per job_id
CREATE TABLE job_postings_fact AS
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location
FROM (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location,
    _operation,
    ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY _log_timestamp DESC) AS rn
  FROM job_postings_log
)
WHERE rn = 1 AND _operation != 'DELETE';

-- Result: job_id 101 is not in job_postings_fact because its latest operation is DELETE
```

## Notes

- **Tombstone vs. soft delete:** A tombstone is a *log entry*; a soft delete is a *column flag*. Tombstones work in append-only systems; soft deletes are easier in mutable tables but require filtering in every query.
- **Compaction trade-off:** Compacting (removing old versions) saves storage but loses audit trail. Keep full logs for compliance; compact for operational tables.
- **Late arrivals and ordering:** A deletion tombstone arriving *before* its insert due to network delay will cause the record to stay deleted. Use versioning or timestamps to establish true causal order.
- **Downstream responsibility:** Tombstones only work if consumers respect them. A cache layer or search index must actively remove entries when it sees a DELETE operation.
- **Related concepts:** Change Data Capture (CDC), event sourcing, state machines, MVCC (multi-version concurrency control), and watermarks all rely on similar log-based reasoning about history and deletion.
