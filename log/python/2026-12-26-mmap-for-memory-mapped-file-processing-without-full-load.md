---
date: 2026-12-26
phase: python
topic: mmap for memory-mapped file processing without full load
---

# mmap for memory-mapped file processing without full load

*Python for data engineering*

## Concept

Memory-mapped files (`mmap`) allow you to work with files larger than available RAM by mapping them directly into your process's virtual address space. The operating system handles paging—only the portions you actively read are loaded into physical memory. This is essential for data engineering pipelines that must process multi-gigabyte CSV, Parquet, or binary files on machines with constrained memory.

Without `mmap`, you either load the entire file into memory (risking OOM crashes) or manually chunk it in loops, which is tedious and error-prone. `mmap` lets you treat a 50GB file as if it were small enough to fit in RAM, with the OS transparently swapping pages. For sequential scanning or random access patterns that exhibit locality, this can be orders of magnitude faster than naive file I/O.

The catch: `mmap` shines for read-heavy workloads and structured access; it's not a silver bullet for every pipeline. If you're parsing JSON line-by-line or need robust error recovery at specific byte offsets, you still need careful buffering and error handling logic around the mapped region.

## Practice

**Problem:** You have a 15GB job_postings_fact CSV file. You need to filter records where `salary_year_avg > 150000` and `job_work_from_home = true`, then write matching rows to a new file. Standard `pd.read_csv()` will exhaust memory.

```python
import mmap
import csv
import io
from typing import Generator, TypedDict
from pathlib import Path

class JobPosting(TypedDict):
    job_id: str
    job_title_short: str
    salary_year_avg: int
    job_work_from_home: bool
    job_posted_date: str
    job_location: str

def filter_postings_mmap(
    input_path: Path,
    output_path: Path,
    min_salary: int = 150000,
) -> int:
    """
    Filter job postings using mmap for memory efficiency.
    Returns count of matching records.
    """
    matched_count = 0
    
    try:
        with open(input_path, "rb") as infile:
            with mmap.mmap(infile.fileno(), 0, access=mmap.ACCESS_READ) as mmapped:
                # Decode mmap as text stream
                text_view = io.TextIOWrapper(
                    io.BufferedReader(
                        io.BytesIO(mmapped[:])  # Read through mmap buffer
                    ),
                    encoding="utf-8",
                    errors="replace"
                )
                reader = csv.DictReader(text_view)
                
                with open(output_path, "w", newline="") as outfile:
                    writer = None
                    
                    for i, row in enumerate(reader):
                        try:
                            salary = int(row.get("salary_year_avg", 0) or 0)
                            is_remote = row.get("job_work_from_home", "").lower() == "true"
                            
                            if salary >= min_salary and is_remote:
                                if writer is None:
                                    writer = csv.DictWriter(outfile, fieldnames=row.keys())
                                    writer.writeheader()
                                
                                writer.writerow(row)
                                matched_count += 1
                        
                        except (ValueError, KeyError) as e:
                            # Log and skip malformed rows
                            if i < 10:  # Log first few errors only
                                print(f"Skipping row {i}: {e}")
                            continue
    
    except FileNotFoundError:
        raise FileNotFoundError(f"Input file not found: {input_path}")
    
    return matched_count
```

## Notes

- **Don't decode entire mmap to string upfront.** The example wraps mmap in `TextIOWrapper` for lazy decoding; forcing `mmapped[:]` defeats the purpose. For truly large files, consider libraries like `pandas` with `chunksize` or `polars` with streaming mode instead.

- **Error handling at the byte level is fragile.** `mmap` doesn't understand CSV structure; if parsing fails mid-row, you've lost sync. Always pair with a robust parser (csv, Parquet libraries) that can recover, or validate chunks independently.

- **Adjacent skills:** chunked reading with `pd.read_csv(chunksize=N)`, Parquet lazy evaluation (`pyarrow.parquet.read_table` with filters), and dask/polars for distributed memory-efficient ops. These often outperform manual `mmap` for structured data.

- **Platform differences matter.** `mmap` behaves differently on Windows vs. Linux—file locking, page size, and sparse-file support vary. Test on your target OS.

- **Profile before optimizing.** `mmap` adds complexity; for files under 2–4GB on modern hardware, standard buffered I/O or a library's streaming mode may be simpler and fast
