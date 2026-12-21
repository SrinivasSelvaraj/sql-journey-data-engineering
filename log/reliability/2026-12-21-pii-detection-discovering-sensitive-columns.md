---
date: 2026-12-21
phase: reliability
topic: PII detection: discovering sensitive columns
---

# PII detection: discovering sensitive columns

*Quality, reliability and the professional layer*

## Concept

PII (personally identifiable information) detection is the systematic identification of columns containing sensitive data—names, emails, phone numbers, addresses, SSNs, IP addresses, and similar fields—that require special handling, encryption, or access controls. It matters because a single unmasked email in a downstream report or unencrypted customer ID in a data lake can create compliance violations (GDPR, CCPA, HIPAA) and erode trust. Without it, you export sensitive data to analytics tools, grant access to contractors, or archive backups without realizing what you're exposing. The difference between a junior engineer and an owner is that the owner scans the schema *before* building the pipeline, documents findings, and builds masking or access controls into the architecture from day one—not as an afterthought.

Detection happens at three levels: *naming conventions* (columns with "email," "phone," "ssn" in the name are obvious), *content inspection* (scanning sample rows for patterns like `XXX-XX-XXXX` for SSNs), and *metadata tagging* (maintaining a data dictionary that flags sensitive columns). The most reliable approach combines all three: regex pattern matching catches malformed SSNs; domain knowledge catches columns named ambiguously (like `identifier` or `code`); and business rules catch context-specific sensitivity (a postal code alone isn't PII, but zip + age + gender often is). Without a formal discovery process, sensitive columns hide in legacy tables, renamed fields, and encoded blobs—and you won't know until audit or breach forces the conversation.

## Practice

**Problem:** You're building a pipeline to load `job_postings_fact` into a shared analytics warehouse. Your stakeholders need location data to build a hiring geography dashboard. You need to identify which columns are sensitive, which can be shared safely, and which require transformation before export.

```sql
-- PII Discovery: scan schema and sample rows
SELECT 
  'job_id' AS column_name, 
  'LIKELY_PII' AS classification,
  'Unique identifier—may correlate to applicant records' AS reason
UNION ALL
SELECT 'job_title_short', 'SAFE', 'Generic job category'
UNION ALL
SELECT 'salary_year_avg', 'MODERATE', 'Salary ranges can re-identify when combined with location'
UNION ALL
SELECT 'job_work_from_home', 'SAFE', 'Boolean flag, non-identifying'
UNION ALL
SELECT 'job_posted_date', 'MODERATE', 'Timestamp can narrow re-identification; consider rounding to month'
UNION ALL
SELECT 'job_location', 'MODERATE', 'City + salary + title risks re-identification; apply generalization (state-level OK, zip-level not OK)';

-- Action: mask or aggregate before export
SELECT 
  NULL AS job_id,  -- drop entirely or hash if join needed later
  job_title_short,
  ROUND(salary_year_avg, -3) AS salary_year_avg_rounded,  -- round to nearest $1k
  job_work_from_home,
  DATE_TRUNC('month', job_posted_date) AS job_posted_month,  -- generalize timestamp
  SPLIT_PART(job_location, ',', -1) AS job_state  -- extract state only, drop city
FROM job_postings_fact;
```

## Notes

- **Column naming is unreliable:** A field called `user_code` or `reference_id` *looks* safe but may be a de-identified SSN or customer ID. Always inspect samples; never trust the name alone.
- **Re-identification risk is combinatorial:** A single column is often not PII, but salary + location + job title + posting date can triangulate to a real person. Document quasi-identifiers and build masking/aggregation rules, not just lists.
- **This connects to data cataloging and governance:** PII detection feeds into your data dictionary, lineage tracking, and access control policies. Document decisions once; reuse them across all downstream pipelines to avoid drift.
- **Common mistake: assuming anonymization is free:** Hashing, aggregating, and sampling all reduce analytic value. Partner with business stakeholders early to agree on acceptable utility vs. privacy tradeoffs; don't mask everything and ask forgiveness later.
- **Revisit after schema changes:** PII discovery is not a one-time audit. When columns are added, renamed, or combined, re-run your detection logic and update your data dictionary; stale metadata is worse than none.
