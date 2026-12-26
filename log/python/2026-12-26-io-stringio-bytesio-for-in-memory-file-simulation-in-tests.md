---
date: 2026-12-26
phase: python
topic: io.StringIO, BytesIO for in-memory file simulation in tests
---

# io.StringIO, BytesIO for in-memory file simulation in tests

*Python for data engineering*

## Concept

`io.StringIO` and `io.BytesIO` are in-memory file-like objects that behave exactly like real files but live in RAM. They're critical for testing data pipelines because they let you simulate reading CSV files, JSON payloads, or database exports without touching disk or external systems. When you're building ETL code, your functions often accept file handles or file paths—`StringIO`/`BytesIO` let you inject fake data and verify logic in isolation.

Without them, you either hardcode test data inline (brittle, unreadable) or write actual files to disk (slow, requires cleanup, fails in restricted environments). They're especially valuable when testing error handling: you can craft malformed JSON, truncated CSV, or encoding errors without maintaining a parallel fixture directory. For type-hinted code, these objects satisfy `typing.IO` and `typing.BinaryIO` contracts, making your test signatures identical to production ones.

## Practice

**Problem:** A CSV ingestion function reads job postings and validates that salary is a positive integer and job_posted_date is in ISO format. Write a unit test that verifies both valid rows pass through and invalid rows raise `ValueError`.

```python
import io
import csv
from datetime import datetime
from typing import BinaryIO

def ingest_job_postings(file_obj: BinaryIO) -> list[dict]:
    """Parse CSV, validate salary and date, return list of dicts."""
    rows = []
    text_wrapper = io.TextIOWrapper(file_obj, encoding='utf-8')
    reader = csv.DictReader(text_wrapper)
    for row in reader:
        try:
            salary = int(row['salary_year_avg'])
            if salary <= 0:
                raise ValueError(f"Salary must be positive, got {salary}")
            datetime.fromisoformat(row['job_posted_date'])
        except (ValueError, KeyError) as e:
            raise ValueError(f"Invalid row: {row}. Error: {e}") from e
        rows.append(row)
    return rows

# Test with StringIO
def test_ingest_job_postings_valid():
    csv_data = "job_id,job_title_short,salary_year_avg,job_work_from_home,job_posted_date,job_location\n1,Data Engineer,120000,true,2024-01-15,Remote\n2,Analyst,85000,false,2024-01-16,NYC"
    file_obj = io.BytesIO(csv_data.encode('utf-8'))
    result = ingest_job_postings(file_obj)
    assert len(result) == 2
    assert result[0]['salary_year_avg'] == '120000'

def test_ingest_job_postings_invalid_salary():
    csv_data = "job_id,job_title_short,salary_year_avg,job_work_from_home,job_posted_date,job_location\n1,Data Engineer,-50000,true,2024-01-15,Remote"
    file_obj = io.BytesIO(csv_data.encode('utf-8'))
    with pytest.raises(ValueError, match="Salary must be positive"):
        ingest_job_postings(file_obj)
```

## Notes

- **Encoding trap:** Always wrap `BytesIO` with `io.TextIOWrapper(encoding='utf-8')` when working with text parsers like `csv.DictReader`; don't assume the library handles it.
- **Seek position matters:** After writing to `StringIO`/`BytesIO`, call `.seek(0)` before reading, or the file pointer sits at the end and you read nothing.
- **Type signatures stay real:** Use `typing.BinaryIO` or `typing.TextIO` as function parameters—`StringIO`/`BytesIO` satisfy these contracts, so tests use identical signatures to production code.
- **Connects to:** fixture factories (use `@pytest.fixture` to generate reusable `BytesIO` objects), parametrized tests (loop over multiple malformed payloads), and mocking (sometimes you mock `open()` to return `StringIO` for filesystem access).
- **Revisit:** When testing pandas/pollers, `pd.read_csv(StringIO(...))` and `pd.read_json(StringIO(...))` work directly—no need for `TextIOWrapper` boilerplate.
