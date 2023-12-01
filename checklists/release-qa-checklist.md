# 🧪 Release QA & Regression Checklist

Perform this comprehensive end-to-end verification checklist prior to tagging and publishing any new LoadForge release.

---

## 🔍 1. Home / Test Execution Flow

- [ ] **Normal Mode Test**:
  - Enter valid target URL -> run 100 requests with concurrency 10.
  - Verify loading spinner shows during execution.
  - Verify stat cards populate (Success, Avg Latency, RPS, Min, Max, Total Time).
  - Verify Percentile cards (P50, P90, P95, P99) render accurate numbers.
- [ ] **Spike Mode Test**:
  - Run 50 requests in Spike mode.
  - Verify full instant dispatch and latency spike recorded accurately.
- [ ] **Ramp Mode Test**:
  - Enable Ramp mode with 5 seconds duration.
  - Verify staged task execution without timeouts.
- [ ] **Validation Alerts**:
  - Submit invalid URL -> Verify warning banner appears.
  - Submit `total_requests = 0` -> Verify warning banner appears.
  - Submit `ramp_up = 0` in Ramp mode -> Verify warning banner appears.

---

## 📊 2. Charts & Visualizations

- [ ] **Latency Over Time Chart**: Line renders with points, gradient fill, and accurate axis scaling.
- [ ] **Moving Average Toggle**: Toggling the checkbox overlays the peach moving average curve smoothly.
- [ ] **HTTP Status Code Chart**: Bar chart splits into 200, 400, and 500 status buckets correctly.
- [ ] **Success vs. Failure Pie**: Donut chart updates slice proportions according to success and error counts.
- [ ] **Smart Insights Panel**: Generated diagnostic bullet points accurately reflect the run characteristics.

---

## 🗂️ 3. History & Comparison Engine

- [ ] **History Table Population**: Navigate to History tab -> Newly completed tests appear at top.
- [ ] **Single Run Selection**:
  - Click a history row -> Row highlights with orange border.
  - Page smoothly scrolls to `#selected-run`.
  - Detailed metrics dashboard renders with full historical data.
- [ ] **Side-by-Side Comparison**:
  - Select 2 test checkboxes -> Compare Runs view appears.
  - Left & Right run parameter cards render.
  - Difference Snapshot shows correct delta values ($\Delta\text{P95}$, $\Delta\text{P99}$, $\Delta\text{RPS}$).
- [ ] **Test Record Deletion**:
  - Click Delete button on a row -> Confirmation modal appears.
  - Click Cancel -> Modal closes without deleting.
  - Click Delete -> Record is deleted from backend JSON and disappears from table.

---

## 🚀 4. API & Backend Health

- [ ] `GET /health` returns `{"status": "ok"}`.
- [ ] `GET /history` returns valid JSON array of test objects.
- [ ] `DELETE /history/{id}` returns 200 on success and 404 when ID does not exist.
