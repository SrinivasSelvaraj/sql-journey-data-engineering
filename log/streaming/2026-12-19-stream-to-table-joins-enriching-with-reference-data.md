---
date: 2026-12-19
phase: streaming
topic: Stream-to-table joins: enriching with reference data
---

# Stream-to-table joins: enriching with reference data

*Streaming and distributed processing*

## Concept

Stream-to-table joins enrich fast-moving event streams with slower-changing reference data by looking up dimensions from a versioned table. For instance, incoming job applications (stream) can be joined with current job details (slowly-changing dimension table) to add context like salary range or remote status to each application record in real time.

This matters because reference data rarely arrives as a stream—it updates infrequently and unpredictably. Without joins, your stream processor sees only raw events; with them, you emit enriched facts ready for analytics. The danger without it: downstream consumers either duplicate lookup logic (breaking DRY) or consume incomplete events, leading to stale or missing dimensions in your warehouse.

The tricky part is *versioning and latency*. When you join a stream event to a table, you must decide: do you use the table state *now*, or the state at the event's original timestamp? Stream processors handle this differently—some buffer the reference table, others query it live (risking network delays), and others maintain temporal snapshots.

## Practice

**Problem:** Enrich an incoming stream of job applications with job posting details. Each application event arrives with a `job_id` and `application_date`. You need to append the job title, salary, and remote status *as they were on the application date*, not today's values.

```sql
-- Assume: applications stream (application_id, job_id, application_date, applicant_name)
-- Assume: job_postings_fact is a versioned SCD Type 2 table with valid_from and valid_to dates

SELECT
    a.application_id,
    a.applicant_name,
    a.application_date,
    j.job_id,
    j.job_title_short,
    j.salary_year_avg,
    j.job_work_from_home
FROM applications_stream a
LEFT JOIN job_postings_fact j
    ON a.job_id = j.job_id
    AND a.application_date >= j.valid_from
    AND a.application_date < COALESCE(j.valid_to, CURRENT_DATE)
```

This temporal join ensures you get the job posting attributes that were *active* when the application arrived, not stale or future versions.

## Notes

- **Broadcast vs. lookup:** Small reference tables can be broadcast to all stream workers; large ones require distributed lookups (via Redis, Iceberg, or state stores), adding latency.
- **Late-arriving data:** Events may arrive out-of-order; if an application arrives before its job posting is loaded into the reference table, the join produces nulls—use a grace period buffer or error handling.
- **State store staleness:** Kafka Streams and Flink maintain local state stores; they lag behind the source-of-truth table by seconds to minutes; understand your SLA tolerance.
- **Versioning strategy matters:** SCD Type 2 (new rows on change) works well for temporal joins; Type 1 (overwrite) loses history and corrupts retroactive enrichment.
- **Related concepts:** stream-stream joins (harder, requires windowing), late-data handling, watermarking, and changelog topics (using Kafka as a versioned table source).
