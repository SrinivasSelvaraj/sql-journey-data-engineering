---
date: 2026-12-29
phase: python
topic: hashlib: md5 vs sha256 tradeoffs for file integrity
---

# hashlib: md5 vs sha256 tradeoffs for file integrity

*Python for data engineering*

## Concept

MD5 and SHA256 are cryptographic hash functions that produce fixed-length fingerprints of files. MD5 generates 128-bit (32 hex char) hashes; SHA256 generates 256-bit (64 hex char) hashes. For data pipeline integrity checking—verifying files haven't been corrupted or tampered with during transfer, storage, or processing—the choice matters significantly because MD5 is cryptographically broken (collision attacks are practical), while SHA256remains secure. In production pipelines, MD5's speed advantage (faster computation) is irrelevant compared to the risk: if you're checksumming a 10GB parquet file with MD5 and an attacker or bit-flip creates a collision, you've silently accepted corrupted data. SHA256 is the modern standard; use it unless you're only defending against *accidental* corruption in deeply trusted environments (rare).

The tradeoff breaks in three scenarios: (1) legacy systems that only speak MD5 force a choice between security and compatibility—wrap MD5 with additional validation layers rather than relying on it alone; (2) performance-critical real-time streams sometimes use MD5 out of habit, wasting the speed gain on negligible compute savings while introducing risk; (3) teams that skip hashing entirely assume cloud storage and networks are perfect, then lose days debugging silent data corruption.

## Practice

**Problem:** You ingest `job_postings_fact` daily from an external API. The vendor provides an MD5 checksum in their manifest, but your pipeline must survive network corruption and ensure downstream consumers trust the data. Design a checksum strategy that accepts their MD5 for acknowledgment but validates with SHA256 for integrity.

```sql
-- Create an audit table to track ingestion checksums
CREATE TABLE job_postings_checksum (
    ingest_batch_id STRING,
    ingest_date DATE,
    row_count INT,
    md5_vendor STRING,        -- vendor's checksum, for reconciliation
    sha256_computed STRING,   -- our computed checksum, source of truth
    md5_computed STRING,      -- computed for vendor acknowledgment only
    is_match_vendor BOOLEAN,  -- did vendor's MD5 match?
    is_valid BOOLEAN,         -- did SHA256 pass internal validation?
    ingest_status STRING,     -- 'accepted', 'rejected', 'manual_review'
    created_at TIMESTAMP
);

-- Insert with both hashes; validate using SHA256
INSERT INTO job_postings_checksum
SELECT
    batch_id,
    CAST(ingest_date AS DATE),
    COUNT(*) as row_count,
    vendor_md5,
    -- Compute SHA256 from concatenated row hashes (order matters)
    SHA256(CONCAT_AGG(SHA256(CONCAT(job_id, job_title_short, salary_year_avg)) ORDER BY job_id)),
    MD5(CONCAT_AGG(MD5(CONCAT(job_id, job_title_short, salary_year_avg)) ORDER BY job_id)),
    vendor_md5 = MD5(CONCAT_AGG(MD5(CONCAT(job_id, job_title_short, salary_year_avg)) ORDER BY job_id)),
    -- Only trust if SHA256 is repeatable on re-read
    SHA256(CONCAT_AGG(SHA256(CONCAT(job_id, job_title_short, salary_year_avg)) ORDER BY job_id)) 
        = COALESCE(LAG(sha256_computed) OVER (PARTITION BY batch_id ORDER BY created_at), 
                   SHA256(CONCAT_AGG(SHA256(CONCAT(job_id, job_title_short, salary_year_avg)) ORDER BY job_id))),
    CASE 
        WHEN vendor_md5 IS NULL THEN 'accepted'
        WHEN vendor_md5 != MD5(...) THEN 'rejected'
        ELSE 'accepted'
    END,
    CURRENT_TIMESTAMP()
FROM staged_job_postings
GROUP BY batch_id, ingest_date, vendor_md5;
```

## Notes

- **MD5 collision risk is real:** Two different datasets can produce the same MD5; SHA256 collisions are computationally infeasible. Never use MD5 as your sole integrity check for data you care about.
- **Hash at the right granularity:** Hash entire files, not individual rows, to catch reordering or missing rows. Row-level hashing misses structural corruption.
- **Store both vendor and computed hashes:** Maintains audit trail and allows debugging if vendor's checksum differs; don't silently reject their data, flag it for investigation.
- **Hashing is *not* encryption:** Hashes verify integrity and detect tampering, but they don't hide data. Use encryption (TLS, at-rest encryption) separately for confidentiality.
- **Connect to data contracts & schema validation:** Checksums catch bit-flip corruption; schema validation and row counts catch logical errors. Use both in combination for robust pipelines.
