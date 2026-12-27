---
date: 2026-12-27
phase: python
topic: hypothesis for property-based testing and edge cases
---

# hypothesis for property-based testing and edge cases

*Python for data engineering*

## Concept

Property-based testing (via libraries like Hypothesis) generates hundreds of random inputs to verify that your code satisfies invariants, rather than relying on a few hand-written test cases. In data pipelines, this matters because bad input is *guaranteed*—null values, negative numbers, dates out of order, truncated strings, timezone mismatches—and manually testing each combination is impossible. Without property-based testing, edge cases slip through: a salary parser fails silently on "$0" or "1.5M", a date filter crashes on `None`, or a location validator accepts empty strings that break downstream joins. By defining properties ("salary must always be non-negative after parsing", "job_id must never be null after transformation"), you catch bugs before production.

## Practice

**Problem:** The `job_postings_fact` table is populated by a Python pipeline that ingests raw job data. Fields like `salary_year_avg` come in as strings with currency symbols, `job_posted_date` may be missing or malformed, and `job_location` can be empty or whitespace-only. Write a property-based test that ensures the transformation layer handles these cases safely.

```python
from hypothesis import given, strategies as st
from decimal import Decimal
import datetime

@given(
    job_id=st.integers(min_value=1),
    salary_str=st.one_of(
        st.none(),
        st.text(),
        st.just("$150000"),
        st.just("$0"),
        st.just("invalid")
    ),
    posted_date_str=st.one_of(
        st.none(),
        st.text(min_size=0, max_size=0),
        st.just("2024-01-15"),
        st.just("99/99/9999")
    ),
    location=st.one_of(st.none(), st.text(), st.just("   "))
)
def test_job_posting_normalization(job_id, salary_str, posted_date_str, location):
    """Property: pipeline always returns a valid row or raises a known exception."""
    result = normalize_job_posting(
        job_id=job_id,
        salary_year_avg=salary_str,
        job_posted_date=posted_date_str,
        job_location=location
    )
    
    # Properties that must hold
    assert result['job_id'] == job_id, "job_id must be preserved"
    assert result['salary_year_avg'] is None or isinstance(result['salary_year_avg'], (int, Decimal)), \
        "salary must be numeric or None"
    assert result['salary_year_avg'] is None or result['salary_year_avg'] >= 0, \
        "salary cannot be negative"
    assert result['job_posted_date'] is None or isinstance(result['job_posted_date'], datetime.date), \
        "date must be a date object or None"
    assert isinstance(result['job_location'], str) and result['job_location'].strip(), \
        "location must be non-empty string or None"

def normalize_job_posting(**raw_data):
    """Implementation that respects the properties."""
    return {
        'job_id': raw_data['job_id'],
        'salary_year_avg': parse_salary(raw_data.get('salary_year_avg')),
        'job_posted_date': parse_date(raw_data.get('job_posted_date')),
        'job_location': raw_data.get('job_location').strip() if raw_data.get('job_location') else None
    }

def parse_salary(val):
    if val is None or val == "": return None
    try:
        return int(Decimal(str(val).replace('$', '').strip()))
    except: return None

def parse_date(val):
    if val is None or val == "": return None
    try:
        return datetime.datetime.strptime(val, '%Y-%m-%d').date()
    except: return None
```

## Notes

- **Don't just test the happy path:** Generate null, empty string, whitespace, negative, zero, and malformed values explicitly in your strategies—Hypothesis alone won't catch all edge cases without guidance.
- **Properties > assertions:** Instead of "this output equals X," ask "does this output satisfy the invariant that salary ≥ 0 AND (salary is None OR is numeric)?"
- **Shrinking is powerful:** When Hypothesis finds a failing case, it auto-minimizes to the simplest input that breaks the test—inspect those minimal failures carefully to fix root causes.
- **Connects to:** schema validation (Pydantic, Great Expectations), type hints, and integration tests; use this to test *transformation logic* before rows hit the database.
- **Revisit:** Add `@settings(max_examples=10000)` to increase coverage; use `assume()` to filter out invalid input combinations (e.g., `assume(len(location) > 0 or location is None)`).
