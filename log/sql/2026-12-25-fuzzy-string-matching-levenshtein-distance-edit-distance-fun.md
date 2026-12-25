---
date: 2026-12-25
phase: sql
topic: Fuzzy string matching: Levenshtein distance, edit distance functions
---

# Fuzzy string matching: Levenshtein distance, edit distance functions

*SQL for analytics and engineering*

## Concept

Levenshtein distance (edit distance) measures the minimum number of single-character edits—insertions, deletions, substitutions—needed to transform one string into another. In data engineering, this is essential for deduplication, entity resolution, and data quality checks when exact matches fail. For example, "Data Engineer" vs. "Data Enginer" (typo) or "NYC" vs. "New York City" have small edit distances despite surface differences.

Without fuzzy matching, you lose records during joins, duplicate entities in your fact tables, and corrupt analytics downstream. In SQL, most databases don't have native edit-distance functions (PostgreSQL has `levenshtein()` via `fuzzystrmatch`; others require UDFs or external tools). The cost is high for large datasets—O(n×m) comparison between strings of length n and m—so you must be strategic: filter candidates first, only compute distance on remaining rows, and set a reasonable threshold (usually 1–2 for strict matching, 3+ for looser matching).

Understanding edit distance helps you reason about data quality pipelines: when to enforce exact matching vs. tolerating variation, how to cluster similar job titles or company names, and when fuzzy joins are worth the computational expense versus a reference lookup table or manual curation.

## Practice

**Problem:** You're building a deduplication pipeline for job postings. Marketing sometimes posts the same role under slightly different titles (e.g., "Data Engineer" vs. "Data Enginner" or "Machine Learning Engineer" vs. "ML Engineer"). Write a query to identify potential duplicate job postings within the same location, where the job titles are similar (edit distance ≤ 2) and posted within 7 days of each other. Return job_id, job_title_short, job_posted_date, and the computed distance.

```sql
-- PostgreSQL (requires fuzzystrmatch extension)
WITH candidates AS (
  SELECT 
    a.job_id AS job_id_a,
    b.job_id AS job_id_b,
    a.job_title_short AS title_a,
    b.job_title_short AS title_b,
    a.job_posted_date AS date_a,
    b.job_posted_date AS date_b,
    a.job_location,
    levenshtein(LOWER(a.job_title_short), LOWER(b.job_title_short)) AS edit_distance
  FROM job_postings_fact a
  INNER JOIN job_postings_fact b
    ON a.job_location = b.job_location
    AND a.job_id < b.job_id  -- avoid self-joins and duplicates
    AND ABS(EXTRACT(DAY FROM a.job_posted_date - b.job_posted_date)) <= 7
)
SELECT 
  job_id_a,
  job_id_b,
  title_a,
  title_b,
  date_a,
  date_b,
  job_location,
  edit_distance
FROM candidates
WHERE edit_distance <= 2
ORDER BY job_location, edit_distance, date_a;
```

## Notes

- **Threshold tuning is critical:** Distance = 1 catches typos; 2–3 catches abbreviations and word order changes; >3 risks false positives. Validate thresholds against your domain.
- **Performance trap:** Fuzzy joins are O(n²) on candidate sets. Always pre-filter with exact conditions (location, date range, salary band) before computing distance; use `job_id < job_id_b` to halve comparisons.
- **Platform-specific implementation:** PostgreSQL has `levenshtein()`; Snowflake/BigQuery require UDF or approximate matching via N-gram indexing; some teams use external tools (Apache Spark with libraries, Python microservices) for large-scale fuzzy matching, then load results back into SQL.
- **Alternative approaches worth exploring:** N-gram similarity (faster, probabilistic), Jaro-Winkler distance (better for names and shorter strings), or phonetic matching (Soundex/Metaphone) for domain-specific cases like company or person names.
- **Connect to data contracts:** Fuzzy matching surfaces upstream quality issues. Consider whether the source should enforce consistency before it reaches your warehouse, rather than fixing in SQL after the fact.
