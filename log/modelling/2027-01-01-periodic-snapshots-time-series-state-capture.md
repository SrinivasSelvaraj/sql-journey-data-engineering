---
date: 2027-01-01
phase: modelling
topic: Periodic snapshots: time-series state capture
---

# Periodic snapshots: time-series state capture

*Data modelling and warehousing*

## Concept

A periodic snapshot captures the state of a slowly-changing dimension or fact at regular intervals (daily, weekly, monthly), storing each version with its own row and a valid-from/valid-to timestamp or version number. This pattern is essential when you need to answer historical questions: "What was the salary range for this role last quarter?" or "How many open positions did we have on each day?" Without snapshots, you either lose history (overwriting old values) or conflate point-in-time state with transactional events.

The core problem: a job posting's salary, location, or remote status can change before it closes. If you only keep the current row, you cannot reconstruct what the listing looked like on day 30. Snapshots solve this by treating each day (or interval) as immutable; queries can filter to a specific date and see exactly what was true then. This is distinct from Change Data Capture (CDC), which logs *why* things changed; snapshots just record the consolidated *state*.

When periodic snapshots matter most: retention analysis, trend comparison, SLA validation ("What % of postings stayed remote-friendly throughout their lifecycle?"), and rebuilding historical dashboards without re-running old reports. Without them, you either maintain a Type II Slowly Changing Dimension (complex joins), or you lose auditability.

## Practice

**Problem:** You need to report on salary trends for "Data Engineer" roles: average salary this month vs. last month, and identify which postings raised their offer. Your current table overwrites salary_year_avg whenever a job updates its listing.

```sql
-- Periodic snapshot table: one row per job per snapshot date
CREATE TABLE job_postings_snapshot (
    snapshot_date DATE,
    job_id INT,
    job_title_short VARCHAR,
    salary_year_avg DECIMAL,
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR,
    PRIMARY KEY (snapshot_date, job_id)
);

-- Query: average salary for Data Engineers, this month vs. last month
WITH salary_compare AS (
    SELECT
        snapshot_date,
        job_title_short,
        AVG(salary_year_avg) AS avg_salary,
        LAG(AVG(salary_year_avg)) 
            OVER (PARTITION BY job_title_short ORDER BY snapshot_date) AS prev_month_avg
    FROM job_postings_snapshot
    WHERE job_title_short = 'Data Engineer'
      AND snapshot_date IN (
          DATE_TRUNC('month', CURRENT_DATE),
          DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month')
      )
    GROUP BY snapshot_date, job_title_short
)
SELECT
    snapshot_date,
    avg_salary,
    prev_month_avg,
    ROUND(((avg_salary - prev_month_avg) / prev_month_avg * 100), 2) AS pct_change
FROM salary_compare;

-- Query: jobs that increased salary between two snapshots
SELECT
    curr.job_id,
    curr.job_title_short,
    prev.salary_year_avg AS salary_last_snapshot,
    curr.salary_year_avg AS salary_current,
    curr.salary_year_avg - prev.salary_year_avg AS salary_increase
FROM job_postings_snapshot curr
JOIN job_postings_snapshot prev
    ON curr.job_id = prev.job_id
    AND prev.snapshot_date = DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month')
    AND curr.snapshot_date = DATE_TRUNC('month', CURRENT_DATE)
WHERE curr.salary_year_avg > prev.salary_year_avg
ORDER BY salary_increase DESC;
```

## Notes

- **Snapshot cadence trade-off:** Daily snapshots give precision but multiply storage and query cost; weekly or monthly is often sufficient. Choose based on how fast state changes and how granular your reporting needs are.
- **Deduplication & staleness:** If a job doesn't update between snapshots, you still store an identical row. This is intentional for time-series continuity, but wasteful; consider delta-only storage or treating absence as "no change" on query.
- **Slowly Changing Dimensions (SCD) connection:** Type II SCD (with valid_from/valid_to timestamps) is more granular and captures *every* change. Periodic snapshots are simpler for regularly-spaced intervals but sacrifice change-level detail.
- **Common mistake:** Confusing snapshots with full-table backups. Snapshots are intentional semantic captures at a business interval; backups are recovery copies and should be separate.
- **Adjacencies:** This pattern pairs with fact tables (events) to answer "what was the context when X happened?" (e.g., job posting metadata at the moment an application arrived). Also worth revisiting: late-arriving dimensions and handling late-arriving updates to historical snapshots.
