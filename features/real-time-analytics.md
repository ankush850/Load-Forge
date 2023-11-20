# 📊 Real-Time Analytics & Visualizations

LoadForge transforms raw benchmark data into clean, visual dashboards powered by **Chart.js** and **React**.

---

## 📈 Visual Dashboard Components

### 1. Test Metadata Card (`TestMetaCard.jsx`)
Provides an immediate summary of the test parameters:
- **Target URL** (with hover tooltip)
- **Total Requests**
- **Concurrency**
- **Test Mode**
- **Ramp-Up Duration**

---

### 2. High-Level Summary Stat Cards
- **Success Count** (Green accent)
- **Failure Count** (Ember/Red accent)
- **Average Latency** (in milliseconds)
- **RPS** (Requests Per Second throughput)
- **Min / Max Latency & Total Wall-Clock Time**

---

### 3. Percentile Spotlight Cards (P50, P90, P95, P99)
- **P50 (Median)**: Standard response latency.
- **P90**: 90th percentile threshold.
- **P95 (Highlighted glow card)**: 95% of requests completed under this time.
- **P99 (Highlighted glow card)**: 99% tail latency threshold. Highlights severe performance degradation, database lock contention, and network packet loss.

---

### 4. Latency Over Time Chart (`LatencyChart.jsx`)
- **Chart Type**: Line Chart with gradient fill under the line (`rgba(79, 176, 255, 0.2)`).
- **X-Axis**: Request index / chronological sequence.
- **Y-Axis**: Round-trip response latency in milliseconds (`ms`).
- **Interactive Tooltip**: Hovering shows exact request number and latency.
- **Moving Average Overlay**: An interactive checkbox allows toggling a 6-point rolling moving average line (styled in coral/peach `#ffb199`) to filter out noise and reveal overall latency trends.

---

### 5. HTTP Status Code Distribution (`StatusChart.jsx`)
- **Chart Type**: Multi-color Bar Chart.
- **Buckets**:
  - `200` series (Success) in cool cyan (`rgba(79, 176, 255, 0.6)`).
  - `400` series (Client errors) in soft peach (`rgba(255, 177, 153, 0.6)`).
  - `500` series (Server errors) in vibrant ember (`rgba(255, 107, 74, 0.6)`).

---

### 6. Success vs. Failure Ratio (`SuccessPie.jsx`)
- **Chart Type**: Donut / Pie Chart.
- **Colors**: Mint Green (`#43f2b1`) for successes, Coral Ember (`#ff6b4a`) for failures.
- **Positioning**: Bottom legend with responsive resizing.
