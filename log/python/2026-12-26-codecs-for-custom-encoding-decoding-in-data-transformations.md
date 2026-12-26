---
date: 2026-12-26
phase: python
topic: codecs for custom encoding/decoding in data transformations
---

# codecs for custom encoding/decoding in data transformations

*Python for data engineering*

## Concept

A codec is a pair of encode/decode functions that safely convert data between formats—typically between Python objects and bytes, strings, or external formats. In data pipelines, custom codecs matter because raw input is rarely in the shape you need: timestamps arrive as strings in inconsistent formats, booleans as "yes"/"no" or 1/0, locations as mixed case or with typos. Without explicit codecs, transformations scatter validation logic across your pipeline and fail silently or crash unpredictably.

Codecs force you to centralize the contract: *this column always becomes this type, following these rules*. They're especially critical when handling JSON, CSV, Parquet, or API responses where the same logical field can arrive in multiple representations. A well-written codec is a mini-state machine—it validates input, normalizes it, and raises specific, testable errors when it can't. This makes your pipeline transparent, debuggable, and survives malformed input gracefully instead of corrupting your fact table.

## Practice

**Problem:** You receive job posting data as JSON from multiple sources. The `job_posted_date` field arrives as ISO strings, Unix timestamps, or even "2024-01-15" text; `job_work_from_home` is sometimes boolean, sometimes "true"/"false" strings, sometimes null; `salary_year_avg` is occasionally a string with commas ("150,000") or missing. Build codecs to normalize these before inserting into `job_postings_fact`.

```python
from datetime import date
from typing import Any
from decimal import Decimal

class DecodeError(Exception):
    pass

def decode_date(value: Any) -> date:
    """Convert to date. Accepts ISO string, Unix timestamp, or date object."""
    if value is None:
        raise DecodeError("date cannot be null")
    if isinstance(value, date):
        return value
    if isinstance(value, str):
        try:
            return date.fromisoformat(value)
        except ValueError:
            raise DecodeError(f"invalid date string: {value}")
    if isinstance(value, (int, float)):  # Unix timestamp
        try:
            from datetime import datetime
            return datetime.fromtimestamp(value).date()
        except (ValueError, OSError) as e:
            raise DecodeError(f"invalid Unix timestamp: {value}") from e
    raise DecodeError(f"unsupported date type: {type(value)}")

def decode_salary(value: Any) -> int | None:
    """Convert to salary as int. Strips commas, handles strings and nulls."""
    if value is None or value == "":
        return None
    if isinstance(value, int):
        return value if value > 0 else None
    if isinstance(value, str):
        try:
            cleaned = value.replace(",", "").strip()
            salary = int(cleaned)
            return salary if salary > 0 else None
        except ValueError:
            raise DecodeError(f"salary not numeric: {value}")
    raise DecodeError(f"unsupported salary type: {type(value)}")

def decode_wfh_boolean(value: Any) -> bool:
    """Convert to boolean. Handles bool, string variants, 1/0, null → False."""
    if value is None:
        return False
    if isinstance(value, bool):
        return value
    if isinstance(value, int):
        return bool(value)
    if isinstance(value, str):
        normalized = value.lower().strip()
        if normalized in ("true", "yes", "1", "y"):
            return True
        if normalized in ("false", "no", "0", "n", ""):
            return False
        raise DecodeError(f"unrecognized boolean string: {value}")
    raise DecodeError(f"unsupported boolean type: {type(value)}")

def decode_job_posting(raw: dict) -> dict:
    """Main codec: decode raw JSON record into fact table schema."""
    try:
        return {
            "job_id": raw["job_id"],  # assume always present
            "job_title_short": str(raw.get("job_title_short", "")).strip() or "Unknown",
            "salary_year_avg": decode_salary(raw.get("salary_year_avg")),
            "job_work_from_home": decode_wfh_boolean(raw.get("job_work_from_home")),
            "job_posted_date": decode_date(raw["job_posted_date"]),
            "job_location": str(raw.get("job_location", "")).strip() or "Remote",
        }
    except (KeyError, DecodeError) as e:
        raise DecodeError(f"failed to decode record {raw.get('job_id', '?')}: {e}") from e

# Usage in pipeline:
records = [
    {"job_id": 1, "job_title_short": "Data Analyst", "salary_year_avg": "80,000", 
     "job_work_from_
