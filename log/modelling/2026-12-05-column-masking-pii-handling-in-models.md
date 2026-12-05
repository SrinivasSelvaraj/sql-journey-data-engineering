---
date: 2026-12-05
phase: modelling
topic: Column masking: PII handling in models
---

# Column masking: PII handling in models

*Data modelling and warehousing*

## Concept

Column masking hides or redacts personally identifiable information (PII) at the column level, so users can query a table without exposing sensitive data. Instead of building separate "safe" tables, you apply masks in the database or data warehouse layer—users see `***` or `NULL` or a hash, depending on role and policy. This matters because analysts often need aggregates (count job postings by location) without needing the raw street address or applicant email; masking lets them work with real data shapes while respecting privacy law (GDPR, CCPA) and compliance requirements.

Without masking, you either over-restrict access (everyone gets read-only views, slowing delivery) or over-expose data (junior analysts see names and phone numbers they shouldn't). Masking is the bridge: same schema, different views per role. It's especially critical in production warehouses where downstream jobs and dashboards depend on consistent column names and types, but different teams (marketing, finance, security) have different clearance levels.

## Practice

**Problem:** Your `job_postings_fact` table is shared across a recruiting team and an analytics team. Recruiters need `job_location` to contact candidates, but analytics only needs geographic regions for reporting. Storing full addresses exposes PII and creates compliance risk. How do you let analytics query the table without seeing individual addresses?

```sql
-- Create a masking policy (Snowflake syntax; similar in BigQuery, Redshift)
CREATE MASKING POLICY mask_location AS (val VARCHAR) RETURNS VARCHAR ->
  CASE
    WHEN CURRENT_ROLE() = 'ANALYTICS_ROLE'
      THEN REGEXP_REPLACE(val, '.+,\s*', '')  -- Keep state/country, strip street
    ELSE val
  END;

-- Apply the policy to the column
ALTER TABLE job_postings_fact
  MODIFY COLUMN job_location
  SET MASKING POLICY mask_location;

-- Analytics query sees "New York, USA" instead of "123 Main St, New York, USA"
SELECT job_title_short, COUNT(*) as postings
FROM job_postings_fact
GROUP BY job_title_short, job_location;
```

## Notes

- **Role-based vs. rule-based:** Role-based masking (shown above) is simplest; rule-based masks based on data content (e.g., "hide salaries over $200k"). Know your warehouse's native support—not all support both.
- **Masks don't prevent joins:** A masked column value can still be joined to unmasked data in another table. Combine masking with row-level security (RLS) if users shouldn't see certain *rows* at all.
- **Performance cost:** Masking adds CPU overhead per query. Test on large tables; consider whether materialized views (pre-masked tables) are cheaper for heavy workloads.
- **Schema transparency:** Document masking policies in your data dictionary (dbt docs, Collibra, etc.). Analysts need to know *why* salary appears NULL—it's not a bug if they lack permission.
- **Adjacent:** Data residency, encryption at rest, audit logging, and dynamic data masking (DDM) in ETL pipelines are related controls; masking alone isn't a complete privacy strategy.
