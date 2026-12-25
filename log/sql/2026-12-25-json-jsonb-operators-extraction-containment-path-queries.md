---
date: 2026-12-25
phase: sql
topic: JSON/JSONB operators: extraction, containment, path queries
---

# JSON/JSONB operators: extraction, containment, path queries

*SQL for analytics and engineering*

## Concept

JSON/JSONB operators allow you to extract, filter, and query semi-structured data directly in SQL without deserializing to application code. PostgreSQL's `->` (text), `->>` (returns text), `@>` (containment), `?` (key exists), and `jsonb_extract_path()` let you navigate nested objects and arrays efficiently. JSONB is the binary format that supports indexing (GIN, GiST) and is vastly faster than JSON for large documents.

The difference between extraction operators matters: `col->'key'` returns JSONB/JSON type (preserves structure), while `col->>'key'` returns text. Path queries like `col->'metadata'->'location'->>'city'` chain operators to reach deeply nested values. Without proper operator choice, you either lose type information, fail to use indexes, or write bloated string parsing logic.

This is critical in analytics when ingesting semi-structured data (API responses, logs, nested configs) or storing flexible schemas. Misusing operators kills query performance—a full table scan instead of an indexed JSONB containment check can mean the difference between 10ms and 10 seconds on millions of rows.

## Practice

**Problem:** The `job_location` column is stored as JSONB with structure `{"city": "...", "state": "...", "country": "..."}`. Find all job postings from the United States where the state is "California" or "Texas", and return the job title and the extracted city name. Order by most recent posting date.

```sql
SELECT
    job_title_short,
    job_location->>'city' AS city,
    job_posted_date
FROM job_postings_fact
WHERE job_location->>'country' = 'United States'
  AND job_location->>'state' IN ('California', 'Texas')
ORDER BY job_posted_date DESC;
```

**Alternative (using containment operator for exact matching):**
```sql
SELECT
    job_title_short,
    job_location->>'city' AS city,
    job_posted_date
FROM job_postings_fact
WHERE job_location @> '{"country": "United States", "state": "California"}'::jsonb
   OR job_location @> '{"country": "United States", "state": "Texas"}'::jsonb
ORDER BY job_posted_date DESC;
```

The first query is clearer for simple filters; the second leverages indexing better if you have a GIN index on `job_location`.

## Notes

- **Type casting trap:** Always cast string literals to `::jsonb` when using `@>` or other operators; `'{"key":"val"}'::jsonb` not `'{"key":"val"}'`.
- **Index strategy:** Create `CREATE INDEX idx_job_location_gin ON job_postings_fact USING GIN (job_location)` to accelerate containment and existence checks; path operators like `->` and `->>` benefit less unless you use expression indexes.
- **Operator selection:** Use `->>` when you need text for WHERE clauses or string comparisons; use `->` when chaining to preserve JSONB and enable further nesting.
- **NULL handling:** JSONB operators return NULL if the key doesn't exist or is NULL—wrap in `COALESCE()` or add `IS NOT NULL` checks to avoid silent data loss in analytics.
- **Adjacent topic:** Learn `jsonb_each()`, `jsonb_array_elements()`, and `jsonb_to_recordset()` for unnesting and transforming JSONB into relational rows; pairs well with this for ETL and denormalization tasks.
