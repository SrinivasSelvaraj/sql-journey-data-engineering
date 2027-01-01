---
date: 2027-01-01
phase: modelling
topic: Schema documentation: business metadata layer
---

# Schema documentation: business metadata layer

*Data modelling and warehousing*

## Concept

Business metadata is a translation layer between raw column names and what they mean to the organization. It answers: *What does this column represent in business terms? What are valid values? How is it calculated?* Without it, every new analyst or stakeholder wastes time asking you questions that should be self-evident—"Is salary_year_avg in USD?" "Does job_work_from_home include hybrid?" "Why are some job_posted_dates NULL?"

This layer lives in comments, data dictionaries, or metadata tools (like dbt docs or Collibra), not in the data itself. It's essential when your schema serves multiple teams or lasts longer than six months. The cost of skipping it compounds: each person interprets ambiguous columns differently, leading to inconsistent reports and silent data quality issues.

Without documentation, you become the bottleneck. With it, your schema becomes self-service and trustworthy.

## Practice

**Problem:** A dashboard builder needs to filter and aggregate `job_postings_fact` but doesn't know:
- Is `salary_year_avg` always populated, and in what currency?
- What do the TRUE/FALSE values in `job_work_from_home` mean exactly (remote-only? hybrid allowed)?
- Are there NULL values in `job_location` and why?

**Solution:**

```sql
CREATE TABLE job_postings_fact (
    job_id INT COMMENT 'Unique identifier for job posting, sourced from external job board APIs',
    job_title_short VARCHAR(100) COMMENT 'Standardized job title category (e.g., Data Analyst, Senior Engineer). Normalized from raw titles using lookup table job_title_map.',
    salary_year_avg DECIMAL(10, 2) COMMENT 'Annual salary in USD. NULL if salary not disclosed. Calculated as (salary_min + salary_max) / 2 when range provided.',
    job_work_from_home BOOLEAN COMMENT 'TRUE = fully remote; FALSE = on-site or hybrid. Does not distinguish hybrid details.',
    job_posted_date DATE COMMENT 'Date job was posted on source platform (UTC). NULL if posting date unavailable from API.',
    job_location VARCHAR(200) COMMENT 'City, State/Country of primary work location. NULL for fully remote roles. May be HQ location if multiple offices exist.'
);
```

The comments make the schema self-explanatory: a new user can now confidently filter, aggregate, and interpret results without a follow-up Slack message.

## Notes

- **Mistake:** Assuming column names are "obvious." `posted_date` could mean posted, updated, or scraped. Always clarify.
- **Mistake:** Documenting only the "important" columns. NULL handling and edge cases in minor columns cause real bugs.
- **Connection:** This pairs with **data quality rules** (tests in dbt/Great Expectations) and **lineage documentation**—metadata without quality context is misleading.
- **Tool agility:** Start with SQL comments if you have no tooling yet. Graduate to dbt YAML docs, a wiki, or a metadata catalog as your team grows.
- **Revisit:** Update documentation when schema changes. Stale docs are worse than no docs—they create false confidence.
