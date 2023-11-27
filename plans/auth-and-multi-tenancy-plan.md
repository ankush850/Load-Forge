# 🔒 Authentication & Multi-Tenancy Plan

This plan describes the security and user access architecture to transition LoadForge from a single-user local tool into a multi-user, team-ready performance platform.

---

## 🎯 Core Capabilities

1. **User Authentication**:
   - OAuth 2.0 / Social Login (GitHub, Google) + Email/Password with JWT tokens.
   - Secure HTTP-only cookies for browser sessions.
2. **Workspaces & Organizations**:
   - Users can create and belong to multiple team workspaces (e.g., "Engineering Team", "Staging QA").
   - Test history, benchmarks, and comparison baselines are scoped per workspace.
3. **Role-Based Access Control (RBAC)**:
   - **Admin**: Full access, manage API keys, configure workspace members and limits.
   - **Tester**: Run tests, view history, compare runs, export reports.
   - **Viewer**: Read-only access to historical dashboards and metrics.
4. **API Keys for CI/CD**:
   - Long-lived bearer tokens allowing automated build pipelines (GitHub Actions, GitLab CI) to trigger tests headlessly.

---

## 🛡️ Data Isolation Model

```sql
CREATE TABLE workspaces (
    id VARCHAR(36) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE users (
    id VARCHAR(36) PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    hashed_password VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE workspace_memberships (
    workspace_id VARCHAR(36) REFERENCES workspaces(id),
    user_id VARCHAR(36) REFERENCES users(id),
    role VARCHAR(20) NOT NULL DEFAULT 'tester',
    PRIMARY KEY (workspace_id, user_id)
);

ALTER TABLE test_runs ADD COLUMN workspace_id VARCHAR(36) REFERENCES workspaces(id);
```
