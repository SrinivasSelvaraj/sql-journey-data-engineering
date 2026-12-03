---
date: 2026-12-03
phase: python
topic: setup.py entry_points for CLI scripts and plugins
---

# setup.py entry_points for CLI scripts and plugins

*Python for data engineering*

## Concept

`entry_points` in `setup.py` (or `pyproject.toml`) registers CLI commands and plugin hooks that Python discovers at install time, making your scripts callable from the shell without manual path setup. When you define `entry_points['console_scripts']`, setuptools creates a wrapper executable in the environment's `bin/` directory; when you define custom entry point groups, you enable other packages to register callbacks with your package without modifying its code.

This matters because production data pipelines need repeatable, discoverable CLI interfaces—teammates should run `my-etl --config prod.yaml` not `python -m my_etl.cli --config prod.yaml`. It also breaks plugin architectures: without entry points, loading third-party transformers or validators requires hardcoding imports or brittle config file paths. If you skip this, your package becomes harder to test in CI/CD, harder to containerize, and harder to extend.

## Practice

**Problem:** You have a data pipeline package `job_etl` that needs a CLI command `load-jobs` to populate the `job_postings_fact` table from a CSV. The command should accept `--source` (file path) and `--env` (dev/prod). How do you make it discoverable and testable?

```python
# setup.py or pyproject.toml
[project.entry-points."console_scripts"]
load-jobs = "job_etl.cli:load_jobs_command"

# job_etl/cli.py
import click
from job_etl.loader import JobPostingsLoader

@click.command()
@click.option('--source', required=True, help='CSV file path')
@click.option('--env', default='dev', type=click.Choice(['dev', 'prod']))
def load_jobs_command(source: str, env: str):
    """Load job postings into fact table."""
    loader = JobPostingsLoader(env=env)
    rows = loader.load_csv(source)
    loader.insert_facts(rows)
    click.echo(f"Loaded {len(rows)} rows to {env}")

# job_etl/loader.py
from typing import List
from sqlalchemy import create_engine, text
from dataclasses import dataclass
from datetime import date

@dataclass
class JobPosting:
    job_id: int
    job_title_short: str
    salary_year_avg: float
    job_work_from_home: bool
    job_posted_date: date
    job_location: str

class JobPostingsLoader:
    def __init__(self, env: str):
        self.engine = create_engine(f"postgresql://localhost/jobs_{env}")
    
    def insert_facts(self, postings: List[JobPosting]) -> int:
        with self.engine.connect() as conn:
            stmt = text("""
                INSERT INTO job_postings_fact 
                (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
                VALUES (:job_id, :job_title_short, :salary_year_avg, :job_work_from_home, :job_posted_date, :job_location)
            """)
            conn.executemany(stmt, [vars(p) for p in postings])
            conn.commit()
        return len(postings)
```

After `pip install -e .`, you run: `load-jobs --source jobs.csv --env prod`

## Notes

- **Entry points freeze at install time**: changes to `setup.py` don't take effect until you reinstall the package; use `pip install -e .` (editable) during development to avoid reinstalling constantly.
- **Plugin registration pattern**: define a custom entry point group (e.g. `job_etl.transformers`) in your package, then other packages declare plugins in *their* `setup.py`; iterate over them with `importlib.metadata.entry_points()` to load validators or field mappers dynamically.
- **Testing CLI without shell**: use Click's `CliRunner` or `typer.testing`—never shell out in unit tests; this keeps tests fast and OS-agnostic.
- **Versioning and discovery**: `entry_points` live in package metadata, so they're queryable by other tools (documentation generators, IDE completions); always version your plugin contracts.
- **Related: `importlib.metadata` and `pkg_resources`**: both read entry points; prefer `importlib.metadata` (backport available, no extra deps); `pkg_resources` is slower and legacy.
