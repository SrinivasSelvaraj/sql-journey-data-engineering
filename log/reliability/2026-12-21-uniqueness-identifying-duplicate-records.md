---
date: 2026-12-21
phase: reliability
topic: Uniqueness: identifying duplicate records
---

# Uniqueness: identifying duplicate records

*Quality, reliability and the professional layer*

## Concept

Duplicate record identification is about finding when the same logical entity appears multiple times in your dataset. This is distinct from *deduplication* (removing them)—first you must reliably detect them. Duplicates arise from many sources: ETL reruns, API pagination errors, multiple source systems feeding the same table, or timestamp misalignment during incremental loads. Without robust duplicate detection, you corrupt aggregations (inflated counts, overstated metrics), break referential integrity, and lose trust in downstream dashboards and ML models.

The challenge is defining what "duplicate" means for your domain. Is it an exact row match? A match on key columns only? Should soft deletes or status changes create new records? A professional data engineer doesn't assume—they codify the business rule and test against it systematically.

## Practice

**Problem:** You're loading `job_postings_fact` daily from an external API. Some days the same job posting (same `job_id`, same `job_posted_date`) appears twice in the raw data. You need to flag and count these duplicates before deciding whether to keep the first occurrence or investigate further.

```sql
WITH ranked_postings AS (
  SELECT 
    job_id,
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location,
    ROW_NUMBER() OVER (
      PARTITION BY job_id, job_posted_date 
      ORDER BY job_posted_date DESC
    ) AS row_rank
  FROM job_postings_fact
)
SELECT 
  job_id,
  job_posted_date,
  COUNT(*) AS duplicate_count,
  SUM(CASE WHEN row_rank > 1 THEN 1 ELSE 0 END) AS excess_rows
FROM ranked_postings
GROUP BY job_id, job_posted_date
HAVING COUNT(*) > 1
ORDER BY duplicate_count DESC;
```

## Notes

- **Mistake:** Assuming exact row match is the right duplicate key. Always confirm with the business owner which columns define uniqueness; `job_id` alone might not be sufficient if the same position is reposted.
- **Mistake:** Deduplicating without logging. Keep a `duplicates_removed` metric in your monitoring layer so you catch sudden spikes that signal upstream problems.
- **Connection:** Relates directly to data quality dimensions (completeness, consistency) and to slowly changing dimensions in dimensional modeling—how do you handle updates to existing entities?
- **Connection:** Row numbering and window functions are your tools here; mastering `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` for different dedup scenarios is table stakes.
- **Revisit:** When you scale to billions of rows, exact-match dedup becomes expensive; consider probabilistic techniques (fuzzy matching, MinHash) for near-duplicates and cost optimization.
