---
date: 2026-12-27
phase: python
topic: alembic for database migration versioning and rollback
---

# alembic for database migration versioning and rollback

*Python for data engineering*

## Concept

Alembic is SQLAlchemy's lightweight migration tool that version-controls your database schema as Python scripts rather than manual SQL. Each migration is an immutable file with an `upgrade()` and `downgrade()` function, letting you track schema changes in version control alongside your code and roll back failed deployments without data loss.

Without migration versioning, schema changes become tribal knowledge: someone applies a table rename in production, the script isn't documented, and your data pipeline breaks silently when it queries the old column name. Alembic forces discipline—every schema change has a timestamp, reason, and reversible logic. This matters acutely in data pipelines because stale schemas compound: an ETL job written against a schema from two weeks ago will silently read NULLs or crash on missing columns if the warehouse evolved without warning.

The cost of skipping this is high: schema drift between environments (dev vs. prod), irreversible mistakes that require manual recovery, and inability to test rollback scenarios before they happen in production.

## Practice

**Problem:** Your `job_postings_fact` table needs a new column `job_posting_age_days` (computed from `job_posted_date`), and the old `job_work_from_home` boolean must become a string enum (`remote`, `hybrid`, `onsite`) to match upstream data changes. You also need to safely backfill old rows and test rollback locally before deploying.

```sql
-- Migration: alembic/versions/001_add_posting_age_enum_remote.py

from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql

def upgrade():
    # Add new column for posting age
    op.add_column(
        'job_postings_fact',
        sa.Column('job_posting_age_days', sa.Integer, nullable=True)
    )
    
    # Create enum type
    remote_enum = postgresql.ENUM('remote', 'hybrid', 'onsite', name='work_location')
    remote_enum.create(op.get_bind(), checkfirst=True)
    
    # Add new work location column
    op.add_column(
        'job_postings_fact',
        sa.Column('job_work_location', remote_enum, nullable=True)
    )
    
    # Backfill: convert boolean to string
    op.execute("""
        UPDATE job_postings_fact
        SET job_work_location = CASE
            WHEN job_work_from_home = true THEN 'remote'
            ELSE 'onsite'
        END,
        job_posting_age_days = CURRENT_DATE - job_posted_date
    """)
    
    # Set NOT NULL after backfill
    op.alter_column('job_postings_fact', 'job_work_location', nullable=False)
    op.alter_column('job_postings_fact', 'job_posting_age_days', nullable=False)
    
    # Drop old column
    op.drop_column('job_postings_fact', 'job_work_from_home')

def downgrade():
    # Recreate old boolean column
    op.add_column(
        'job_postings_fact',
        sa.Column('job_work_from_home', sa.Boolean, nullable=False, server_default=sa.true())
    )
    
    # Reverse enum logic
    op.execute("""
        UPDATE job_postings_fact
        SET job_work_from_home = (job_work_location = 'remote')
    """)
    
    # Drop new columns and enum
    op.drop_column('job_postings_fact', 'job_work_location')
    op.drop_column('job_postings_fact', 'job_posting_age_days')
    
    remote_enum = postgresql.ENUM('remote', 'hybrid', 'onsite', name='work_location')
    remote_enum.drop(op.get_bind(), checkfirst=True)
```

## Notes

- **Backfill before constraints**: Always populate computed or converted columns *before* adding `NOT NULL`; backfilling after the constraint fails silently or errors mid-transaction.
- **Downgrade must be reversible**: Write downgrades as if you'll need them at 3am. Test locally: `alembic downgrade -1` then `alembic upgrade +1` to verify round-trip safety.
- **Enums and types are database-specific**: PostgreSQL ENUM differs from MySQL; use `op.get_bind().dialect.name` to branch migrations if supporting multiple backends.
- **Connect migrations to testing**: Run migrations in test fixtures before each pipeline test so your data layer tests against real schema state, catching mismatches early.
- **Relate to**: declarative SQLAlchemy models (alembic autogenerate can scaffold migrations from ORM), schema validation in Pydantic, and observability (log each migration's execution time and affected row counts in production).
