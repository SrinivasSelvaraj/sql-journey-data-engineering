---
date: 2026-12-06
phase: modelling
topic: Customer dimension: golden record deduplication strategy
---

# Customer dimension: golden record deduplication strategy

*Data modelling and warehousing*

## Concept

A golden record is the single, authoritative version of a customer across all touchpoints—a deduplicated dimension table that becomes the source of truth for joins in your fact tables. Without it, the same customer appears as multiple rows due to name variations, email changes, address updates, or system migrations, causing metric fragmentation: one dashboard shows 1M customers, another shows 1.2M, and nobody trusts the numbers.

Deduplication strategy means deciding *how* to identify the same customer and *which* attributes win when records conflict. Common approaches include deterministic matching (exact email, phone, ID), probabilistic matching (fuzzy name + address similarity), or manual review for edge cases. The choice depends on your data quality: clean transactional systems may use rule-based logic, while messy CRM data requires machine learning or domain expertise.

Building a golden record dimension prevents downstream chaos: fact tables join cleanly to one customer key, slowly-changing dimension (SCD) logic tracks historical changes, and reporting teams don't need to ask you why their revenue-per-customer differs by report.

## Practice

**Problem:** You have job_postings_fact data, but you notice the same employer appears as "ACME Corp", "Acme Corporation", and "ACME CORP" across different rows. When you aggregate hiring volume by employer, the numbers are split across three records instead of consolidated. How do you build a deduplicated employer golden record to join against?

```sql
-- Step 1: Create staging layer with match keys
WITH employer_staging AS (
  SELECT DISTINCT
    job_location,
    UPPER(TRIM(job_title_short)) AS employer_name_clean,
    MIN(job_id) AS first_seen_job_id,
    COUNT(DISTINCT job_id) AS posting_count
  FROM job_postings_fact
  GROUP BY job_location, UPPER(TRIM(job_title_short))
)
-- Step 2: Assign deterministic golden record key
, employer_golden AS (
  SELECT
    ROW_NUMBER() OVER (ORDER BY job_location, employer_name_clean) AS employer_key,
    job_location,
    employer_name_clean AS employer_name_canonical,
    first_seen_job_id,
    posting_count,
    CURRENT_TIMESTAMP AS load_date
  FROM employer_staging
)
-- Step 3: Join back to fact and validate
SELECT
  eg.employer_key,
  eg.employer_name_canonical,
  jpf.salary_year_avg,
  jpf.job_posted_date
FROM job_postings_fact jpf
INNER JOIN employer_golden eg
  ON UPPER(TRIM(jpf.job_title_short)) = eg.employer_name_clean
  AND jpf.job_location = eg.job_location;
```

## Notes

- **Mistake: Assuming exact match is enough.** Real names have suffixes ("Inc", "LLC"), encoding issues ("Café" vs "Cafe"), and typos. Add normalization (trim, uppercase, regex) before comparing.
- **SCD Type 2 matters here.** Once you assign a golden record key, track *when* attributes changed (e.g., company name rebrand). Store `valid_from` and `valid_to` dates so historical fact joins remain accurate.
- **Probabilistic matching scales; deterministic doesn't.** For high-volume, low-quality data, Levenshtein distance or ML embeddings (e.g., semantic similarity) catch fuzzy duplicates that rules miss—but require maintenance and tuning.
- **Document your match rules as a data contract.** Write down: "We merge records if phone number matches AND address distance < 2km, else manual review." This prevents surprise deduplication behavior during audits.
- **Connect to data quality:** Golden records expose upstream issues. High merge rates signal bad source data governance; use them to flag which systems need cleanup first.
