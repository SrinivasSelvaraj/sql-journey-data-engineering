---
date: 2027-01-01
phase: modelling
topic: Accumulating fact tables: order lifecycle events
---

# Accumulating fact tables: order lifecycle events

*Data modelling and warehousing*

## Concept

An accumulating fact table tracks multiple milestones in a process lifecycle—in this case, order events from placement through fulfillment. Unlike a transaction fact table (one row per event) or periodic snapshot (one row per time period), an accumulating table has one row per order with multiple date columns capturing when each stage occurred: `order_placed_date`, `order_confirmed_date`, `order_shipped_date`, `order_delivered_date`. This design matters because it lets analysts measure cycle time between stages, identify bottlenecks, and correlate early signals with delivery outcomes—all in a single query without joining dozens of event records.

Without this structure, you force every consumer to either (1) assemble the timeline themselves from raw events, creating inconsistent logic across teams, or (2) ask you how to calculate "days from order to ship." An accumulating table is self-documenting: the column names tell you exactly what each date represents and what business milestone it marks. The tradeoff is that late-arriving facts are harder to handle—if an order is reshipped after delivery, you need a restatement strategy rather than a simple insert.

## Practice

**Problem:** Your analytics team wants to identify which job postings stay open the longest before being filled. You have a `job_postings_fact` table but it only records `job_posted_date`. Design an accumulating fact table schema and write a query to find jobs still open after 60 days.

```sql
-- Accumulating fact table schema
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(50),
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE NOT NULL,
  job_first_application_date DATE,
  job_filled_date DATE,
  job_closed_date DATE,
  dbt_updated_at TIMESTAMP
);

-- Query: jobs open >60 days (either still open or took >60 days to fill)
SELECT
  job_id,
  job_title_short,
  job_posted_date,
  COALESCE(job_filled_date, CURRENT_DATE) AS lifecycle_end_date,
  COALESCE(job_filled_date, CURRENT_DATE) - job_posted_date AS days_open
FROM job_postings_fact
WHERE COALESCE(job_filled_date, CURRENT_DATE) - job_posted_date > 60
ORDER BY days_open DESC;
```

## Notes

- **NULL handling is critical:** Use `COALESCE` and define what NULL means explicitly (still open vs. data not yet received). Document this in your metadata layer so downstream users don't misinterpret missing dates.
- **Late-arriving facts:** If a job gets re-opened after being marked filled, you'll need a restatement/version strategy (e.g., `dbt_updated_at`, surrogate keys) rather than updating in place, to preserve audit trails.
- **Bridge to event tables:** Keep a companion `job_posting_events` table (grain: one row per event) for detailed analysis. The accumulating table is for high-level lifecycle queries; events are for forensics.
- **Grain clarity matters:** Every row represents one job posting. Ensure this is obvious in documentation—confusion here breaks downstream joins and metrics.
- **Related: periodic snapshots** (e.g., "job status on the 1st of each month") solve a different problem—use accumulating for milestone tracking, snapshots for "what was true at a point in time."
