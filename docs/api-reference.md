# 🔌 LoadForge API Reference

LoadForge provides a high-performance REST API built with FastAPI. It handles validation, initiates asynchronous load tests, returns percentile-rich benchmark summaries, and manages historical test records.

- **Base URL**: `http://localhost:8000`
- **OpenAPI Specification**: `http://localhost:8000/openapi.json`
- **Swagger Interactive UI**: `http://localhost:8000/docs`

---

## 📑 Endpoints Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Server health check endpoint |
| `POST` | `/test` | Execute a load test and retrieve aggregated metrics |
| `GET` | `/history` | Retrieve all past load test results sorted by date |
| `DELETE` | `/history/{test_id}` | Delete a specific test record by UUID |

---

## 1. Health Check

Checks if the FastAPI backend service is running and ready to accept requests.

- **Method**: `GET`
- **Path**: `/health`
- **Auth**: None

### Response
- **Status Code**: `200 OK`
- **Body**:
```json
{
  "status": "ok"
}
```

---

## 2. Run Load Test

Launches a concurrent load test against the specified HTTP endpoint. Upon completion, the result is saved to persistent storage and returned.

- **Method**: `POST`
- **Path**: `/test`
- **Headers**: `Content-Type: application/json`

### Request Body Schema (`TestRequest`)

| Field | Type | Required | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `url` | `string` (URL) | Yes | Valid HTTP/HTTPS URI | The target URL to test. |
| `total_requests` | `integer` | Yes | `1 <= n <= 10000` | Total number of HTTP GET requests to send. |
| `concurrency` | `integer` | Yes | `1 <= n <= 500` | Maximum simultaneous open connections. |
| `mode` | `string` | No | `"normal"`, `"spike"`, `"ramp"` (Default: `"normal"`) | Traffic generation pattern. |
| `ramp_up` | `number` (float) | No | `>= 0` (Required `> 0` if mode is `"ramp"`) | Duration in seconds over which requests are staged. |

### Example Request
```json
{
  "url": "https://httpbin.org/get",
  "total_requests": 200,
  "concurrency": 25,
  "mode": "normal",
  "ramp_up": 0
}
```

### Response Schema (`TestResponse`)
- **Status Code**: `200 OK`
- **Body**:
```json
{
  "total_requests": 200,
  "success_count": 200,
  "failure_count": 0,
  "avg_latency_ms": 142.35,
  "min_latency_ms": 78.21,
  "max_latency_ms": 412.56,
  "p50": 135.40,
  "p90": 198.75,
  "p95": 245.10,
  "p99": 389.60,
  "total_time_s": 1.25,
  "requests_per_second": 160.00,
  "status_codes": {
    "200": 200
  },
  "latency_series": [
    { "index": 1, "latency_ms": 112.40 },
    { "index": 2, "latency_ms": 95.12 }
  ]
}
```

### Error Responses

#### `400 Bad Request` — Validation Error
Triggered when input parameters violate system bounds:
```json
{
  "detail": "total_requests must be <= 10000"
}
```
Or:
```json
{
  "detail": "ramp_up must be greater than 0 for ramp mode"
}
```

#### `500 Internal Server Error` — Execution Failure
Triggered if the target is entirely unreachable or the async engine encountered an unhandled exception:
```json
{
  "detail": "Test failed"
}
```

---

## 3. Get Test History

Returns a list of all historical test runs across all targets, sorted chronologically in descending order (most recent first).

- **Method**: `GET`
- **Path**: `/history`

### Response
- **Status Code**: `200 OK`
- **Body**:
```json
[
  {
    "id": "c7a8b9e1-23d4-4e5f-a6b7-8c9d0e1f2a3b",
    "url": "https://httpbin.org/get",
    "total_requests": 200,
    "concurrency": 25,
    "mode": "normal",
    "ramp_up": 0,
    "timestamp": "2026-08-31T05:12:00.123456Z",
    "results": {
      "total_requests": 200,
      "success_count": 200,
      "failure_count": 0,
      "avg_latency_ms": 142.35,
      "min_latency_ms": 78.21,
      "max_latency_ms": 412.56,
      "p50": 135.40,
      "p90": 198.75,
      "p95": 245.10,
      "p99": 389.60,
      "total_time_s": 1.25,
      "requests_per_second": 160.00,
      "status_codes": { "200": 200 },
      "latency_series": [ ... ]
    }
  }
]
```

---

## 4. Delete Test History Record

Deletes a single test run record from the persistent JSON storage by its unique `id`.

- **Method**: `DELETE`
- **Path**: `/history/{test_id}`

### Parameters
- `test_id` (`string`, path parameter): UUID string of the test run to remove.

### Success Response
- **Status Code**: `200 OK`
- **Body**:
```json
{
  "message": "Test deleted successfully"
}
```

### Error Response
- **Status Code**: `404 Not Found`
- **Body**:
```json
{
  "detail": "Test not found"
}
```
