---
date: 2026-12-02
phase: python
topic: stat module: checking file permissions safely
---

# stat module: checking file permissions safely

*Python for data engineering*

## Concept

The `stat` module provides low-level file metadata without opening files, letting you check permissions, ownership, and size before attempting I/O operations. This is critical in data pipelines because a file might exist but be unreadable, or might have changed permissions since your last check—and discovering this mid-pipeline wastes compute and fails ungracefully.

In Python, `os.stat()` returns a `stat_result` object; you check the `st_mode` bits using `stat` module constants like `stat.S_IRUSR` (user read) or `stat.S_IWGRP` (group write). Without this layer, your code either crashes on `PermissionError` during read/write, or worse, silently skips corrupted files and produces wrong results downstream.

Defensive data pipelines check permissions upfront: before ingesting a source file, before writing to a destination directory, before archiving. This turns permission issues into logged warnings at load time, not silent data loss at analysis time.

## Practice

**Problem:** Your ingestion job reads CSV files from `/data/uploads/`. Some files are world-readable, others are restricted. You want to skip unreadable files with a clear log message, not crash.

```python
import os
import stat
from pathlib import Path

def ingest_job_postings(source_dir: str) -> list[dict]:
    """Load readable CSV files only; skip and log permission errors."""
    postings = []
    source = Path(source_dir)
    
    for csv_file in source.glob("*.csv"):
        try:
            file_stat = os.stat(csv_file)
            # Check if current user can read
            if not (file_stat.st_mode & stat.S_IRUSR):
                print(f"SKIP {csv_file}: not readable by user")
                continue
            
            # Safe to read
            df = pd.read_csv(csv_file)
            postings.extend(df.to_dict('records'))
        except PermissionError as e:
            print(f"SKIP {csv_file}: {e}")
    
    return postings
```

## Notes

- **Bitwise AND trap:** `st_mode & stat.S_IRUSR` returns 0 (falsy) if permission is absent; always use `if (... & constant):` not `if ... & constant == constant`.
- **Race condition:** A file can become unreadable between your `stat()` check and your `open()` call; wrap the actual I/O in try–except anyway.
- **Cross-platform gotcha:** Windows file permissions work differently than Unix; `stat.S_IRUSR` may not reflect actual access on Windows. Use `os.access(path, os.R_OK)` for portable permission checks.
- **Related topics:** `os.access()` for simpler boolean checks, `pathlib.Path.stat()` as the modern wrapper, exception handling strategies for I/O-heavy pipelines.
- **Revisit:** How to safely write outputs (check parent directory is writable before attempting `open(mode='w')`), and how to log permission issues structured for alerting systems.
