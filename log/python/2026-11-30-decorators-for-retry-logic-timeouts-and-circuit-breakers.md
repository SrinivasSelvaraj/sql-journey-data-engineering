---
date: 2026-11-30
phase: python
topic: Decorators for retry logic, timeouts and circuit breakers
---

# Decorators for retry logic, timeouts and circuit breakers

*Python for data engineering*

## Concept

Decorators for retry logic, timeouts, and circuit breakers wrap functions to handle transient failures and cascading system overload—critical in data pipelines where external APIs, databases, and cloud services fail unpredictably. **Retry logic** automatically re-executes failed calls with exponential backoff to survive temporary network glitches; **timeouts** kill hung requests before they block your entire job; **circuit breakers** stop hammering a failing service by tracking failure rates and "opening" to fail fast rather than waste resources. Without these patterns, a single flaky API, slow database, or overwhelmed service can crash your pipeline, lose hours of progress, and waste compute—or worse, leave you debugging transient issues for days.

Decorators are ideal here because they let you add resilience to any function (API calls, database queries, external service checks) without rewriting core logic. A well-designed decorator stack ensures that your data ingestion, transformation, and loading steps are defensive by default, not fragile afterthoughts. This is especially important in production pipelines where you have no human at the keyboard to retry manually.

## Practice

**Problem:** Your pipeline fetches job postings from an external API to populate `job_postings_fact`. The API times out randomly, fails with 429 (rate limit), and sometimes goes down for 30 seconds. You need to safely retry with backoff, abandon requests that hang, and stop hammering the API once it's clearly overwhelmed.

```python
import time
import functools
from typing import TypeVar, Callable, Any
from requests.exceptions import Timeout, ConnectionError

F = TypeVar('F', bound=Callable[..., Any])

def retry_with_backoff(max_retries: int = 3, base_delay: float = 1.0, backoff: float = 2.0):
    """Retry with exponential backoff; skip on 429 (circuit breaker signal)."""
    def decorator(func: F) -> F:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            delay = base_delay
            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if hasattr(e, 'response') and e.response.status_code == 429:
                        # Service is throttling; stop immediately
                        raise RuntimeError(f"Circuit breaker: API rate limited after {attempt} attempts") from e
                    if attempt == max_retries:
                        raise
                    print(f"Attempt {attempt + 1} failed: {e}. Retrying in {delay}s...")
                    time.sleep(delay)
                    delay *= backoff
        return wrapper
    return decorator

def timeout_decorator(seconds: float):
    """Kill function if it exceeds timeout (Unix signal method)."""
    import signal
    def handler(signum, frame):
        raise TimeoutError(f"Function exceeded {seconds}s timeout")
    def decorator(func: F) -> F:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            signal.signal(signal.SIGALRM, handler)
            signal.alarm(int(seconds))
            try:
                result = func(*args, **kwargs)
            finally:
                signal.alarm(0)
            return result
        return wrapper
    return decorator

@retry_with_backoff(max_retries=3, base_delay=1.0)
@timeout_decorator(10)
def fetch_job_postings(page: int) -> list[dict]:
    """Fetch page of job postings; timeout after 10s, retry up to 3 times."""
    import requests
    response = requests.get(
        "https://api.example.com/jobs",
        params={"page": page, "limit": 100},
        timeout=5
    )
    response.raise_for_status()
    return response.json()

# Usage in pipeline
try:
    for page in range(1, 101):
        postings = fetch_job_postings(page)
        # Insert into job_postings_fact
except RuntimeError as e:
    if "Circuit breaker" in str(e):
        print("API overwhelmed; stopping ingestion gracefully.")
        break
except TimeoutError as e:
    print(f"Pipeline stalled: {e}")
    raise
```

## Notes

- **Stack order matters:** apply `@timeout_decorator` closest to the function (executes innermost), then `@retry_with_backoff` outside it—so each retry attempt gets its own timeout window, not one shared timeout.
- **Exponential backoff + jitter:** add `jitter = delay * random.uniform(0.8, 1.2)` to avoid thundering herd when multiple workers retry simultaneously.
- **Circuit breaker should be stateful:** the example above is simplistic; production needs a class tracking failure rates per endpoint across calls, with a "half-open" state to test recovery.
- **Timeouts vary by layer:** use `
