# 🗄️ Database Migration Plan (JSON to SQLite / PostgreSQL)

This document specifies the technical plan to upgrade LoadForge's storage layer from flat JSON files to a relational database using **SQLAlchemy** (or **SQLModel**) and **Alembic** migrations.

---

## 🎯 Objectives & Rationale

### Current State:
- Flat JSON files stored under `backend/data/history_*.json`.
- Simple, zero-dependency, but does not support indexed queries, filtering by date/mode/status, pagination, or multi-tenant isolation.

### Target State:
- **Development / Standalone**: SQLite embedded database (`loadforge.db`).
- **Production / Enterprise**: PostgreSQL database with connection pooling.
- Fast indexed queries, pagination (`LIMIT` / `OFFSET`), and transactional consistency.

---

## 🗄️ Proposed Database Schema

### Table: `test_runs`
```sql
CREATE TABLE test_runs (
    id VARCHAR(36) PRIMARY KEY,
    url TEXT NOT NULL,
    total_requests INTEGER NOT NULL,
    concurrency INTEGER NOT NULL,
    mode VARCHAR(20) NOT NULL DEFAULT 'normal',
    ramp_up FLOAT DEFAULT 0.0,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    -- Aggregated Metrics
    success_count INTEGER NOT NULL,
    failure_count INTEGER NOT NULL,
    avg_latency_ms FLOAT NOT NULL,
    min_latency_ms FLOAT NOT NULL,
    max_latency_ms FLOAT NOT NULL,
    p50 FLOAT NOT NULL,
    p90 FLOAT NOT NULL,
    p95 FLOAT NOT NULL,
    p99 FLOAT NOT NULL,
    total_time_s FLOAT NOT NULL,
    requests_per_second FLOAT NOT NULL,
    status_codes JSONB NOT NULL,
    latency_series JSONB NOT NULL
);

CREATE INDEX idx_test_runs_url ON test_runs(url);
CREATE INDEX idx_test_runs_created_at ON test_runs(created_at DESC);
```

---

## 📋 Implementation Steps

1. **Add Dependencies**:
   ```text
   sqlalchemy>=2.0.0
   alembic>=1.13.0
   asyncpg>=0.29.0  # For async PostgreSQL
   aiosqlite>=0.20.0 # For async SQLite
   ```
2. **Database Engine & Session Management**:
   - Create `backend/db/session.py` with `create_async_engine()`.
   - Implement `get_db()` dependency for FastAPI route injection.
3. **Data Migration Script**:
   - Create a one-time migration utility `scripts/migrate_json_to_db.py` to ingest existing records from `backend/data/` into the new table.
4. **Update Endpoints**:
   - Update `list_history()` to support pagination parameters: `skip: int = 0, limit: int = 50`.
   - Update `delete_history_item(test_id)` to execute a single atomic SQL `DELETE`.
