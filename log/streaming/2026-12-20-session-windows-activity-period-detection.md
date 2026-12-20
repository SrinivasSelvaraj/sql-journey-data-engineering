---
date: 2026-12-20
phase: streaming
topic: Session windows: activity period detection
---

# Session windows: activity period detection

*Streaming and distributed processing*

## Concept

Session windows detect periods of continuous activity separated by gaps of inactivity. Unlike fixed time windows (hourly, daily) that tick regardless of data, session windows are *data-driven*—they group events together as long as they keep arriving within a timeout threshold, then close when silence exceeds that threshold. This matters for streaming because real activity often clusters: a user browsing for 15 minutes, then gone for an hour, then browsing again should produce two separate sessions, not one artificially split by wall-clock hour boundaries.

Without session windows, you either lose the narrative of user intent (fixed windows mix unrelated actions) or you're forced to retroactively stitch events together in batch, defeating the purpose of streaming. Session detection is essential for real-time dashboards (online user counts, active cohorts), fraud detection (spotting abandoned-then-resumed account access), and product analytics (session conversion rates, bounce detection).

The timeout parameter is critical: set it too short and a momentary network delay fragments one logical session into many; set it too long and you conflate separate user intents. Most streaming platforms (Kafka Streams, Flink, Spark Structured Streaming) offer session window operators with configurable gap thresholds, but the semantics and late-arrival handling vary.

## Practice

**Problem:** You need to detect job-search sessions from a stream of job posting views. A session ends if 30 minutes pass without a new view. For each session, calculate total jobs viewed and average salary. Assume `user_id` and `view_timestamp` are in the stream (not in the schema given).

```sql
-- Using Spark Structured Streaming with session windows
SELECT
  user_id,
  window(view_timestamp, '5 minutes', '30 minutes') AS session_window,
  COUNT(DISTINCT job_id) AS jobs_viewed,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary_in_session,
  COLLECT_LIST(job_title_short) AS job_titles
FROM job_posting_views
GROUP BY
  user_id,
  session_window(view_timestamp, '30 minutes')  -- 30-minute inactivity gap closes session
ORDER BY user_id, session_window.start
```

**Expected insight:** User 42 views 7 jobs over 12 minutes (avg salary $95k), then goes silent. At the 30-minute mark with no new events, that session closes. If they return 2 minutes later, a new session window opens.

## Notes

- **Timeout is not window duration:** the gap size determines when sessions *close*, not how long they last—sessions can be 1 minute or 2 hours depending on activity.
- **Late arrivals are tricky:** an event arriving 35 minutes after the last one in a session usually starts a new session, but some systems allow configurable grace periods; understand your platform's semantics.
- **Stateful processing cost:** session windows require the streaming engine to maintain open state for each user/key; too many concurrent sessions can bloat memory—consider max session age and garbage collection settings.
- **Connects to:** watermarking (when to declare a session truly closed), allowed lateness (do delayed events resurrect a closed session?), and event-time vs. processing-time (which clock drives the timeout?).
- **Common mistake:** confusing session windows with tumbling windows on user behavior—tumbling windows are fixed ducts, sessions are event-driven; pick based on whether you care about wall-clock alignment or activity patterns.
