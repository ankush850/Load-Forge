# 🏗️ LoadForge Architecture & System Design

This section documents the end-to-end technical architecture, concurrency models, asynchronous execution engines, and data flow of LoadForge.

---

## 🧭 Architecture Documents

| Document | Focus Area | Key Concepts |
| :--- | :--- | :--- |
| 🌐 [**System Design**](./system-design.md) | High-level topology | Client-server model, REST APIs, full request-response lifecycle |
| ⚡ [**Async Engine**](./async-engine.md) | Concurrency & networking | `asyncio`, `aiohttp.ClientSession`, `TCPConnector`, `Semaphore` throttling, task scheduling |
| 🐍 [**Backend Architecture**](./backend-architecture.md) | Server framework & logic | FastAPI, Pydantic v2 schemas, CORS middleware, error handling, thread offloading |
| ⚛️ [**Frontend Architecture**](./frontend-architecture.md) | UI architecture & state | React 18 component tree, state flows, Chart.js integrations, Framer Motion animations |
| 💾 [**Storage & Data Model**](./storage-and-data-model.md) | Persistence & schemas | JSON file partitioned storage, SHA-256 URL hashing, thread-safe asynchronous I/O |

---

## 📐 High-Level Architecture Diagram

```mermaid
graph TD
    subgraph Frontend ["Frontend (React + Vite)"]
        UI[UI Dashboard / Input Form]
        Charts[Chart.js / Visualizations]
        HistoryView[History & Comparison View]
    end

    subgraph Backend ["Backend (FastAPI)"]
        API[REST API Layer /api/main.py]
        Engine[Async Load Engine /engine/load_tester.py]
        Store[History Store /storage/history_store.py]
    end

    subgraph Disk ["Disk Storage"]
        JSONFiles[(data/history_*.json)]
    end

    subgraph Target ["Target System"]
        TargetServer[Web Application / REST API]
    end

    UI -->|POST /test| API
    HistoryView -->|GET /history & DELETE /history/:id| API
    API -->|Instantiates & Runs| Engine
    Engine -->|Async HTTP GET Pool| TargetServer
    TargetServer -->|HTTP Responses / Timings| Engine
    Engine -->|Aggregated Metrics| API
    API -->|append_history()| Store
    Store -->|Asynchronous File I/O| JSONFiles
    API -->|TestResponse JSON| UI
    UI -->|Render Latency & Stats| Charts
```
