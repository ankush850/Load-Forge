# ⚡ Real-Time Streaming Plan (WebSockets / SSE)

This specification details how LoadForge will upgrade from batch request-response execution to live real-time metrics streaming over **WebSockets** or **Server-Sent Events (SSE)**.

---

## 🎯 Objectives

Currently, when running tests with thousands of requests, the UI shows a loading spinner until all requests finish.
With streaming:
- The line chart will animate live request-by-request in real time.
- Success and failure counters will tick up dynamically.
- Users can click an **Abort Test** button to cancel in-flight executions immediately.

---

## 🏗️ Architecture Design

```mermaid
sequenceDiagram
    participant UI as React Frontend
    participant WS as FastAPI WebSocket /ws/test
    participant Engine as Async Load Engine
    participant Target as Target Endpoint

    UI->>WS: Connect & Send TestConfig JSON
    WS->>Engine: Initialize Test Session
    loop As requests complete
        Engine->>Target: HTTP GET
        Target-->>Engine: Status & Latency
        Engine->>WS: Push Event (index, latency_ms, status)
        WS-->>UI: WebSocket Message (progress update)
        UI->>UI: Update Chart Canvas & Counters Live
    end
    Engine->>WS: Final Summary Event (P50, P95, P99, RPS)
    WS-->>UI: Test Completed Payload
    WS->>UI: Close WebSocket Connection
```

---

## 📦 Protocol & Message Format

### 1. Client Init Payload (`/ws/test`)
```json
{
  "type": "start_test",
  "url": "https://api.example.com/v1",
  "total_requests": 2000,
  "concurrency": 100,
  "mode": "normal"
}
```

### 2. Live Request Event (Throttled or Batch streamed at 20Hz)
```json
{
  "type": "request_completed",
  "index": 42,
  "latency_ms": 112.5,
  "status": 200,
  "completed_count": 42,
  "success_count": 41,
  "failure_count": 1
}
```

### 3. Client Abort Signal
```json
{
  "type": "abort_test"
}
```
Engine cancels all pending `asyncio.Task` instances via `task.cancel()` and finalizes stats up to the cancellation point.
