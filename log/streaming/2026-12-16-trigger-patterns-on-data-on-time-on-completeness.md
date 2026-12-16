---
date: 2026-12-16
phase: streaming
topic: Trigger patterns: on data, on time, on completeness
---

# Trigger patterns: on data, on time, on completeness

*Streaming and distributed processing*

## Concept

Trigger patterns determine *when* a downstream computation should fire in a streaming system. The three core patterns—**on data** (event-driven), **on time** (interval-driven), and **on completeness** (watermark-driven)—each solve different latency–correctness tradeoffs. On-data triggers fire immediately when input arrives, minimizing latency but risking incomplete results; on-time triggers fire at fixed intervals, giving predictable batch semantics but adding latency; on-completeness triggers wait until a watermark signals that no earlier data will arrive, maximizing correctness at the cost of blocked output.

Without explicit trigger reasoning, streaming systems default to either firing too eagerly (producing incorrect intermediate results that must be retracted) or waiting indefinitely (blocking users). The choice cascades into downstream systems: a marketing dashboard firing on every new job posting may show inflated counts; an analytics warehouse waiting for perfect completeness may report results hours late. Real systems often layer triggers—fire on-data for dashboards, on-time for SLAs, on-completeness for financial reporting.

## Practice

**Problem:** You ingest job postings in real time. You need to report average salary by job title *within 5 minutes* but cannot afford to retract published numbers. Data arrives out of order (postings from yesterday arrive today). Design a trigger strategy.

```sql
-- Solution: Layered triggers with explicit watermarking
-- 1. On-completeness: Create a materialized view that only fires 
--    once a watermark confirms data freshness (e.g., no data older than 10 min expected)

CREATE TABLE job_salary_summary_complete AS
SELECT 
  job_title_short,
  COUNT(*) as posting_count,
  ROUND(AVG(salary_year_avg), 2) as avg_salary,
  CURRENT_TIMESTAMP as computed_at
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY job_title_short;

-- 2. On-time: Refresh every 5 minutes via scheduled trigger (scheduler external)
-- Pseudo-code: REFRESH MATERIALIZED VIEW job_salary_summary_complete 
--              EVERY INTERVAL '5 minutes'

-- 3. On-data: Lightweight dashboard view that fires per batch, 
--    marked as "preliminary" and joined against the complete view for validation
CREATE VIEW job_salary_summary_preliminary AS
SELECT 
  job_title_short,
  COUNT(*) as posting_count,
  ROUND(AVG(salary_year_avg), 2) as avg_salary,
  'preliminary' as confidence_level,
  CURRENT_TIMESTAMP as computed_at
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_TIMESTAMP - INTERVAL '10 minutes'
GROUP BY job_title_short;

-- Query strategy: use preliminary for <5min dashboards, complete for reports
SELECT * FROM job_salary_summary_preliminary
UNION ALL
SELECT job_title_short, posting_count, avg_salary, 'final', computed_at 
FROM job_salary_summary_complete
WHERE job_title_short NOT IN (SELECT job_title_short FROM job_salary_summary_preliminary);
```

## Notes

- **Confusion between triggers and windows:** Triggers *fire* outputs; windows *partition* data. A tumbling window groups data; a trigger decides when to emit. You need both in streaming.
- **Watermark visibility:** Watermarks are often implicit (inferred from max timestamp seen). Make them explicit in your pipeline—log them, alert when they stall, never assume they propagate automatically.
- **Late-arriving data syndrome:** On-completeness triggers assume a watermark; if your watermark is wrong (too aggressive), late data silently drops. On-data triggers catch late data but require downstream deduplication or retraction logic.
- **Stateful vs. stateless:** On-time triggers are easiest to scale (each worker fires independently); on-completeness requires distributed state to track watermarks across partitions.
- **Adjacent: Allowed lateness, side outputs, retraction modes**—all strategies for handling the latency–correctness frontier once you've chosen your trigger.
