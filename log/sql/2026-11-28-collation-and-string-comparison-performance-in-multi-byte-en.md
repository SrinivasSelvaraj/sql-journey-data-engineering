---
date: 2026-11-28
phase: sql
topic: Collation and string comparison performance in multi-byte encodings
---

# Collation and string comparison performance in multi-byte encodings

*SQL for analytics and engineering*

## Concept

Collation defines how databases compare and sort strings, especially critical when dealing with multi-byte encodings like UTF-8 where characters can span 1–4 bytes. Without explicit collation awareness, `WHERE` clauses on text columns may miss rows due to case-sensitivity mismatches, `ORDER BY` may sort unexpectedly, and `JOIN` conditions on text fields can fail silently. Performance degrades because the database must apply collation rules at comparison time—binary comparisons are cheaper than linguistic comparisons, but linguistic collations handle diacritics and case folding correctly for real-world data.

The collation choice lives at the column level and query level. A column defined with `utf8mb4_unicode_ci` (case-insensitive) will treat "New York" and "new york" as equal, but queries run against columns with `utf8mb4_bin` (binary) will not. When joining or filtering across tables with mismatched collations, the database must perform collation coercion, adding CPU overhead and sometimes preventing index use.

In analytics and interview contexts, this matters most when: (1) filtering on location or job titles with inconsistent case, (2) joining fact tables on text identifiers that may differ in case or accent marks, (3) sorting or deduplicating text fields where collation directly affects result correctness and cardinality counts.

## Practice

**Problem:** You need to find all job postings for roles containing "data" in the title, then count unique job titles (case-insensitive). The `job_title_short` column uses `utf8mb4_bin` collation. Write a query that performs correctly and reason about collation impact on the `COUNT(DISTINCT)`.

```sql
SELECT 
  COUNT(DISTINCT LOWER(job_title_short)) AS unique_titles,
  COUNT(*) AS total_postings
FROM job_postings_fact
WHERE LOWER(job_title_short) LIKE '%data%'
ORDER BY unique_titles DESC;
```

**Reasoning:** 
- `LOWER()` explicitly converts all titles to lowercase before comparison, overriding the binary collation and ensuring "Data Analyst" and "data analyst" are treated identically.
- Without `LOWER()`, the binary collation would treat them as distinct in the `COUNT(DISTINCT)`, inflating cardinality.
- Using `LOWER()` in both `WHERE` and `SELECT` ensures consistency; however, if the column had been collated `utf8mb4_unicode_ci` from the start, `LOWER()` would be redundant and slower.
- An index on `job_title_short` cannot be used here because we're applying a function; a **generated column** `job_title_short_lower AS LOWER(job_title_short)` indexed would solve this in production.

## Notes

- **Collation coercion cost:** When joining `table_a.text_col (utf8mb4_bin)` to `table_b.text_col (utf8mb4_unicode_ci)`, the database coerces one side, preventing index pushdown and forcing a full table scan; always align collations at schema design time.
- **Case-insensitive filtering doesn't require collation change:** Use `LOWER()` or `UPPER()` in predicates rather than changing column collation; changing collation affects all queries and storage footprint.
- **Multi-byte encoding implications:** UTF-8 characters like "é" occupy 2–3 bytes; binary collation compares byte-by-byte (fast but linguistically wrong), while `utf8mb4_unicode_ci` compares grapheme clusters (slow but correct for accents and case).
- **Interview signal:** Mention collation in schema design when asked "why is your join slow?" or "why do your dedup counts differ across environments?"—this separates careful engineers from those unaware of hidden type coercion.
- **Related topics:** Character set encoding (utf8 vs utf8mb4), index selectivity under collation, locale-specific sorting (`utf8mb4_swedish_ci` vs `utf8mb4_general_ci`), and `COLLATE` clause in `SELECT` for one-off overrides.
