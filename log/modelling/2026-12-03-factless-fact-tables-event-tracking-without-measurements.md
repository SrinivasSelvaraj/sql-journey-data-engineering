---
date: 2026-12-03
phase: modelling
topic: Factless fact tables: event tracking without measurements
---

# Factless fact tables: event tracking without measurements

*Data modelling and warehousing*

## Concept

A factless fact table records events or relationships without numeric measurements—no quantities, durations, or aggregates. Instead of storing *how much* or *how many*, it stores *what happened* and *when*. Examples: student course enrollments, job applications, website page views, or insurance claims filed. Each row is an event occurrence.

Factless tables matter when you need to count occurrences themselves, not measure them. A typical fact table links dimensional keys (job_id, applicant_id, application_date) and lets you answer: "How many applications did we receive per job per week?" or "What percentage of jobs received no applications?" Without a factless structure, you'd either duplicate data across multiple fact tables or force unnatural measurements into a single table.

They break down when teams don't recognize the difference between events and measurements. If you hide a factless table or bury it in documentation, analysts will either recreate it themselves (duplication) or ask for queries repeatedly, defeating the purpose of self-service analytics.

## Practice

**Problem:** You have job postings data. You need to track which job postings were viewed by premium users, separate from salary or location facts. Your team must answer "How many premium-user views per job posting?" and "Which jobs had zero premium views?" without calculating or storing view counts anywhere.

```sql
-- Factless fact table: captures the event "premium user viewed job posting"
CREATE TABLE premium_user_job_views_fact (
    job_id INT NOT NULL,
    user_id INT NOT NULL,
    view_date DATE NOT NULL,
    view_time TIME NOT NULL,
    PRIMARY KEY (job_id, user_id, view_date, view_time)
);

-- Query: count unique jobs viewed by premium users
SELECT COUNT(DISTINCT job_id) AS jobs_viewed_by_premium_users
FROM premium_user_job_views_fact;

-- Query: find jobs with zero premium views (requires LEFT JOIN to dimension)
SELECT j.job_id, j.job_title_short
FROM job_postings_fact j
LEFT JOIN premium_user_job_views_fact v ON j.job_id = v.job_id
WHERE v.job_id IS NULL;
```

## Notes

- **Mistake: treating factless tables as "incomplete."** They're not. The absence of a measure *is* the design. Missing measures signal a need for a separate fact table, not a reason to shove numbers into this one.
- **Degenerate dimensions matter here.** Columns like `view_date`, `view_time`, or `application_status` live in the fact table when they describe the event itself, not an entity. Keep them lean.
- **Connects to: conformed dimensions.** A factless table still links to dimension tables (users, jobs, dates). Those dimensions must be conformed so queries across multiple fact tables are consistent.
- **Cardinality and grain are critical.** Define the grain explicitly: is one row per user–job–date–time combo, or per user–job–date? Grain drift causes duplicate counting.
- **Revisit: bridge tables.** If a job posting belongs to multiple categories and you need to count views *per category*, consider a bridge dimension rather than duplicating rows in the factless table.
