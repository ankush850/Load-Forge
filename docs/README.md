# 📚 LoadForge Documentation

Welcome to the official documentation for **LoadForge**, a modern, full-stack performance testing platform designed to simulate controlled HTTP traffic on web applications and APIs, calculate latency percentiles, and deliver real-time visual insights.

---

## 🧭 Documentation Directory

Explore the dedicated documentation guides below:

| Guide | Description | Target Audience |
| :--- | :--- | :--- |
| 🚀 [**Getting Started**](./getting-started.md) | Step-by-step instructions for local setup, dependencies, and running both backend and frontend services. | Developers, QA Engineers |
| 🔌 [**API Reference**](./api-reference.md) | Comprehensive REST API specifications, endpoints (`/health`, `/test`, `/history`), schemas, and response formats. | Backend Engineers, Integrators |
| 🎯 [**Test Modes Guide**](./test-modes.md) | Deep dive into test traffic patterns: **Normal** (steady state), **Spike** (instant blast), and **Ramp** (gradual increase). | Performance Testers, DevOps |
| 📊 [**Metrics & Percentiles Guide**](./metrics-guide.md) | Mathematical definitions and explanations of RPS, P50, P90, P95, P99 percentiles, and moving averages. | All Users, SREs |
| 🛠️ [**Troubleshooting & FAQ**](./troubleshooting.md) | Common errors (CORS, timeouts, connection limits, validation issues) and how to resolve them. | All Users |

---

## 🌟 Quick Overview of LoadForge

LoadForge is built with a decoupled client-server architecture:
- **Backend**: FastAPI with Python `asyncio` and `aiohttp` for high-throughput asynchronous HTTP dispatching.
- **Frontend**: React (Vite) with Tailwind CSS, Framer Motion, and Chart.js for data visualization and interactive run comparison.
- **Storage**: Lightweight asynchronous file-based JSON persistence partitioned by endpoint hash.

```text
[ React Dashboard (Vite) ] ── (HTTP REST) ──> [ FastAPI Server (Uvicorn) ]
                                                        │
                                                        ▼
                                              [ Async Engine (aiohttp) ]
                                                        │
                                                        ▼
                                            [ Target Web / API Server ]
```

---

## 🔗 Related Folders

- 🚀 [**Features Specification**](../features/README.md) — Detailed feature breakdowns and UI workflows.
- 🏗️ [**System Architecture**](../architecture/README.md) — Concurrency models, async internals, and component diagrams.
- 🗺️ [**Engineering Plans & Roadmap**](../plans/README.md) — Future blueprints (DB migration, WebSocket streaming, distributed testing).
- ✅ [**Operational Checklists**](../checklists/README.md) — Pre-flight, deployment, security, and QA verification checklists.
