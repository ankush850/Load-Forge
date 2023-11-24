# ⚛️ Frontend Architecture & Component Hierarchy

The LoadForge frontend is built with **React 18**, **Vite**, **Tailwind CSS**, **Framer Motion**, and **Chart.js**.

---

## 🌳 Component Tree Hierarchy

```text
App.jsx (Root State: active tab ['test' | 'history'])
│
├── Floating Navbar (Sliding Framer Motion pill)
│
├── Home.jsx (Active: 'test')
│   ├── InputForm.jsx (URL, requests, concurrency, mode, ramp)
│   ├── LoadingSpinner.jsx (Conditional execution state)
│   └── ResultsDashboard.jsx
│       ├── TestMetaCard.jsx (Summary badges)
│       ├── Metric Cards (Success, Fail, Avg, RPS, Min, Max, Total)
│       ├── Percentile Cards (P50, P90, P95, P99)
│       ├── LatencyChart.jsx (Line chart + Moving Average toggle)
│       ├── SuccessPie.jsx (Pie chart for success vs. fail)
│       ├── StatusChart.jsx (Bar chart for HTTP 200, 400, 500)
│       └── InsightsPanel.jsx (Dynamic diagnostic bullets)
│
└── History.jsx (Active: 'history')
    ├── PreviousTests.jsx (History table, select row, compare checkbox, delete)
    ├── Delete Confirmation Modal (Portal-like overlay)
    └── SelectedRun.jsx
        ├── ResultsDashboard.jsx (When 1 run is selected)
        └── CompareView.jsx (When 2 runs are selected for diff analysis)
```

---

## 🔄 State Management Strategy

LoadForge leverages React's built-in unidirectional data flow and hooks:
- **`useState`**:
  - `active`: Current view tab (`test` vs `history`).
  - `results` & `meta`: Current test run data on the Home page.
  - `items`: History records loaded from backend on the History page.
  - `selectedRun`: The currently highlighted historical test.
  - `compareSelection`: Array of up to 2 UUIDs for side-by-side run comparison.
- **`useMemo`**:
  - `compareItems`: Automatically filters `items` matching `compareSelection` IDs.
- **`useEffect`**:
  - Outside click listener for custom dropdown menu dismissal.
  - Smooth auto-scrolling to `#selected-run` when a history row is clicked.

---

## 📊 Chart.js Canvas Integration

Charts are rendered using `react-chartjs-2` wrapping `Chart.js 4.x`:
- Scale registers: `CategoryScale`, `LinearScale`, `ArcElement`, `BarElement`, `LineElement`, `PointElement`, `Tooltip`, `Filler`, `Legend`.
- Dark theme styled axes with customized grid lines (`rgba(255, 255, 255, 0.08)`) and muted text labels (`#cbd5f5`).
