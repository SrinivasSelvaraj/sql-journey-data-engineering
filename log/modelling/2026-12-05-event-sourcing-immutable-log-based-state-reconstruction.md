---
date: 2026-12-05
phase: modelling
topic: Event sourcing: immutable log-based state reconstruction
---

# Event sourcing: immutable log-based state reconstruction

*Data modelling and warehousing*

## Concept

Event sourcing treats an immutable append-only log as the single source of truth. Rather than updating records in place (overwriting salary, location, or status), you record *what changed and when*. State is reconstructed by replaying events in order. This matters for audit trails, temporal queries ("what was the salary on March 15?"), and debugging—you can always rewind to any point in time.

Without event sourcing, you lose history. A job posting that changed from remote to on-site leaves no trace; analysts cannot answer "how many postings removed remote work between Q1 and Q2?" You're forced to trust current snapshots and make assumptions about what actually happened. In regulated industries (finance, healthcare) or product analytics, this is unacceptable.

Event sourcing shines when you need reproducibility, auditability, and temporal correctness. It trades write-time append simplicity for query-time reconstruction logic—so design your events clearly and document the replay rules your team will follow.

## Practice

**Problem:** You inherit a `job_postings_fact` table with one row per job. A recruiter updated a posting's salary from $80k to $120k, and location from "New York" to "Remote." Your manager asks: "On what date did this job become remote, and what was the salary at that moment?" The fact table only shows the current state; the history is gone.

**Solution:** Redesign with an immutable events table:

```sql
-- Immutable event log
CREATE TABLE job_posting_events (
  event_id BIGINT PRIMARY KEY,
  job_id INT NOT NULL,
  event_type VARCHAR(50) NOT NULL, -- 'created', 'salary_updated', 'location_updated'
  event_timestamp TIMESTAMP NOT NULL,
  previous_value VARCHAR(500), -- NULL for creation events
  new_value VARCHAR(500) NOT NULL,
  field_name VARCHAR(50), -- 'salary_year_avg', 'job_location', etc.
  updated_by VARCHAR(100)
);

-- Reconstruct state at any point in time
SELECT
  job_id,
  MAX(CASE WHEN field_name = 'job_title_short' AND event_timestamp <= '2024-03-15' 
           THEN new_value END) AS job_title_short,
  MAX(CASE WHEN field_name = 'salary_year_avg' AND event_timestamp <= '2024-03-15'
           THEN CAST(new_value AS INT) END) AS salary_year_avg,
  MAX(CASE WHEN field_name = 'job_location' AND event_timestamp <= '2024-03-15'
           THEN new_value END) AS job_location
FROM job_posting_events
WHERE event_timestamp <= '2024-03-15'
GROUP BY job_id;

-- Answer the original question: when did job_id 42 become remote?
SELECT
  event_timestamp,
  previous_value AS old_location,
  new_value AS new_location
FROM job_posting_events
WHERE job_id = 42
  AND field_name = 'job_location'
  AND new_value = 'Remote'
ORDER BY event_timestamp DESC
LIMIT 1;
```

## Notes

- **Mistake: treating events as facts.** Events are *what happened*, not summaries. Store granular, immutable records (one row per change). Avoid updating event rows or storing aggregates directly in the log.

- **Mistake: missing timestamps or event ordering.** Without precise `event_timestamp` and sequence, you cannot replay correctly. Use monotonic event IDs or database transaction timestamps to enforce order.

- **Adjacent topic: Slowly Changing Dimensions (SCD).** SCD Type 2 preserves history with effective/expiration dates. Event sourcing is a stricter variant—every micro-change is logged; SCD groups changes into discrete snapshots.

- **Replay cost.** Reconstructing state for 1M jobs at a past date can be slow. Materialize snapshots at regular intervals (daily, hourly) to avoid full scans; query the nearest snapshot, then replay only recent events.

- **Schema clarity.** Document `field_name` values and `new_value` data types in your data dictionary so teammates query without asking you. Consider a typed schema (one events table per domain entity) or tagged unions if your warehouse supports them.
