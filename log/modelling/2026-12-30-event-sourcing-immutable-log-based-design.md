---
date: 2026-12-30
phase: modelling
topic: Event sourcing: immutable log-based design
---

# Event sourcing: immutable log-based design

*Data modelling and warehousing*

## Concept

Event sourcing is an architectural pattern where you store every state change as an immutable, append-only log of events rather than overwriting current state. Each event represents a fact that happened (e.g., "job_posting_created", "salary_updated", "location_changed") with a timestamp, before and after values, and context. When you need the current state, you replay events forward from a known point.

This matters because it creates an auditable, debuggable record of how data evolved. Without it, you lose the ability to answer "why did this value change?" or "what was the salary on March 15?" You're forced to either store multiple snapshots (expensive) or accept that history is gone forever. Event sourcing is especially critical in domains with compliance requirements, pricing sensitivity, or frequent corrections—anywhere a stakeholder might ask "walk me through what happened."

What breaks without it: fact tables get updated or deleted, destroying lineage. A job posting's salary gets corrected, but you've lost the original posted value. Someone queries yesterday's data and gets today's numbers. Teams build conflicting "truths" because they can't trace back to the source event. Debugging data discrepancies becomes guesswork instead of forensics.

## Practice

**Problem:** Your `job_postings_fact` table is updated whenever job details change (salary correction, remote status added). A recruiter asks: "Show me all jobs that were posted as remote but had their remote status removed later." Without event history, this is impossible—you only have the current state.

```sql
-- Event log (immutable, append-only)
CREATE TABLE job_postings_events (
  event_id BIGINT PRIMARY KEY,
  job_id INT NOT NULL,
  event_type VARCHAR(50) NOT NULL,  -- 'job_posted', 'salary_updated', 'remote_status_changed'
  event_timestamp TIMESTAMP NOT NULL,
  previous_value JSONB,  -- NULL for 'job_posted'
  new_value JSONB NOT NULL,
  source_system VARCHAR(100),
  CONSTRAINT events_immutable CHECK (event_id > 0)
);

-- Query: jobs posted as remote, later marked as not remote
SELECT 
  posted.job_id,
  posted.new_value->>'job_title_short' AS job_title,
  posted.event_timestamp AS posted_date,
  removed.event_timestamp AS remote_removed_date,
  removed.previous_value->>'job_work_from_home' AS was_remote,
  removed.new_value->>'job_work_from_home' AS is_now_remote
FROM job_postings_events posted
JOIN job_postings_events removed
  ON posted.job_id = removed.job_id
  AND posted.event_type = 'job_posted'
  AND removed.event_type = 'remote_status_changed'
WHERE (posted.new_value->>'job_work_from_home')::BOOLEAN = TRUE
  AND (removed.new_value->>'job_work_from_home')::BOOLEAN = FALSE
ORDER BY posted.job_id, posted.event_timestamp;
```

## Notes

- **Mistake: storing events but losing old snapshots.** Events are your source of truth, but replaying from day one is slow. Take periodic snapshots (every 10k events or weekly) so you can replay from the latest snapshot, not genesis.

- **Mistake: conflating events with fact table updates.** Events record *what happened*; fact tables are *materialized views* of current state. Keep them separate. Your fact table is rebuilt from events, not the other way around.

- **Connects to:** CQRS (Command Query Responsibility Segregation)—events are your write model; fact tables are your read model. Also relates to Change Data Capture (CDC) and data lineage tracking.

- **Revisit: timestamp granularity and timezone handling.** Use UTC, store nanosecond precision if possible, and always include event creation time *and* business time separately. A salary change recorded today might be effective retroactively.

- **Common pattern: event versioning.** As schema evolves, old events may have different structures. Version your event types and include a schema_version field so future-you can migrate without corrupting history.
