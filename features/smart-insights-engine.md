# 🧠 Smart Insights Engine

The **Smart Insights Engine** (`InsightsPanel.jsx`) is a heuristic analysis system that automatically interprets benchmark metrics and highlights potential performance anomalies for the user.

---

## 🔍 Heuristic Rules Breakdown

The engine analyzes test results and execution parameters against 5 diagnostic rules:

```text
┌────────────────────────────────────────────────────────┐
│               Test Results & Metadata                  │
└──────────────────────────┬─────────────────────────────┘
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
       Rule 1:       Rule 2:       Rule 3:
     [Variance]      [Spike]       [Ramp]
             ▼             ▼             ▼
       Rule 4:                     Rule 5:
     [Failures]                   [Stable]
             │             │             │
             └─────────────┼─────────────┘
                           ▼
              Generated Insights List
```

### Rule 1: High Latency Variance
- **Trigger**: `(max_latency_ms - min_latency_ms) > (avg_latency_ms * 1.5)`
- **Generated Insight**: `"High variance detected in response times."`
- **Root Causes**: Server resource contention, sporadic database locks, garbage collection cycles, or intermittent network jitter.

---

### Rule 2: Spike Load Degradation
- **Trigger**: `mode === "spike" && p95 > (avg_latency_ms * 1.4)`
- **Generated Insight**: `"Spike load increased latency significantly."`
- **Root Causes**: Connection pool queue delays, web server worker backlog, or thread pool exhaustion under sudden traffic bursts.

---

### Rule 3: Ramp Stability Confirmation
- **Trigger**: `mode === "ramp" && p95 < (avg_latency_ms * 1.2)`
- **Generated Insight**: `"System appears stable under ramp load."`
- **Indication**: The application smoothly scales and manages incremental connection load without latency spikes.

---

### Rule 4: Error & Failure Alert
- **Trigger**: `failure_count > 0`
- **Generated Insight**: `"Failures detected. Review status code distribution."`
- **Action**: Prompts the user to inspect the HTTP Status Distribution chart for 4xx rate limits or 5xx server exceptions.

---

### Rule 5: Default Baseline Health
- **Trigger**: When no anomalies or rule violations are triggered.
- **Generated Insight**: `"Performance looks consistent for this run."`
- **Indication**: Response times remained tightly clustered and within expected thresholds.
