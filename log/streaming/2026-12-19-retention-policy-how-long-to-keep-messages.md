---
date: 2026-12-19
phase: streaming
topic: Retention policy: how long to keep messages
---

# Retention policy: how long to keep messages

*Streaming and distributed processing*

## Concept

A retention policy defines how long messages or events remain available in a streaming system before being deleted or archived. In systems like Kafka, RabbitMQ, or cloud event streams, incoming data is unbounded—it never stops arriving—so you must decide: keep everything forever (expensive), or discard old data systematically. Without a retention policy, storage costs grow indefinitely, queries slow down scanning massive backlogs, and you lose the ability to reason about what data is "current." The policy balances compliance (keep audit logs for 7 years), cost (delete old telemetry after 30 days), and freshness (only replay recent events, not the entire history).

Retention becomes critical in streaming because messages don't arrive in order and can arrive late. If you delete a message too aggressively, a delayed event arriving after the retention window has expired cannot be reconciled with historical state. Conversely, keeping everything defeats the purpose of streaming—you end up with a append-only database, not a live feed. The retention policy is your contract: "I promise to keep data for X days/GB; after that, it's gone."

## Practice

**Problem:** A job posting stream arrives with timestamps that may be delayed up to 48 hours (postings published to your platform 2 days after the actual job_posted_date). You need to calculate average salary by job_title_short for postings from the last 7 days, but cannot afford to keep all historical postings. Design a retention and windowing strategy.

```sql
-- Set retention policy: keep 10 days of raw messages (buffer for late arrivals)
-- CREATE TOPIC job_postings WITH retention.ms = 864000000; -- 10 days in milliseconds

-- Tumbling window query: aggregate to 7-day window, allowing 48-hour late arrivals
SELECT
  WINDOW_START,
  WINDOW_END,
  job_title_short,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS posting_count
FROM job_postings_fact
WINDOW TUMBLING (SIZE 7 DAYS, ADVANCE 1 DAY, GRACE PERIOD 2 DAYS)
GROUP BY WINDOW_START, WINDOW_END, job_title_short
EMIT CHANGES;

-- Retention policy on the materialized view: keep aggregates for 90 days (business requirement)
-- CREATE TABLE job_salary_avg_7d WITH retention.ms = 7776000000; -- 90 days
```

## Notes

- **Late arrival buffer:** Set retention at least 2–3× longer than your maximum expected lateness; a 48-hour delay requires ≥10-day retention to avoid data loss.
- **Confusing retention with TTL:** Retention is *stream-level* (how long Kafka keeps messages); TTL is *record-level* (how long a database row lives). Both matter in streaming pipelines.
- **Cost vs. replay tradeoff:** Longer retention means you can replay historical data for rebuilds or debugging, but multiplies storage costs; shorter retention forces you to trust downstream systems to handle failures independently.
- **Grace period (allowed lateness):** Set grace period to match your SLA for late data; messages arriving after grace closes are sidelined into an "allowed lateness" window and merged into previous results (or dropped, depending on implementation).
- **Revisit:** How retention interacts with exactly-once semantics, state store compaction (changelog topics), and disaster recovery RTO/RPO.
