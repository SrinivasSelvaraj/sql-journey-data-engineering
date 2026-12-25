---
date: 2026-12-25
phase: sql
topic: Collation and locale-aware string comparison in queries
---

# Collation and locale-aware string comparison in queries

*SQL for analytics and engineering*

## Concept

Collation defines how databases compare and sort text strings—it specifies the character set (encoding) and the rules for ordering and equality. Without explicit collation, string comparisons may be case-sensitive, accent-sensitive, or locale-dependent in ways you don't expect. This matters most when filtering (`WHERE job_title_short = 'Data Engineer'`), joining on text columns, or sorting results; mismatched collations between columns or between your query intent and the database default can cause rows to be missed, joins to fail silently, or sort orders to seem random.

Different databases have different defaults: PostgreSQL defaults to `C` (binary comparison) or the server locale; MySQL defaults to `utf8mb4_general_ci` (case-insensitive); SQL Server uses SQL_Latin1_General_CI_AS (case-insensitive, accent-sensitive). When you query a column without specifying collation, you inherit the column's collation. If you're comparing text from different sources or systems, collation mismatch can silently exclude valid matches—for example, `'São Paulo'` might not equal `'Sao Paulo'` depending on accent-sensitivity settings.

## Practice

**Problem:** You need to find all job postings with locations containing "new york" (case and accent insensitive), and sort results alphabetically in a user-friendly way. Your `job_location` column is stored with `utf8_bin` collation (binary, case- and accent-sensitive). Write a query that returns job_id, job_title_short, and job_location for jobs matching the location filter.

```sql
SELECT 
  job_id,
  job_title_short,
  job_location
FROM job_postings_fact
WHERE job_location COLLATE utf8mb4_general_ci LIKE '%new york%'
ORDER BY job_location COLLATE utf8mb4_general_ci ASC;
```

Alternatively, for case-insensitive matching without accent sensitivity:
```sql
SELECT 
  job_id,
  job_title_short,
  job_location
FROM job_postings_fact
WHERE LOWER(job_location) LIKE LOWER('%new york%')
ORDER BY job_location ASC;
```

## Notes

- **Explicit beats implicit:** Always specify collation in WHERE, JOIN, and ORDER BY clauses when comparing text across systems or when case/accent sensitivity matters; don't rely on column defaults.
- **Common mistake:** Joining `users.email = job_postings.contact_email` without checking collation—if one is `utf8_bin` and the other is `utf8mb4_general_ci`, valid matches silently fail.
- **Performance trade-off:** Using functions like `LOWER()` or `COLLATE` in WHERE clauses can prevent index usage; consider storing normalized versions of text or choosing the right collation at table creation time.
- **Connects to:** Character encoding (UTF-8 vs. ASCII), database normalization (storing location variants separately), and index strategies (covering indexes for sorted text queries).
- **Revisit when:** Dealing with international data, joining tables from different systems, or debugging mysterious missing rows in text-heavy queries.
