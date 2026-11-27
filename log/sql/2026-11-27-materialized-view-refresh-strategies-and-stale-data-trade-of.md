---
date: 2026-11-27
phase: sql
topic: Materialized view refresh strategies and stale data trade-offs
---

# Materialized view refresh strategies and stale data trade-offs

*SQL for analytics and engineering*

## Concept

A materialized view is a physical table storing query results, not a live view—it trades freshness for performance. Unlike virtual views that recompute on every access, materialized views enable sub-second analytics queries by pre-aggregating or joining expensive operations. The refresh strategy determines the trade-off: full refresh rewrites the entire table (safe, slow, blocks reads); incremental refresh only processes new/changed rows (fast, complex, risk of inconsistency); and scheduled refresh at off-peak hours (predictable staleness, acceptable lag).

Stale data becomes critical when analytics drive real-time decisions. A materialized view of job postings refreshed hourly might show yesterday's salary ranges, misleading hiring strategies. Without a deliberate refresh strategy, you either accept unbounded staleness (users make decisions on wrong data) or pay continuous recomputation costs that negate the materialized view's benefit. The break-even is finding the minimum refresh frequency where staleness cost (wrong decisions) ≤ refresh cost (CPU, I/O, lock contention).

The key design decision: *can you afford N hours of stale data?* If hiring depends on real-time salary benchmarks, 1-hour lag is acceptable; 24-hour lag is not. If dashboards show weekly trends, daily refresh suffices. Build refresh logic to match business SLAs, not technical convenience.

## Practice

**Problem:** You maintain a materialized view for a hiring analytics dashboard showing average salary by job title, updated daily at 2 AM. Marketing reports that displayed salaries are off by 5–10% mid-day. New high-paying job postings arrive throughout the day but aren't reflected until tomorrow's refresh. Design an incremental refresh strategy that captures new postings posted after the last refresh without full table recomputation.

```sql
-- Step 1: Create materialized view with metadata for incremental refresh
CREATE TABLE mv_avg_salary_by_title (
    job_title_short VARCHAR,
    avg_salary DECIMAL(10,2),
    posting_count INT,
    last_refresh_time TIMESTAMP,
    PRIMARY KEY (job_title_short)
);

-- Step 2: Track last successful refresh timestamp
CREATE TABLE mv_refresh_log (
    view_name VARCHAR,
    last_refresh_time TIMESTAMP,
    refresh_duration_seconds INT
);

-- Step 3: Initial full refresh (runs once daily at 2 AM)
INSERT INTO mv_avg_salary_by_title
SELECT 
    job_title_short,
    AVG(salary_year_avg) as avg_salary,
    COUNT(*) as posting_count,
    CURRENT_TIMESTAMP as last_refresh_time
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
GROUP BY job_title_short;

INSERT INTO mv_refresh_log 
VALUES ('mv_avg_salary_by_title', CURRENT_TIMESTAMP, 15);

-- Step 4: Incremental refresh (runs every hour after initial refresh)
WITH last_refresh AS (
    SELECT last_refresh_time 
    FROM mv_refresh_log 
    WHERE view_name = 'mv_avg_salary_by_title'
    ORDER BY last_refresh_time DESC 
    LIMIT 1
),
new_postings AS (
    SELECT 
        job_title_short,
        AVG(salary_year_avg) as avg_salary,
        COUNT(*) as posting_count
    FROM job_postings_fact
    WHERE salary_year_avg IS NOT NULL
        AND job_posted_date > (SELECT last_refresh_time FROM last_refresh)
    GROUP BY job_title_short
)
UPDATE mv_avg_salary_by_title mv
SET 
    avg_salary = (
        (mv.avg_salary * mv.posting_count + np.avg_salary * np.posting_count) 
        / (mv.posting_count + np.posting_count)
    ),
    posting_count = mv.posting_count + np.posting_count,
    last_refresh_time = CURRENT_TIMESTAMP
FROM new_postings np
WHERE mv.job_title_short = np.job_title_short;

-- Insert new titles not yet in MV from recent postings
INSERT INTO mv_avg_salary_by_title
SELECT 
    job_title_short,
    AVG(salary_year_avg),
    COUNT(*),
    CURRENT_TIMESTAMP
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
    AND job_posted_date > (SELECT last_refresh_time FROM mv_refresh_log 
                           WHERE view_name = 'mv_avg_salary_by_title' 
                           LIMIT 1)
    AND job_title_short NOT IN (SELECT job_title_short FROM mv_avg_salary_by_title)
GROUP BY job_title_short;

UPDATE mv_refresh_log 
SET last_refresh_time = CURRENT_TIMESTAMP, 
    refresh_duration_seconds = 2
WHERE view_name = 'mv_avg_salary_by_title';
```

## Notes

- **Averaging trap:** Incre
