---
date: 2026-12-31
phase: modelling
topic: Factless fact tables: event tracking without measures
---

# Factless fact tables: event tracking without measures

*Data modelling and warehousing*

## Concept

A factless fact table records events or relationships without numeric measures—just foreign keys and dates. Instead of summing revenue or counting clicks, you're capturing *that something happened*: a student enrolled, a job was viewed, a user logged in. This matters when your business questions center on "who did what when" rather than "how much." 

Without a factless fact table, you either (1) force meaningless aggregates into a fact table, bloating it with zeros or dummy values, or (2) scatter event logic across dimension tables, making it impossible for analysts to independently query cross-dimensional combinations. A well-designed factless table becomes the single source of truth for event cardinality.

The key insight: if you can't name a numeric measure that belongs at the grain of your atomic event, you need a factless table. A job posting viewed by a user at a timestamp is an event; there's no inherent measure, only the fact that it occurred.

## Practice

**Problem:** You're asked to analyze "which job titles are viewed most by remote-work-seekers, and when?" The `job_postings_fact` table provided has only dimensions, no measure. How do you structure an event table to answer this without polluting your schema?

```sql
-- Factless fact table: job_view_events
CREATE TABLE job_view_events (
    job_view_id BIGINT PRIMARY KEY,
    job_id INT NOT NULL,
    user_id INT NOT NULL,
    view_date DATE NOT NULL,
    view_timestamp TIMESTAMP NOT NULL,
    FOREIGN KEY (job_id) REFERENCES jobs_dim(job_id),
    FOREIGN KEY (user_id) REFERENCES users_dim(user_id)
);

-- Query: job titles viewed by remote-work-seekers
SELECT 
    j.job_title_short,
    COUNT(DISTINCT jve.user_id) AS unique_remote_seekers,
    COUNT(jve.job_view_id) AS total_views,
    jve.view_date
FROM job_view_events jve
INNER JOIN jobs_dim j ON jve.job_id = j.job_id
INNER JOIN users_dim u ON jve.user_id = u.user_id
WHERE j.job_work_from_home = TRUE
  AND u.user_seeks_remote = TRUE
GROUP BY j.job_title_short, jve.view_date
ORDER BY total_views DESC;
```

## Notes

- **Mistake:** Forcing a dummy measure (e.g., `view_count = 1`) into a fact table. It works but signals poor design; use COUNT(fact_id) in queries instead.
- **Mistake:** Mixing events and transactions. A factless table is atomic; don't store aggregated summaries like "user viewed 5 jobs today" at the same grain as individual views.
- **Connection:** Bridge tables (many-to-many dimensions) often look like factless facts—both have no measures, only keys. The distinction is intent: bridges model a dimension relationship; factless facts model an event.
- **Revisit:** Grain definition. A factless table's grain must be as specific as your finest event timestamp or unique combination of keys. Ambiguous grain creates duplicate-counting bugs.
- **Adjacent topic:** Conformed dimensions. Factless fact tables depend on clean, shared dimension keys; misaligned dimension PKs will break cross-table joins.
