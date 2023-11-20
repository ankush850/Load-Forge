# 🧪 Configurable Load Testing

LoadForge allows developers and QA teams to simulate realistic HTTP workload scenarios against any accessible web application or REST API.

---

## ⚙️ Configurable Parameters

### 1. Target URL
- **Field**: `url`
- **Type**: String (Valid HTTP/HTTPS URI)
- **Auto-Formatting**:
  - LoadForge includes smart input sanitization on blur (`handleUrlBlur`):
    - Automatically prepends `https://` if no scheme is provided.
    - Strips extraneous leading/trailing whitespace.
- **Example**: `https://api.example.com/v1/orders`

---

### 2. Total Requests
- **Field**: `total_requests`
- **Type**: Integer
- **Default**: `500`
- **Range**: `1` to `10,000`
- **Behavior**: Determines the total number of HTTP GET requests dispatched across the entire test lifecycle.

---

### 3. Concurrency
- **Field**: `concurrency`
- **Type**: Integer
- **Default**: `50`
- **Range**: `1` to `500`
- **Behavior**: Controls the maximum number of simultaneous open HTTP socket connections managed concurrently by `aiohttp` and bounded by `asyncio.Semaphore`.

---

### 4. Test Mode Selection
- **Field**: `mode`
- **Options**:
  - `normal`: Continuous steady load.
  - `spike`: Instant concurrent burst where concurrency equals `total_requests`.
  - `ramp`: Gradual staged traffic increase.

---

### 5. Ramp Up Duration
- **Field**: `ramp_up`
- **Type**: Float (seconds)
- **Default**: `5`
- **Availability**: Enabled only when `mode === "ramp"`.
- **Behavior**: Staggers request dispatch at intervals of $\frac{\text{ramp\_up\_s}}{\text{total\_requests}}$.

---

## 🛡️ Input Validation & Safety Guards

Both frontend and backend implement layered validation:
1. **Frontend Validation (`Home.jsx` / `InputForm.jsx`)**:
   - URL scheme verification (`http:` or `https:`).
   - Numeric range validation before sending API payload.
   - Dynamic UI disabling for disabled inputs (e.g., Ramp Up input when mode is not Ramp).
2. **Backend Validation (`api/main.py` & `schemas.py`)**:
   - Pydantic v2 strict type and boundary verification (`gt=0, le=10000`).
   - Rejection with HTTP 400 if constraints are violated.
