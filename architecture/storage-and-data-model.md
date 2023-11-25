# 💾 Storage Architecture & Data Model

LoadForge implements a disk-based JSON storage mechanism in [`backend/storage/history_store.py`](file:///d:/LoadForge-main/backend/storage/history_store.py).

---

## 🗄️ Partitioning Scheme

To avoid large single-file bottlenecks, test results are partitioned across JSON files based on the SHA-256 hash of the target endpoint:

```python
def _history_path(url: str) -> Path:
    parsed = urlparse(url)
    key_source = f"{parsed.scheme}://{parsed.netloc}{parsed.path}"
    hashed = hashlib.sha256(key_source.encode("utf-8")).hexdigest()[:16]
    filename = f"history_{hashed}.json"
    return DATA_DIR / filename
```

### Partitioning Characteristics:
- **Hash Truncation**: First 16 hexadecimal characters of SHA-256 hash.
- **Normalization**: Standardizes scheme, host, and path so repeated tests to the same endpoint append to the same partition file.
- **Directory**: Saved under `backend/data/`.

---

## 📄 JSON Document Schema

Each record stored in the JSON array follows this structure:

```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "url": "https://api.example.com/health",
  "total_requests": 500,
  "concurrency": 50,
  "mode": "normal",
  "ramp_up": 0,
  "timestamp": "2026-08-31T05:14:22.987654Z",
  "results": {
    "total_requests": 500,
    "success_count": 500,
    "failure_count": 0,
    "avg_latency_ms": 112.45,
    "min_latency_ms": 64.20,
    "max_latency_ms": 310.80,
    "p50": 105.10,
    "p90": 145.60,
    "p95": 178.90,
    "p99": 265.40,
    "total_time_s": 1.15,
    "requests_per_second": 434.78,
    "status_codes": {
      "200": 500
    },
    "latency_series": [
      { "index": 1, "latency_ms": 84.1 },
      { "index": 2, "latency_ms": 76.5 }
    ]
  }
}
```

---

## ⚡ Asynchronous I/O Operations

- **`append_history(record)`**: Appends a new test run record to its target partition file and stamps it with an ISO-8601 UTC timestamp.
- **`list_history()`**: Scans all `history_*.json` files in `backend/data/`, merges all records, and sorts them by `timestamp` in descending order.
- **`delete_history_item(test_id)`**: Finds and removes the specified test record by `test_id` across partition files, rewriting the updated partition.
