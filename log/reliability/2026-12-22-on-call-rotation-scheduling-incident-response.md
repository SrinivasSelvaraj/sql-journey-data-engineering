---
date: 2026-12-22
phase: reliability
topic: On-call rotation: scheduling incident response
---

# On-call rotation: scheduling incident response

*Quality, reliability and the professional layer*

## Concept

On-call rotation is a structured schedule that assigns data engineers responsibility for detecting, diagnosing, and resolving incidents during production hours (and often outside them). Without a rotation, either no one is accountable when a pipeline fails at 3 AM, or one person burns out carrying the load alone. With a rotation, the team shares the burden predictably, escalation paths become clear, and the person responding has authority to make decisions—not just raise hands hoping someone answers.

This matters because data pipelines don't fail during business hours. They fail when upstream schemas change, cloud quotas flip, or a dependency goes dark. The difference between "we noticed the report was wrong Friday" and "we fixed it in 30 minutes Wednesday night" is whether someone was empowered and expecting to respond. On-call also creates visibility: tracking incident patterns (how often? what time? which pipelines?) feeds back into reliability work and hiring decisions.

Without a rotation, incidents either cascade into larger failures (a 2-hour SLA becomes 24 hours), or the rotation happens invisibly—one person always answering, never saying no, eventually leaving. With it, you build institutional knowledge, train juniors by pairing them with seniors, and make on-call a known cost of shipping, not a hidden tax on one person.

## Practice

**Problem:** You have a `job_postings_fact` table updated nightly. Recently, the pipeline began failing silently—new rows aren't arriving, but no error was raised. You need to write a monitoring query that an on-call engineer can run quickly to diagnose: (1) Is the pipeline actually running? (2) When did rows last arrive? (3) How many rows are we missing compared to the last 7 days' average?

```sql
WITH daily_counts AS (
  SELECT 
    DATE(job_posted_date) AS post_date,
    COUNT(*) AS row_count
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL 7 DAY
  GROUP BY DATE(job_posted_date)
),
stats AS (
  SELECT 
    post_date,
    row_count,
    AVG(row_count) OVER (ORDER BY post_date ROWS BETWEEN 6 PRECEDING AND 1 PRECEDING) AS avg_prior_7_days,
    MAX(post_date) OVER () AS last_post_date
  FROM daily_counts
)
SELECT 
  post_date,
  row_count,
  ROUND(avg_prior_7_days, 0) AS expected_count,
  ROUND((row_count - avg_prior_7_days) / avg_prior_7_days * 100, 1) AS pct_change,
  CASE 
    WHEN post_date = CURRENT_DATE AND row_count = 0 THEN 'ALERT: No rows today'
    WHEN row_count < avg_prior_7_days * 0.5 THEN 'WARNING: 50% below average'
    ELSE 'OK'
  END AS status
FROM stats
ORDER BY post_date DESC;
```

## Notes

- **Alert fatigue kills on-call.** Alerts that fire for every minor wobble train people to ignore them. Tune thresholds by looking at historical incidents—only page when it matters.
- **Handoff is a verb.** Document *how* to triage each major pipeline in a runbook. An on-call engineer at 2 AM should not be guessing; they should be following a checklist that leads to either "restart the job" or "wake the domain owner."
- **On-call is a forcing function for observability.** If you can't diagnose an incident in 10 minutes, your monitoring is incomplete. Use incidents to drive better logging, metrics, and dashboards.
- **Rotation length matters.** A week is common; it balances freshness (you remember context) against recovery time. Too short and context keeps resetting; too long and fatigue sets in.
- **Connect this to SLOs and error budgets.** On-call response time is part of your reliability contract. If you promise 99.9% uptime, your on-call SLA (e.g., 30-min response, 2-hour fix) must be realistic given team size and pipeline criticality.
