---
date: 2026-12-03
phase: python
topic: packaging.version for semantic version comparison
---

# packaging.version for semantic version comparison

*Python for data engineering*

## Concept

`packaging.version` provides robust semantic versioning comparison in Python, letting you safely compare version strings like `"1.2.3"` and `"1.10.0"` without string-based mistakes (where `"1.10.0" < "1.2.0"` as strings). In data pipelines, this matters when you depend on specific library versions, need to validate data schema versions, or conditionally run transformations based on upstream system capabilities. Without it, version checks fail silently: a pipeline that requires `dbt>=1.5.0` might run on `dbt=1.4.9` if you compare as strings, corrupting your DAG or producing wrong transformations.

The `Version` class from `packaging.version` parses PEP 440 compliant versions and handles pre-releases, post-releases, and development versions correctly. You instantiate it once and compare with standard operators: `Version("1.5.0") > Version("1.4.9")` returns `True`. It also handles edge cases like `"1.0.0rc1"` vs `"1.0.0"` properly—release candidates sort lower than final releases. This is essential when your ETL depends on a minimum tool version or when you're validating external API schema versions before processing payloads.

## Practice

**Problem:** A data warehouse loader must only process job postings created after a schema version bump in the source system. The source API changed its `job_location` field format in version 2.1.0, returning a JSON object instead of a string. You need to filter `job_postings_fact` to only load records validated against schema 2.1.0 or higher, stored in a metadata column.

```sql
-- Assume job_postings_fact has a source_schema_version VARCHAR column
-- containing values like "2.0.5", "2.1.0", "2.1.2rc1"

-- ❌ WRONG (string comparison):
SELECT * FROM job_postings_fact
WHERE source_schema_version >= "2.1.0"
-- Fails: "2.1.0rc1" < "2.1.0" as strings, missing valid rows

-- ✅ RIGHT (use Python validation in pipeline):
-- In your Python extraction code:
from packaging.version import Version

valid_records = [
    row for row in raw_records 
    if Version(row['source_schema_version']) >= Version('2.1.0')
]

# Then load only validated records:
INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, 
    job_work_from_home, job_posted_date, job_location)
SELECT * FROM staging_validated_records
```

## Notes

- **String comparison trap:** `"2.10.0" < "2.9.0"` returns `True`—always use `Version()` for version logic, never raw strings.
- **Pre-release handling:** `Version("1.0.0rc1") < Version("1.0.0")` is correct; store the original version string separately if you need to audit which release candidate was used.
- **Connection to type hints:** Use `version: Version` as a type annotation and validate inputs at pipeline entry points to fail fast on malformed versions from upstream systems.
- **Testing edge cases:** Test boundary versions (`"1.0.0"` vs `"1.0.0.post1"`, dev versions like `"1.0.0.dev5"`); these often appear in unstable APIs and cause silent filter failures.
- **Alternative contexts:** Similar pattern applies to comparing data schema versions, file format versions in parquet metadata, or dbt package versions in `packages.yml` parsing.
