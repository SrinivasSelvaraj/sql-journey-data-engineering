---
date: 2026-11-30
phase: python
topic: orjson and ujson: performance trade-offs vs stdlib
---

# orjson and ujson: performance trade-offs vs stdlib

*Python for data engineering*

## Concept

`orjson` and `ujson` are third-party JSON libraries that trade API surface area and standard compliance for raw speed. The stdlib `json` module is safe and predictable but becomes a bottleneck when deserializing millions of records in ETL pipelines—typical data engineering workloads. `orjson` is 2–10× faster than stdlib for both encoding and decoding, handles `datetime` and `numpy` types natively, and returns `bytes` instead of `str` (reducing memory copies). `ujson` is older but still significantly faster than stdlib for simple payloads.

The catch: neither library implements the full JSON spec. `orjson` does not support custom encoders without wrapping; `ujson` silently truncates floats and fails on some edge cases. In a data pipeline, this matters when you're ingesting API responses with unpredictable schemas, timestamps, or null handling. Without understanding these trade-offs, you'll either hit runtime crashes (stdlib too slow, pipeline times out) or silently corrupt data (ujson truncation goes unnoticed until downstream analysis fails).

Choose stdlib for one-off scripts and human-readable error messages. Choose `orjson` for production pipelines where you control the schema and can afford to validate output. Never assume deserialization is correct without round-trip testing.

## Practice

**Problem:** Ingest a batch of 500K job posting records from a JSON Lines API feed. Each record has `job_posted_date` as an ISO 8601 string. You must deserialize, validate, and load into a data warehouse. Pipeline must complete in <2 minutes without data loss or silent type coercion.

```sql
-- After deserializing with orjson and validating:
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT 
  json_data->>'job_id'::INT as job_id,
  json_data->>'job_title' as job_title_short,
  (json_data->>'salary_year_avg')::INT as salary_year_avg,
  (json_data->>'work_from_home')::BOOLEAN as job_work_from_home,
  (json_data->>'posted_date')::DATE as job_posted_date,
  json_data->>'location' as job_location
FROM (
  SELECT orjson.loads(line) as json_data 
  FROM api_batch_staging 
  WHERE json_data IS NOT NULL 
    AND json_data->>'job_id' ~ '^\d+$'
    AND (json_data->>'posted_date')::DATE >= CURRENT_DATE - INTERVAL '90 days'
) validated
WHERE salary_year_avg > 0 AND job_location IS NOT NULL;
```

## Notes

- **orjson serializes `datetime` objects by default; ujson will crash.** If your API returns timestamps, orjson saves the custom encoder boilerplate. Test round-trip: deserialize → check type → serialize → compare.

- **Neither library validates schema.** Pair with a validation layer (Pydantic, `great_expectations`, or manual type checks) before inserting into the warehouse. Silent type coercion is worse than loud failure.

- **Memory and latency compound.** orjson returns `bytes`; convert to `str` only when necessary. In tight loops deserializing 100K+ records, this matters. Benchmark your actual payload size.

- **ujson is now maintained less frequently.** If starting new, use `orjson`. If inheriting code with `ujson`, test before upgrading—behavior edge cases differ.

- **Connect this to: schema validation (Pydantic), incremental loading patterns, dead-letter queues for unparseable records, and profiling tools (cProfile, line_profiler) to prove the bottleneck is JSON, not SQL or I/O.**
