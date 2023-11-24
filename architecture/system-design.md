# 🌐 System Design & Request Lifecycle

LoadForge follows a modern, decoupled client-server architecture designed for high scalability, non-blocking I/O, and low latency overhead.

---

## 🏛️ Architectural Layers

```text
┌────────────────────────────────────────────────────────┐
│               Frontend Layer (React 18)                │
│  - Parameter Configuration & Validation                │
│  - Results Dashboard, Latency Line & Bar Charts       │
│  - Test History & Side-by-Side Comparison Engine       │
└───────────────────────────┬────────────────────────────┘
                            │
               HTTP / JSON (REST API)
                            │
┌───────────────────────────▼────────────────────────────┐
│               Backend Layer (FastAPI)                  │
│  - CORS Middleware & Request Validation (Pydantic v2)  │
│  - Test Controller & History Endpoints                 │
└───────────────────────────┬────────────────────────────┘
                            │
              Internal Async Dispatch
                            │
┌───────────────────────────▼────────────────────────────┐
│         Load Engine Layer (asyncio + aiohttp)          │
│  - Non-blocking TCPConnector & Connection Pooling      │
│  - Bounded Semaphore Concurrency Control               │
│  - Millisecond Timestamping & Percentile Computation   │
└───────────────────────────┬────────────────────────────┘
                            │
                   Thread Offloaded I/O
                            │
┌───────────────────────────▼────────────────────────────┐
│              Persistence Layer (Disk JSON)             │
│  - SHA-256 Partitioned JSON File Records               │
│  - Non-blocking File Appending via asyncio.to_thread   │
└────────────────────────────────────────────────────────┘
```

---

## 🔄 End-to-End Test Execution Lifecycle

1. **User Input & Submission**:
   - The user enters target parameters on the React UI.
   - `InputForm` validates URL format and parameter boundaries.
2. **REST API Ingestion**:
   - The frontend issues an asynchronous `POST /test` with `TestRequest` payload.
   - FastAPI parses and validates using Pydantic models.
3. **Async Engine Execution**:
   - `LoadTester` initializes `aiohttp.ClientSession` with a custom `TCPConnector(limit=effective_concurrency)`.
   - `_schedule_tasks()` creates $N$ asynchronous request tasks bounded by an `asyncio.Semaphore`.
   - As tasks complete, high-resolution monotonic timestamps (`time.perf_counter()`) measure round-trip latency.
4. **Metrics Processing**:
   - Computes Success/Failure tallies, Min/Max/Avg latency, RPS, status code buckets, and nearest-rank percentiles (P50, P90, P95, P99).
5. **Persistence**:
   - Generates a UUIDv4 test identifier and stores test metadata and results in `backend/data/history_<hash>.json` using `asyncio.to_thread`.
6. **Frontend Visualization**:
   - React receives the `TestResponse` and renders cards, charts, and smart heuristic insights.
