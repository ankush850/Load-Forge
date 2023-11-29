# 📄 Export, Reporting & CI/CD Integration Plan

This plan details the implementation of automated report generators, sharable test artifacts, and automated performance gatekeeping in CI/CD pipelines.

---

## 📊 Export Formats

### 1. CSV Data Export
- Exports raw per-request telemetry (`index, latency_ms, status_code, timestamp, ok`).
- Allows data scientists and performance engineers to import test data into Excel, Google Sheets, or Jupyter Notebooks.

### 2. Executive PDF Report Generator
- Beautiful multi-page PDF generated on-demand using headless rendering or PDFKit.
- Includes:
  - Header branding & target metadata.
  - Performance scorecard (Pass/Fail against SLA criteria).
  - High-resolution SVG/PNG charts (Latency distribution, status code pie, percentile curves).
  - Key Insights and latency bottleneck recommendations.

### 3. Shareable Public Permalinks
- Generates a unique secure URL (e.g., `https://loadforge.app/reports/a89f-43b1...`) for sharing benchmark results directly with stakeholders and clients without requiring login.

---

## 🤖 CI/CD Quality Gate Runner (`loadforge-cli`)

A dedicated CLI utility enabling automated performance regressions testing within GitHub Actions / GitLab CI:

### Example GitHub Action Workflow:
```yaml
name: Performance Regression Gate

on:
  pull_request:
    branches: [ main ]

jobs:
  loadtest:
    runs-on: ubuntu-latest
    steps:
      - name: Run LoadForge CLI
        run: |
          npx loadforge-cli test \
            --url "https://staging.api.internal/health" \
            --requests 1000 \
            --concurrency 50 \
            --max-p95 200 \
            --max-failures 0
```
If P95 exceeds 200ms or any request fails, the CLI returns exit code `1`, automatically blocking the Pull Request from merging.
