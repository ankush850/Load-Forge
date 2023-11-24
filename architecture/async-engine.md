# ⚡ Async Concurrency Engine Deep Dive

The core load engine resides in [`backend/engine/load_tester.py`](file:///d:/LoadForge-main/backend/engine/load_tester.py) and is built on top of Python's standard library `asyncio` and `aiohttp`.

---

## 🏎️ Core Concurrency Components

### 1. `aiohttp.ClientSession` & `TCPConnector`
To achieve maximum throughput without exhausting OS socket descriptors:
```python
connector = aiohttp.TCPConnector(limit=effective_concurrency)
async with aiohttp.ClientSession(timeout=timeout, connector=connector) as session:
    await self._schedule_tasks(session, semaphore, records)
```
- **Connection Re-Use**: `aiohttp` reuses underlying TCP keep-alive connections when available.
- **Connection Pool Limit**: Bounded strictly by `limit=effective_concurrency` to avoid socket leaks.

---

### 2. Bounded Concurrency with `asyncio.Semaphore`
To ensure that no more than $C$ requests are in-flight simultaneously:
```python
async def _single_request(
    self,
    session: aiohttp.ClientSession,
    semaphore: asyncio.Semaphore,
    index: int,
    records: List[Dict[str, Any]],
) -> None:
    async with semaphore:
        start = time.perf_counter()
        ok = False
        status = None
        try:
            async with session.get(self.url) as response:
                status = response.status
                await response.read()  # Drain response payload
                ok = 200 <= response.status < 400
        except Exception:
            ok = False

        latency_ms = (time.perf_counter() - start) * 1000
        records[index] = {
            "index": index + 1,
            "latency_ms": round(latency_ms, 2),
            "ok": ok,
            "status": status,
        }
```

---

### 3. High-Precision Monotonic Timing
- Uses `time.perf_counter()` rather than `time.time()` to avoid clock-skew issues during system time updates or NTP adjustments.
- Captures true hardware cycle differences accurate to microsecond resolution.

---

### 4. Task Scheduling Matrix

```mermaid
graph TD
    Start[LoadTester.run] --> ModeCheck{Mode?}
    
    ModeCheck -->|Normal| SchedNormal[Create all tasks bounded by Semaphore]
    ModeCheck -->|Spike| SchedSpike[Effective Concurrency = Total Requests]
    ModeCheck -->|Ramp| SchedRamp[Loop with asyncio.sleep interval]

    SchedNormal --> Gather[asyncio.gather Tasks]
    SchedSpike --> Gather
    SchedRamp --> Gather

    Gather --> Calc[Compute Percentiles & Metrics]
    Calc --> Done[Return Result Dict]
```
