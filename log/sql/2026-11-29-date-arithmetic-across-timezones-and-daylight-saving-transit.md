---
date: 2026-11-29
phase: sql
topic: Date arithmetic across timezones and daylight saving transitions
---

# Date arithmetic across timezones and daylight saving transitions

*SQL for analytics and engineering*

## Concept

Date arithmetic becomes treacherous across timezones and DST transitions because calendar math and wall-clock math diverge. A job posted at 11 PM EST on March 10 is not the same instant as 11 PM EDT on March 11—the clock *springs forward* at 2 AM, so that hour doesn't exist. When you add `INTERVAL '1 day'` to a timestamp, most databases add 86,400 seconds (UTC-safe) but *display* it in the session timezone, which may have shifted DST status. The result: queries filtering by "jobs posted in the last 24 hours" or "posted after 2 AM on DST transition day" silently produce wrong row counts or miss data entirely.

The core issue is conflating three distinct concepts: **UTC instant** (absolute point in time), **calendar date** (locale-dependent), and **local time** (what a clock shows). Without explicit timezone handling, you risk:
- Filtering logic that skips or double-counts transition hours
- Interval arithmetic that shifts unexpectedly when DST changes mid-query
- Inconsistent results when the same query runs before/after DST cutover

The practical fix: always store timestamps in UTC, perform arithmetic in UTC, and only convert to local time for display or business-logic boundaries (e.g., "jobs posted between 9 AM–5 PM *in the job's local timezone*").

## Practice

**Problem:** You need to find all job postings from the last 24 hours, where "last 24 hours" means the most recent full calendar day *in the job's local timezone* (inferred from job_location). Handle DST correctly so that a query run on a DST transition day counts exactly 24 hours, not 23 or 25.

```sql
-- Assume job_posted_date is stored as TIMESTAMP WITH TIME ZONE (UTC)
-- and job_location is a string like 'New York, NY' or 'London, UK'

WITH timezone_map AS (
  SELECT 'New York, NY' AS location, 'America/New_York' AS tz
  UNION ALL SELECT 'San Francisco, CA', 'America/Los_Angeles'
  UNION ALL SELECT 'London, UK', 'Europe/London'
  -- ... extend as needed
)
SELECT
  jp.job_id,
  jp.job_title_short,
  jp.job_posted_date AT TIME ZONE 'UTC' AS posted_utc,
  jp.job_posted_date AT TIME ZONE tm.tz AS posted_local,
  EXTRACT(DAY FROM jp.job_posted_date AT TIME ZONE tm.tz) AS posted_day
FROM job_postings_fact jp
LEFT JOIN timezone_map tm ON jp.job_location = tm.location
WHERE
  -- Subtract exactly 24 hours (86400 seconds) in UTC, then compare calendar dates in local tz
  DATE(jp.job_posted_date AT TIME ZONE tm.tz)
  >= DATE(CURRENT_TIMESTAMP AT TIME ZONE tm.tz - INTERVAL '1 day')
  AND
  DATE(jp.job_posted_date AT TIME ZONE tm.tz)
  <= DATE(CURRENT_TIMESTAMP AT TIME ZONE tm.tz)
ORDER BY jp.job_posted_date DESC;
```

**Why this works:** `AT TIME ZONE` converts the UTC timestamp to local time *before* `DATE()` extraction, so DST shifts are accounted for in the calendar math. Subtracting the interval in UTC ensures exactly 24 hours, then converting to local tz for date comparison gives you the right calendar day boundary.

## Notes

- **Mistake: mixing `DATE` and timezone conversion order.** `DATE(col AT TIME ZONE 'X')` is correct; `DATE(col) AT TIME ZONE 'X'` fails (you're converting a date, not a timestamp). Always convert timestamp → local tz → extract calendar component.
- **Mistake: assuming `CURRENT_TIMESTAMP` is always UTC.** It's the session-local time. Use `CURRENT_TIMESTAMP AT TIME ZONE 'UTC'` or `NOW() AT TIME ZONE 'UTC'` to be explicit, then shift to target tz.
- **Adjacent topic: OLAP/warehouse schema design.** Use a date dimension table with pre-computed local calendar boundaries if queries frequently filter by "day in location tz"; compute once, join fast. Store facts in UTC, join to dim via UTC-to-local mapping.
- **Adjacent topic: query plan impact.** `DATE(col AT TIME ZONE 'X')` may prevent index usage on `col` (function call on indexed column). If performance matters, pre-materialize a `job_posted_date_local` column or use partition pruning on UTC ranges, then filter local tz in application code.
- **Revisit: test on DST transition dates** (March 10–12 in US, Oct 24–26 in EU, etc.). Write unit tests that verify 24-hour and date-boundary queries produce identical counts before and after transitions; this catches off-by-one errors that only surface
