---
date: 2026-12-24
phase: sql
topic: UNION vs UNION ALL: duplicate elimination cost
---

# UNION vs UNION ALL: duplicate elimination cost

*SQL for analytics and engineering*

## Concept

**UNION** removes duplicate rows from the combined result set, while **UNION ALL** keeps all rows including duplicates. The cost difference is significant: UNION requires a sort or hash operation to identify and eliminate duplicates, adding CPU and memory overhead. UNION ALL simply concatenates result sets and is therefore faster.

In analytics and engineering, this matters because high-volume queries amplified across millions of rows can see 2–10× performance degradation with unnecessary UNION. Use UNION only when you genuinely need deduplication—typically when combining overlapping datasets where the same record might appear in multiple source tables. Without understanding this cost, you'll write slow queries that scale poorly and waste cluster resources.

The duplicate elimination happens *after* both SELECT statements execute, so UNION doesn't prevent the work of querying the underlying tables—it only adds post-processing overhead. If your data model already guarantees no overlaps (e.g., partitioned by date or region), UNION is wasted computation.

## Practice

**Problem:** You're building a consolidated view of tech job postings. Your data comes from two ingestion pipelines that occasionally have overlapping records (same job_id posted on the same date). You need a deduplicated list of all unique job postings with salary data, then filter to only remote work positions posted after 2023-01-01.

```sql
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_posted_date
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND job_posted_date > '2023-01-01'

UNION

SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_posted_date
FROM job_postings_fact_archive
WHERE job_work_from_home = TRUE
  AND job_posted_date > '2023-01-01'
ORDER BY job_posted_date DESC;
```

The UNION here is justified because `job_postings_fact` and `job_postings_fact_archive` overlap. If the WHERE clause already filtered to non-overlapping date ranges, you'd use UNION ALL instead.

## Notes

- **Filter before UNION, not after**: Push WHERE conditions into each SELECT branch so UNION only deduplicates the reduced result sets, not millions of raw rows.
- **UNION ALL + subquery with DISTINCT**: Sometimes a performant alternative is `UNION ALL` followed by a wrapping `SELECT DISTINCT`, which lets the query planner optimize differently than UNION's implicit dedup.
- **Watch the data type alignment**: UNION requires all columns to be compatible types; mismatches cause implicit casting overhead and potential data loss.
- **Monitor sort costs in EXPLAIN**: UNION triggers a sort or hash aggregate step; check your query plan to see if that's the bottleneck (often is on large datasets).
- **Related concepts**: INTERSECT and EXCEPT also trigger duplicate elimination; DISTINCT has the same cost pattern as UNION; consider window functions or EXISTS joins as alternatives for some dedupe scenarios.
