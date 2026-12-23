---
date: 2026-12-23
phase: reliability
topic: Post-incident review: RCA and prevention
---

# Post-incident review: RCA and prevention

*Quality, reliability and the professional layer*

## Concept

A post-incident review (or root cause analysis) is the structured investigation that happens *after* a data pipeline fails in production. It answers three questions: What broke? Why did it break? How do we prevent it next time? Without this discipline, you repeat the same failures—a hallmark of junior engineering. Senior data engineers are trusted to own pipelines because they've built muscle memory around failure investigation: they correlate logs with data anomalies, they distinguish surface symptoms from root causes, and they implement preventions that actually stick.

The difference matters acutely when failures are silent. A job posting dataset that suddenly stops updating looks like a data quality issue until you investigate and find the upstream API changed its schema. If you patch the parser without understanding *why* the change happened (vendor upgrade? deprecation notice ignored?), you'll be back in that incident room in three months. RCA forces you to close the loop: document the failure mode, trace it back to its origin, and encode the lesson into monitoring or tests so it doesn't recur.

This is where you transition from "I fixed the bug" to "I own the system reliability." It requires humility, curiosity, and the discipline to write things down—not blame, but facts.

## Practice

**Problem:** Your `job_postings_fact` table is loading stale data. Last night's job postings (posted after midnight UTC) are missing from the table. The ETL logs show no errors, and the pipeline ran on schedule. You notice the data quality metric for `job_posted_date` is within thresholds, so you're tempted to call it a "fluke." How do you structure an RCA?

```sql
-- Step 1: Quantify the incident
SELECT 
  DATE(job_posted_date) as posted_date,
  COUNT(*) as row_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 3 DAY
GROUP BY DATE(job_posted_date)
ORDER BY posted_date DESC;

-- Step 2: Check for cutoff anomalies (root cause hypothesis)
SELECT 
  DATE(job_posted_date) as posted_date,
  HOUR(job_posted_date) as hour_utc,
  COUNT(*) as count_by_hour
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
GROUP BY DATE(job_posted_date), HOUR(job_posted_date)
ORDER BY posted_date DESC, hour_utc DESC;

-- Step 3: Compare source vs. table (did data arrive upstream?)
SELECT 
  'source' as origin,
  COUNT(*) as total,
  MAX(job_posted_date) as latest_date
FROM raw_job_postings_api
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
UNION ALL
SELECT 
  'fact_table' as origin,
  COUNT(*) as total,
  MAX(job_posted_date) as latest_date
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY;

-- Step 4: Prevention—add alert for missing recent data
-- This becomes a standing query in your monitoring:
SELECT 
  CASE 
    WHEN MAX(job_posted_date) < CURRENT_TIMESTAMP - INTERVAL 25 HOUR 
      THEN 'ALERT: job_postings_fact has no data newer than 25 hours'
    ELSE 'OK'
  END as status
FROM job_postings_fact;
```

The discipline here: you don't assume it's transient. You quantify it, isolate the layer where it breaks (source? transform? load?), compare upstream and downstream, then codify the detection so it pages you automatically next time.

## Notes

- **Mistake: Confusing RCA with blame.** The goal is to find the broken process or assumption, not the person who missed it. If you treat RCA as accountability theater, engineers will hide failures and you'll never learn.

- **Mistake: Stopping at "the data was bad."** That's a symptom, not a root cause. Push further: *why* was the data bad? Missing validation? Undocumented API change? Timezone assumption? Schema evolution you didn't account for?

- **Adjacent topic: Monitoring and alerting.** RCA only works if you detect failures fast. Post-incident reviews should *always* end with a new alert or test. If you review an incident and don't add an early-warning signal, you haven't closed the loop.

- **Adjacent topic: Observability.** Senior engineers log transformation logic, track record counts at each stage, and timestamp events precisely. This gives you the evidence to run RCA; without it, you're guessing.

- **Revisit: Document and share.** A blameless post-incident review written down and shared with the team is an artifact that prevents collective amnesia. It's also how junior engineers learn without having to live through every incident themselves.
