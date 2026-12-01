---
date: 2026-12-01
phase: python
topic: tempfile.TemporaryDirectory for safe scratch space
---

# tempfile.TemporaryDirectory for safe scratch space

*Python for data engineering*

## Concept

`tempfile.TemporaryDirectory` creates an isolated filesystem location that exists only for the lifetime of a context manager, then deletes itself automatically—critical for data pipelines that need scratch space without polluting production directories or leaving debris on disk. Without it, you either hardcode paths (breaks on different machines), create ad-hoc cleanup logic (leaks on failure), or write to system temp without cleanup (accumulates garbage). It matters most when your pipeline downloads files, stages intermediate CSVs, or extracts archives during ETL—you want the directory gone even if your code crashes mid-operation.

The key benefit is predictability: every test run, every production run, gets a fresh empty directory that disappears on scope exit, whether the code succeeded or raised an exception. This eliminates flaky tests that depend on previous run artifacts and prevents your `/tmp` from filling with 50GB of forgotten Parquet files. Pair it with `pathlib.Path` for type-safe path operations and you get both isolation and readable code.

## Practice

**Problem:** A job posting ingestion pipeline downloads CSV files from a URL, deduplicates rows, and writes the final fact table to a data lake. During development and testing, downloads pile up in `/tmp`, tests interfere with each other, and local runs pollute the filesystem.

**Solution:**
```python
from pathlib import Path
from tempfile import TemporaryDirectory
import pandas as pd
import requests

def ingest_job_postings(url: str, output_path: Path) -> int:
    """Download, dedupe, and write job postings fact table."""
    with TemporaryDirectory() as tmpdir:
        tmp_path = Path(tmpdir)
        
        # Download to isolated scratch space
        csv_file = tmp_path / "raw_postings.csv"
        response = requests.get(url)
        response.raise_for_status()
        csv_file.write_text(response.text)
        
        # Transform
        df = pd.read_csv(csv_file)
        df_clean = df[["job_id", "job_title_short", "salary_year_avg", 
                       "job_work_from_home", "job_posted_date", "job_location"]]
        df_dedup = df_clean.drop_duplicates(subset=["job_id"])
        
        # Write to final destination
        df_dedup.to_csv(output_path, index=False)
        return len(df_dedup)
        # tmpdir is automatically deleted here
```

## Notes

- **Mistake:** storing `Path(tempfile.mktemp())` without context manager—the directory is never deleted and you lose isolation guarantees.
- **Mistake:** assuming `TemporaryDirectory` persists across function calls; it only lives within the `with` block scope.
- **Connects to:** `pytest` fixtures using `tmp_path` (which wraps `TemporaryDirectory` automatically) for unit testing without side effects; also pairs with `shutil.copytree()` for staged file workflows.
- **Worth revisiting:** combining with `pathlib.Path.glob()` to clean up specific file patterns before writing; using `prefix` and `suffix` parameters for readability in logs.
- **Production pattern:** mount `TemporaryDirectory` on fast local NVMe or ramdisk for multi-gigabyte staging to avoid I/O bottlenecks during shuffle-heavy transforms.
