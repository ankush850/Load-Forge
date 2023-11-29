# 🐍 Backend Deployment Checklist

Ensure all backend configuration, process management, and operating system limits are verified before deploying LoadForge in a production environment.

---

## 🛠️ 1. Environment & Dependencies

- [ ] **Python Version**: Running on Python 3.10+ (Python 3.11 or 3.12 recommended).
- [ ] **Virtual Environment**: Isolated `.venv` created and all `requirements.txt` installed.
- [ ] **Environment Variables**: `PORT`, `HOST`, and storage directories configured via environment variables.

---

## ⚙️ 2. Process Manager & ASGI Server

- [ ] **ASGI Runner**: Uvicorn running behind Gunicorn or systemd unit file for auto-restart on crash.
- [ ] **Worker Scaling**: Gunicorn configured with `uvicorn.workers.UvicornWorker` (`workers = (2 * CPU_CORES) + 1`).
- [ ] **Example Command**:
  ```bash
  gunicorn api.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
  ```

---

## 🔒 3. Reverse Proxy & Networking

- [ ] **Nginx / Caddy Reverse Proxy**: Reverse proxy placed in front of Uvicorn to handle SSL/TLS termination and static asset caching.
- [ ] **CORS Configuration**: Replace `allow_origins=["*"]` with specific trusted domain origins.
- [ ] **OS File Descriptor Limits (`ulimit`)**:
  - Increase open file limit on Linux host:
    ```bash
    ulimit -n 65535
    ```
- [ ] **TCP Socket Tuning**: Enable `SO_REUSEADDR` and adjust `net.core.somaxconn` for high concurrent socket recycling.

---

## 💾 4. Persistence & Permissions

- [ ] **Data Directory**: Ensure `backend/data/` exists and has read/write permissions for the server process user.
- [ ] **Storage Backup**: Automated backup or volume mount for test history files.
