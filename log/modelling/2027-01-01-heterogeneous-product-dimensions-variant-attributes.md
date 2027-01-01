---
date: 2027-01-01
phase: modelling
topic: Heterogeneous product dimensions: variant attributes
---

# Heterogeneous product dimensions: variant attributes

*Data modelling and warehousing*

## Concept

Heterogeneous product dimensions occur when your products (or entities) have wildly different attributes—a job posting for a "Senior Data Engineer" needs `required_years_experience`, `required_certifications`, and `tech_stack`, while a "Barista" posting needs `shift_availability`, `language_preferences`, and `training_provided`. Storing all possible attributes as columns creates sparse tables with hundreds of NULLs; querying becomes fragile because you're never sure which fields apply to which job types.

This matters most in e-commerce, job boards, real estate, and SaaS platforms where your core entity varies dramatically. Without handling it deliberately, you'll either maintain a wide table where most values are NULL (breaking query performance and semantic clarity), or you'll create one-off columns on the fly (breaking reproducibility and forcing colleagues to ask "what does `job_custom_field_12` mean?").

The solution is to separate _common_ dimensions (what all jobs share) from _variant_ dimensions (attributes specific to job categories). This keeps the core fact table narrow and queryable while maintaining a flexible extension layer.

## Practice

**Problem:** Your job_postings_fact table needs to store both technical roles (requiring `required_programming_languages`, `required_gcp_certifications`) and non-technical roles (requiring `languages_spoken`, `minimum_education_level`). Adding all these columns to one table creates confusion—queries must include `WHERE required_programming_languages IS NOT NULL` logic, and a barista posting has 15 NULL columns.

**Solution:**

```sql
-- Core fact table: only universal attributes
CREATE TABLE job_postings_fact (
    job_id INT PRIMARY KEY,
    job_title_short VARCHAR(100),
    job_category_id INT NOT NULL,  -- foreign key
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR(100)
);

-- Variant dimension: category-specific attributes as key-value pairs
CREATE TABLE job_variant_attributes (
    job_id INT NOT NULL,
    attribute_name VARCHAR(100) NOT NULL,
    attribute_value VARCHAR(500),
    PRIMARY KEY (job_id, attribute_name),
    FOREIGN KEY (job_id) REFERENCES job_postings_fact(job_id)
);

-- Query: Find Data Engineer roles requiring Python
SELECT j.job_id, j.job_title_short, j.salary_year_avg
FROM job_postings_fact j
WHERE j.job_category_id = 1  -- Technical roles
  AND EXISTS (
      SELECT 1 FROM job_variant_attributes va
      WHERE va.job_id = j.job_id
        AND va.attribute_name = 'required_programming_languages'
        AND va.attribute_value LIKE '%Python%'
  );
```

## Notes

- **EAV trap:** The key-value pair approach (Entity-Attribute-Value) is flexible but slow for many-attribute queries. Consider semi-structured storage (JSON/JSONB columns in PostgreSQL) if your database supports it and you query variants frequently.
- **Schema evolution:** Variant attributes let you add new job categories without ALTER TABLE; document your `attribute_name` values in a lookup table so the team knows what fields exist.
- **Denormalization trade-off:** If 80% of queries always fetch the same variant attributes (e.g., `required_years_experience` for all jobs), denormalize those into the fact table and reserve EAV only for truly rare attributes.
- **Adjacent topics:** Slowly Changing Dimensions (SCD) interact with variants—track when attribute definitions change (e.g., certifications required) with effective/end dates.
- **Testing clarity:** Write a data quality check that validates `attribute_name` values against a whitelist; prevents typos like `required_prog_languages` vs `required_programming_languages`.
