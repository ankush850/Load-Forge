# 🗂️ Test History & Comparison Engine

LoadForge provides a persistent history archive and an interactive comparison tool that allows users to contrast performance between different test runs.

---

## 💾 Test History Archive

All completed load tests are automatically recorded on the backend and retrievable via the **History** tab.

### Features in Previous Tests (`PreviousTests.jsx`):
- **Sort Order**: Automatically sorted by timestamp descending (newest tests appear at top).
- **Tabular View**:
  - **Timestamp**: Formatted cleanly as Month/Day/Year and Hour:Minute.
  - **URL**: Truncated with hover tooltip.
  - **Requests, Concurrency, Mode**: Immediate summary.
  - **Selection Checkbox**: For triggering side-by-side comparisons (up to 2 tests).
  - **Delete Action**: Removes the test record permanently.

---

## 🔍 Single Run Inspection (`SelectedRun.jsx`)

Clicking any row in the history table:
1. Highlights the row with an orange border.
2. Smoothly scrolls down to the **Selected Run** section (`scrollIntoView({ behavior: 'smooth' })`).
3. Renders the complete `ResultsDashboard` including all metric cards, percentile cards, latency curves, status distributions, and AI-like insights for that run.

---

## ⚖️ Side-by-Side Comparison Engine (`CompareView.jsx`)

When a user selects **two** tests via the comparison checkboxes in the history table:

1. **Snapshot Cards**:
   - **Left Run Card**: URL, timestamp, and core parameters.
   - **Right Run Card**: URL, timestamp, and core parameters.
   - **Difference Snapshot ($\Delta = \text{Right} - \text{Left}$)**:
     - $\Delta \text{P95 Latency}$ (e.g., `-34.20 ms` or `+52.10 ms`)
     - $\Delta \text{P99 Latency}$
     - $\Delta \text{RPS Throughput}$

2. **Metrics Breakdown Matrix**:
   - Side-by-side comparative table showing Average Latency, P95, P99, and RPS between both runs.

---

## 🗑️ Safe Deletion Workflow

- Clicking **Delete** triggers a confirmation modal dialog.
- Prevents accidental data loss.
- Upon confirmation:
  - Calls `DELETE /history/{id}`.
  - Dynamically removes the item from the UI state and clears comparison selection if applicable.
