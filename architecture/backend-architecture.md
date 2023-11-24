# 🐍 Backend Architecture

The backend of LoadForge is a lightweight, asynchronous API service built using **FastAPI** and **Pydantic v2**.

---

## 📁 Directory Structure

```text
backend/
├── api/
│   ├── __init__.py
│   └── main.py             # FastAPI endpoints & CORS configuration
├── engine/
│   ├── __init__.py
│   └── load_tester.py      # Core load testing & percentile computation logic
├── models/
│   ├── __init__.py
│   └── schemas.py          # Pydantic v2 validation models
├── storage/
│   ├── __init__.py
│   └── history_store.py    # Non-blocking JSON file storage operations
├── data/                   # Persistent runtime JSON files
└── requirements.txt
```

---

## 🛡️ Middleware & CORS Configuration

LoadForge is configured with permissive development CORS middleware to allow local React development clients to communicate without cross-origin blocks:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 📋 Data Validation Layer (`models/schemas.py`)

Using Pydantic v2 models:
- **`TestRequest`**:
  - `url: AnyHttpUrl`
  - `total_requests: int = Field(..., gt=0, le=10000)`
  - `concurrency: int = Field(..., gt=0, le=500)`
  - `mode: Literal["normal", "spike", "ramp"] = "normal"`
  - `ramp_up: float = Field(0, ge=0)`
- **`LatencyPoint`**:
  - `index: int`
  - `latency_ms: float`
- **`TestResponse`**:
  - Encapsulates summary stats, latency percentiles (`p50`, `p90`, `p95`, `p99`), status code tallies, and latency series array.

---

## 🧵 Thread Offloading for Disk I/O

Python's standard file operations (`open()`, `json.load()`, `json.dump()`) are synchronous and blocking. To prevent blocking the main `asyncio` event loop during history writes and reads, LoadForge utilizes `asyncio.to_thread`:

```python
async def append_history(record: Dict[str, Any]) -> None:
    ...
    await asyncio.to_thread(_append)

async def list_history() -> List[Dict[str, Any]]:
    ...
    return await asyncio.to_thread(_list_all)
```
This offloads disk I/O to a background thread pool, maintaining high event loop responsiveness.
