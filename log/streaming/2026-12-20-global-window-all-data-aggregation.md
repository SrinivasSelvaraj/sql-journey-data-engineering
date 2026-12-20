---
date: 2026-12-20
phase: streaming
topic: Global window: all-data aggregation
---

# Global window: all-data aggregation

*Streaming and distributed processing*

## Concept

A global window aggregates *all* events in a stream into a single result set, treating the unbounded stream as though it were one finite batch. This is fundamentally different from time windows (tumbling, sliding) or session windows—there is no trigger that naturally closes the window. The result only materializes when explicitly triggered (e.g., by watermark, manual flush, or end of stream) or when new data arrives and updates the previous aggregate.

Global windows matter when you need a true "all-time" metric: total job postings ever posted, cumulative salary budget across all remote roles, or running count of unique candidates. Without them, you'd need to either reprocess history repeatedly or accept incomplete aggregates. The key challenge is that global windows can grow unbounded in memory and latency—the later your trigger fires, the staler your result becomes, but the more complete it is.

This creates the core tension of streaming: completeness versus latency. A global window on fast-arriving data with late triggers becomes a bottleneck; with early triggers it leaks incomplete answers. Frameworks like Apache Flink and Beam handle this by separating *when* to trigger (processing time, event time, element count) from *what* to do with late data (overwrite, accumulate, retract).

## Practice

**Problem:** You need a real-time dashboard showing total salary spend across all job postings ever posted, broken down by work-from-home status. The result must update as new postings arrive, but you also need to know how many postings contributed to each total.

```sql
SELECT
  job_work_from_home,
  SUM(salary_year_avg) AS total_salary_spend,
  COUNT(DISTINCT job_id) AS posting_count,
  MAX(job_posted_date) AS last_posting_date
FROM job_postings_fact
GROUP BY job_work_from_home
-- No time window clause; this is a global aggregation
-- In a streaming context (Flink SQL, Beam), this triggers on each new row
-- and emits the updated global aggregate
```

In a batch context, this is a standard `GROUP BY` over all history. In a streaming context, the same query runs continuously: each new job posting updates the sums and counts for its `job_work_from_home` bucket, and the entire result is re-emitted on each trigger (by default, every row or at watermark).

## Notes

- **Unbounded memory trap:** Global windows retain all state forever; on high-volume streams, this causes OOM. Mitigate by using session windows or time windows unless you truly need all-time aggregates, or use external state stores (database lookups) instead.

- **Late data complexity:** A posting with `job_posted_date` from 3 months ago arriving today should update the global aggregate, but which bucket (remote/on-site)? Decide on your retraction policy (overwrite old result, emit correction records) before writing the query.

- **Trigger strategy is critical:** Choose your trigger carefully—`ON ELEMENT` (every row) floods downstream; `ON WATERMARK` (event-time complete) may never fire for open-ended streams; `ON PROCESSING TIME` (every N seconds) balances freshness and throughput. Document this choice explicitly.

- **Connects to:** late data handling, watermarks, allowed lateness (`ALLOWED_LATENESS` in Beam), and state backend sizing. Also related to changelog semantics (upsert vs. append-only) when emitting global results downstream.

- **Revisit:** global windows are rare in production; before using one, ask whether a time window (e.g., "total sales this hour") or external query (e.g., "run a summary query hourly against a state store") would be simpler and cheaper.
