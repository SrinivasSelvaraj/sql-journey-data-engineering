---
date: 2026-12-06
phase: modelling
topic: Accumulating snapshots: multi-stage process tracking
---

# Accumulating snapshots: multi-stage process tracking

*Data modelling and warehousing*

## Concept

An accumulating snapshot tracks the progression of a multi-stage process—hiring pipeline, order fulfillment, loan application—by recording key milestones as new rows or updated dimensions rather than overwriting state. Each row captures the entity at a specific stage transition, preserving the complete journey. This differs from periodic snapshots (daily company state) and transaction tables (individual events); it's purpose-built for answering "how long did stage X take?" and "what % reached stage Y?"

Accumulating snapshots matter when you need to analyze cycle time, conversion rates, or stage-to-stage bottlenecks. Without them, you either lose history (overwriting updates), fragment logic across multiple fact tables, or force analysts to reconstruct timelines from raw events. The schema must include date fields for each stage entry and exit so queries don't require business logic buried in ETL.

The critical design decision is deciding which stage transitions to capture and whether to use a single fact row (updated as stages complete) or append-only staging (new row per stage). Single-row updates simplify recent state queries but require careful SCD handling; append-only preserves full audit but needs deduplication logic downstream.

## Practice

**Problem:** You need to track job applications through hiring stages—application submitted, screening passed, interview scheduled, offer made, hired. The job_postings_fact table has job metadata, but you need to model candidate application progress. Build a schema that lets analysts query "what % of screened applicants received interviews?" and "average days from screening to interview?" without recalculating state.

```sql
CREATE TABLE application_accumulating_snapshot (
    application_id INT,
    candidate_id INT,
    job_id INT,
    
    -- Stage transition dates (NULL until reached)
    application_submitted_date DATE NOT NULL,
    screening_started_date DATE,
    screening_completed_date DATE,
    interview_scheduled_date DATE,
    interview_completed_date DATE,
    offer_made_date DATE,
    hire_date DATE,
    
    -- Most recent stage for filtering
    current_stage VARCHAR(50),
    
    -- Load tracking
    dbt_updated_at TIMESTAMP,
    
    PRIMARY KEY (application_id)
);

-- Query: conversion rate from screening to interview
SELECT 
    COUNT(DISTINCT CASE WHEN screening_completed_date IS NOT NULL THEN application_id END) as screened,
    COUNT(DISTINCT CASE WHEN interview_scheduled_date IS NOT NULL THEN application_id END) as interviewed,
    ROUND(100.0 * COUNT(DISTINCT CASE WHEN interview_scheduled_date IS NOT NULL THEN application_id END) 
          / COUNT(DISTINCT CASE WHEN screening_completed_date IS NOT NULL THEN application_id END), 2) as conversion_pct
FROM application_accumulating_snapshot;

-- Query: average cycle time from screening to interview
SELECT 
    AVG(DATE_DIFF(day, screening_completed_date, interview_scheduled_date)) as avg_days_screening_to_interview
FROM application_accumulating_snapshot
WHERE screening_completed_date IS NOT NULL AND interview_scheduled_date IS NOT NULL;
```

## Notes

- **NULL vs. 0 vs. future dates:** Use NULLs for unreached stages, never encode missing stages as zeros or placeholders. This makes aggregations self-documenting and prevents false positive matches.
- **Update frequency matters:** Decide upfront if this table is updated daily (slow-changing dimensions with upserts) or event-driven (append only, then deduplicate on load). Upserts are easier for analysts but risky if late-arriving data corrupts prior stages.
- **Connects to:** SCD Type 2 (dimension history), fact table grain (is application the atom?), and pipeline observability (can you track ETL latency per stage?). This often sits alongside a transactions fact table of individual events.
- **Common trap:** Mixing stage dates with derived metrics (e.g., days_in_stage). Compute those in views or reporting layer so the base table stays clean and reusable.
- **Revisit:** How you handle re-opened applications (candidate rejected then reapplied) or stage reversals (screening failed then restarted). Schema must enforce whether these are new application_ids or stage-date overwrites.
