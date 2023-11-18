# 🛠️ LoadForge Troubleshooting & FAQ

This guide helps troubleshoot common issues encountered when running or testing with LoadForge.

---

## 🛑 Common Errors & Resolutions

### 1. "Failed to fetch" / "Network Error" on Frontend
- **Cause**: The React frontend cannot reach `http://localhost:8000`.
- **Solution**:
  1. Verify the backend process is active in terminal:
     ```bash
     curl http://localhost:8000/health
     ```
  2. If the backend is on a different port, update `API_BASE` in `frontend/src/pages/Home.jsx` and `frontend/src/pages/History.jsx`.

---

### 2. "URL must start with http or https"
- **Cause**: Target URL was entered without a scheme.
- **Solution**:
  LoadForge auto-prepends `https://` on input blur. Ensure the URL is valid, e.g., `https://example.com/api` or `http://localhost:3000`.

---

### 3. "total_requests must be <= 10000" or "concurrency must be <= 500"
- **Cause**: LoadForge enforces built-in safety boundaries to protect your local machine from socket exhaustion and thread starvations.
- **Solution**:
  - Keep `total_requests` within `1` to `10,000`.
  - Keep `concurrency` within `1` to `500`.
  - If you need higher limits for testing private infrastructure, adjust `MAX_REQUESTS` and `MAX_CONCURRENCY` in `backend/api/main.py`.

---

### 4. `ClientConnectorError: Cannot connect to host`
- **Cause**: The target endpoint is offline, unreachable, or refused the TCP connection.
- **Solution**:
  - Check if the target server is running.
  - Verify that firewall or VPN settings are not blocking the outgoing connection.
  - Test connectivity manually via `curl <target_url>`.

---

### 5. `asyncio.TimeoutError` or High Failure Count
- **Cause**: The default request timeout in the async engine is **10.0 seconds**. If the target server hangs or fails to respond within 10 seconds under concurrency, the request is marked as failed.
- **Solution**:
  - Check if the target server has connection pool limits or rate limiters (e.g., 429 Too Many Requests).
  - Lower the `concurrency` setting to avoid overwhelming the target.

---

### 6. Chart.js Blank Canvas or Rendering Artifacts
- **Cause**: Data points not parsed or zero requests completed.
- **Solution**:
  - Refresh the page or select another completed run in the **History** tab.
  - Inspect the browser console (`F12`) for any JavaScript warnings.

---

## ❓ Frequently Asked Questions (FAQ)

### Q: Where is my test history stored?
**A**: Test results are stored as JSON files partitioned by hashed URLs in the `backend/data/` folder (e.g., `backend/data/history_*.json`).

### Q: Does LoadForge support HTTP POST, PUT, or custom headers?
**A**: Currently, LoadForge is optimized for high-throughput HTTP GET benchmarking. Support for custom HTTP methods, headers, and request payloads is planned (see [`plans/realtime-streaming-plan.md`](../plans/realtime-streaming-plan.md)).

### Q: Can LoadForge run on Windows, macOS, and Linux?
**A**: Yes. LoadForge uses cross-platform Python `asyncio` and standard Node.js toolchains.
