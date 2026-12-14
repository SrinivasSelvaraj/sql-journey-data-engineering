---
date: 2026-12-14
phase: cloud
topic: Object storage lifecycle: auto-archiving old data
---

# Object storage lifecycle: auto-archiving old data

*Cloud platforms and storage*

## Concept

Object storage lifecycle policies automatically transition data between storage tiers (hot → warm → cold → archive) or delete it based on age, reducing costs without manual intervention. In cloud platforms like AWS S3, Azure Blob Storage, or GCS, you pay significantly more for frequent-access tiers (~$0.023/GB/month) than archive tiers (~$0.004/GB/month), so a policy moving 1TB of logs from hot to cold after 90 days saves ~$230/year. Without lifecycle rules, old query results, staging tables, or historical backups accumulate in expensive hot storage indefinitely. This is a hidden cost multiplier: your data grows linearly, but storage spend compounds because nothing ever leaves the premium tier.

The key threshold is "access pattern": data accessed daily stays hot; data touched quarterly moves to warm; data needed only for compliance goes to archive. Most systems have a natural arc—recent data drives current analytics, older data answers "what happened" questions sporadically. Lifecycle policies codify that arc into cost discipline. Mistakes happen when teams don't define thresholds upfront, leaving terabytes of intermediate query results or staging data in hot storage, or when archive policies are too aggressive and block legitimate (if infrequent) access with retrieval delays or additional egress costs.

## Practice

**Problem:** You maintain a `job_postings_fact` table in cloud storage partitioned by `job_posted_date`. Analysts query recent data daily (last 90 days), reference older data for trend analysis monthly (90–730 days), and rarely access anything beyond two years. Storage costs are 40% of your analytics budget. Design a lifecycle policy to reduce costs while maintaining query performance.

```sql
-- Partition strategy: store data by date in cloud storage
-- s3://my-jobs-bucket/job_postings_fact/year=2024/month=01/day=15/

-- Lifecycle policy (pseudo-code for AWS S3, translate to your platform):
-- 1. Keep last 90 days in STANDARD (hot, $0.023/GB/month)
-- 2. Move 90–730 days to STANDARD_IA (infrequent, $0.0125/GB/month, +retrieval cost)
-- 3. Move 730+ days to GLACIER (archive, $0.004/GB/month, +slow retrieval)
-- 4. Delete after 2555 days (7 years) if compliance allows

-- In practice, partition pruning on job_posted_date lets you:
SELECT job_id, job_title_short, salary_year_avg
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
  AND job_location = 'New York';
-- ^ Scans only recent hot partition (fast, cheap)

SELECT job_title_short, AVG(salary_year_avg), COUNT(*) as cnt
FROM job_postings_fact
WHERE job_posted_date BETWEEN '2023-06-01' AND '2023-12-31'
GROUP BY job_title_short;
-- ^ Scans warm tier (acceptable latency, lower cost)

-- Configure lifecycle in Terraform or cloud console:
-- AWS S3: Transition to IA after 90 days, GLACIER after 730 days
-- GCS: SetStorageClass(STANDARD → NEARLINE → COLDLINE → ARCHIVE)
-- Azure: Blob tier policy (Hot → Cool after 90d, Archive after 730d)
```

## Notes

- **Retrieval cost gotcha**: archive tiers often charge per-GB to restore data; a monthly trend query on 100GB costs $5–$50 depending on tier. Factor this into the 90/730 thresholds—if analysts query old data frequently, keep it in warm tier longer.
- **Partition key is everything**: if your table isn't partitioned by time (or some proxy), lifecycle policies can't target specific ranges. Unpartitioned tables force all-or-nothing transitions, defeating the purpose.
- **Rehydration latency**: archive retrieval takes hours to days. Set lifecycle aggressively only if nobody needs yesterday's analytics; for active schema, default to warm-tier minimums.
- **Adjacent: query pushdown & predicate pushdown**—lifecycle + partition pruning combine to skip expensive scans; a query without a date filter may touch every tier.
- **Revisit after 6 months**: audit actual access logs (CloudTrail, storage metrics) to validate thresholds. If nobody touches 180-day data, move that threshold to 120 days and save more.
