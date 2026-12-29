---
date: 2026-12-29
phase: python
topic: secrets for cryptographically strong random generation
---

# secrets for cryptographically strong random generation

*Python for data engineering*

## Concept

Cryptographically strong random generation uses `secrets` module instead of `random` for security-sensitive values: API tokens, database passwords, test data IDs, encryption keys, and session identifiers. The `random` module uses a Mersenne Twister algorithm that is predictable—an attacker who observes a few outputs can predict all future values. `secrets` uses the operating system's entropy source (`/dev/urandom` on Unix, `CryptGenRandom` on Windows), making prediction computationally infeasible.

In data pipelines, weak randomness fails when: generating test fixtures with fake PII that must remain unpredictable, creating synthetic primary keys that shouldn't collide or be guessable, generating temporary credentials for ETL jobs, or seeding data masking functions. Without `secrets`, a malicious actor or reverse-engineer can reproduce "random" test data, bypass obfuscation, or forge credentials.

The practical cost: `secrets` is negligible for pipeline work. It's not faster or slower for typical use cases; the difference is security, not speed.

## Practice

**Problem:** You're building a test fixture generator for `job_postings_fact` that must create realistic but unpredictable synthetic job IDs and test tokens for pipeline validation. Using `random` for IDs allows test data to be reproduced by competitors; using it for auth tokens lets attackers forge credentials.

```sql
-- After generating synthetic data with secrets in Python:
INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT 
    UNHEX(gen_job_id) AS job_id,  -- e.g., from secrets.token_hex(16)
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location
FROM staging_jobs
WHERE test_token = %s;  -- token generated with secrets.token_urlsafe(32)
```

**Python generator:**
```python
import secrets
from datetime import datetime, timedelta

def generate_test_job_fixture(title: str, salary: int) -> dict:
    return {
        "job_id": secrets.token_hex(16),  # 32 hex chars, cryptographically strong
        "job_title_short": title,
        "salary_year_avg": salary,
        "job_work_from_home": secrets.randbelow(2) == 1,  # Boolean from secrets
        "job_posted_date": (datetime.now() - timedelta(days=secrets.randbelow(90))).date(),
        "job_location": "Remote",
        "test_auth_token": secrets.token_urlsafe(32),
    }
```

## Notes

- **Don't mix:** Never use `random.choice()` or `random.randint()` for security values; use `secrets.choice()`, `secrets.randbelow()`, or `secrets.token_*()` instead.
- **Token formats:** `token_hex()` produces hex strings (URL-safe printing), `token_urlsafe()` avoids special characters for embedding in URLs/headers, `token_bytes()` for raw binary when needed.
- **Testing with secrets:** Seed predictability into tests using mocking (`unittest.mock.patch('secrets.token_hex')`) rather than trying to predict real random values.
- **Adjacent:** Relates to password hashing (`bcrypt`, `argon2`), salt generation for PII masking, UUID collision avoidance in distributed pipelines, and secure configuration management (never hardcode keys).
- **Revisit:** Check if your fixture builders, synthetic data generators, and integration test setups are using `secrets` wherever they create non-public identifiers or credentials.
