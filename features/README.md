# ✨ LoadForge Features Specification

LoadForge is built to provide high-performance stress testing combined with rich visual analytics, intelligent insights, and effortless test comparisons.

---

## 🧭 Feature Matrix

| Feature Spec | Status | Summary |
| :--- | :--- | :--- |
| 🧪 [**Configurable Load Testing**](./configurable-load-testing.md) | **Active** | Target URL normalization, concurrency bounds (up to 500), request caps (up to 10k), and execution modes (Normal, Spike, Ramp). |
| 📊 [**Real-Time Analytics & Charts**](./real-time-analytics.md) | **Active** | Latency over time line charts, moving average smoothing, HTTP status code bar chart, success/failure donut chart, and percentile cards (P50, P90, P95, P99). |
| 🗂️ [**Test History & Comparison**](./test-history-and-comparison.md) | **Active** | Persistent disk-backed test logs, interactive history table, side-by-side run comparison engine with difference snapshots ($\Delta\text{P95}$, $\Delta\text{RPS}$), and test deletion modal. |
| 🧠 [**Smart Insights Engine**](./smart-insights-engine.md) | **Active** | Heuristic analysis engine that flags latency variance, spike-induced degradation, ramp stability, and status code anomalies. |
| 🎨 [**Modern UI / UX**](./modern-ui-ux.md) | **Active** | Dark-themed glassmorphism interface, iOS-inspired floating navbar with Framer Motion spring layout transitions, custom dropdowns, and responsive layout. |

---

## 🎯 Design Philosophy

1. **Zero-Configuration Entry**: No complex YAML or scripting needed for standard API tests. Just enter an endpoint and click Start.
2. **Actionable Insights**: Rather than just displaying raw numbers, LoadForge highlights critical tail latencies (P95, P99) and generates intelligent diagnostic bullet points.
3. **Comparative Analysis**: Quick side-by-side benchmarking between code releases or configuration adjustments.
