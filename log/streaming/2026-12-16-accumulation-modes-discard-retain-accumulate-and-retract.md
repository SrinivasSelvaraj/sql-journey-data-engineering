---
date: 2026-12-16
phase: streaming
topic: Accumulation modes: discard, retain, accumulate and retract
---

# Accumulation modes: discard, retain, accumulate and retract

*Streaming and distributed processing*

## Concept

Accumulation modes determine how a streaming system handles state when processing windowed data: whether to keep only the latest results, preserve all intermediate states, emit changes, or reverse previous outputs. In distributed streaming, windows close at different times across partitions, and late-arriving data may cause recomputation. Without explicit accumulation semantics, you either lose historical context (discard mode), bloat storage with redundant states (retain mode), or miscount aggregates when backfills and corrections arrive.

The choice depends on your contract with downstream consumers. Real-time dashboards often tolerate discard mode (only final results), but audit logs and financial reconciliation require retract mode (emit corrections as negative deltas). Data lakes ingesting aggregates typically use accumulate mode to show the journey of a metric. Picking the wrong mode causes either data loss, duplicate counts, or inability to correct errors after the fact.

## Practice

**Problem:** You're building a real-time report of average salary by job title, computed daily. Late job postings arrive 2–3 days after their posted_date. How do you ensure the salary average for "Data Engineer" on 2024-01-15 is correct even after new postings arrive on 2024-01-17?

```sql
-- RETRACT mode: emit both positive and negative records
-- Allows downstream to recalculate and correct aggregates

WITH windowed_jobs AS (
  SELECT
    DATE(job_posted_date) AS posting_date,
    job_title_short,
    salary_year_avg,
    ROW_NUMBER() OVER (
      PARTITION BY job_id 
      ORDER BY processing_time DESC
    ) AS rn
  FROM job_postings_fact
)
SELECT
  posting_date,
  job_title_short,
  AVG(salary_year_avg) AS avg_salary,
  CASE 
    WHEN rn = 1 THEN 'INSERT'
    WHEN rn > 1 THEN 'RETRACT'
  END AS operation,
  CURRENT_TIMESTAMP AS watermark
FROM windowed_jobs
WHERE rn <= 2  -- Keep current + previous version
GROUP BY posting_date, job_title_short;
```

The receiver implements: on RETRACT, subtract the old average from running totals; on INSERT, add the new average. Late arrivals trigger RETRACT of day-1 result, then INSERT of corrected day-2 result.

## Notes

- **Discard vs. Retain:** Discard emits only the final window result (space-efficient, loses intermediate state); Retain keeps all versions up to window close (debuggable but costly). Choose discard for dashboards, retain for experimentation.
- **Retract is not undo:** Retract emits explicit negative records so consumers can rebuild state correctly. Without it, a late-arriving record simply overwrites the old aggregate with no signal that upstream changed.
- **Watermarks and allowed lateness interact:** A generous allowed-lateness window paired with retract mode means more corrections, which is correct but chattier. Balance against downstream SLA.
- **State store sizing:** Accumulate and retain modes require storing intermediate aggregates in state; monitor state size growth, especially for high-cardinality dimensions like job_location.
- **Adjacent: late-arriving data, windowing strategies (tumbling, sliding, session), and idempotence.** Retract mode is useless without idempotent sinks; discard mode works only if your business tolerates final-only semantics.
