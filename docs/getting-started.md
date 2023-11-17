# 🚀 Getting Started with LoadForge

This guide walks you through setting up and running **LoadForge** on your local machine for development and testing.

---

## 📋 Prerequisites

Before starting, ensure you have the following installed on your system:

- **Python 3.10+** (Python 3.11 or 3.12 recommended)
- **Node.js 18+** (Node.js 20 LTS recommended)
- **npm** (comes bundled with Node.js) or **pnpm** / **yarn**
- **Git**

---

## 🏗️ 1. Clone the Repository

Clone the project repository to your local system:

```bash
git clone https://github.com/Mayur-Shashidhar.git LoadForge
cd LoadForge
```

The repository structure looks like this:
```text
LoadForge/
├── backend/        # FastAPI async load engine
├── frontend/       # Vite + React + Tailwind frontend
├── docs/           # Documentation guides
├── features/       # Feature specifications
├── architecture/   # Architecture and technical design
├── plans/          # Roadmap and future improvements
└── checklists/     # Verification and operational checklists
```

---

## 🐍 2. Backend Setup (FastAPI)

The backend provides the REST API and coordinates asynchronous load testing workers.

### Step 2.1: Navigate to the backend directory
```bash
cd backend
```

### Step 2.2: Create and activate a Python virtual environment
- **macOS / Linux**:
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```
- **Windows (PowerShell)**:
  ```powershell
  python -m venv .venv
  .venv\Scripts\Activate.ps1
  ```
- **Windows (CMD)**:
  ```cmd
  python -m venv .venv
  .venv\Scripts\activate.bat
  ```

### Step 2.3: Install dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

> **Backend Dependencies:**
> - `fastapi==0.115.0`
> - `uvicorn[standard]==0.30.6`
> - `aiohttp==3.10.5`
> - `pydantic==2.8.2`

### Step 2.4: Run the backend server
```bash
uvicorn api.main:app --reload --port 8000
```

The backend server will start at:
- **API Base URL**: `http://localhost:8000`
- **Interactive Swagger Docs**: `http://localhost:8000/docs`
- **Alternative ReDoc UI**: `http://localhost:8000/redoc`

---

## ⚛️ 3. Frontend Setup (React + Vite)

The frontend is a modern, single-page application built with React, Tailwind CSS, Chart.js, and Framer Motion.

### Step 3.1: Open a new terminal and navigate to `frontend`
```bash
cd frontend
```

### Step 3.2: Install npm dependencies
```bash
npm install
```

### Step 3.3: Start the Vite development server
```bash
npm run dev
```

The frontend will run by default at:
```text
http://localhost:5173
```

---

## 🌐 4. Running Your First Load Test

1. Open your browser and navigate to `http://localhost:5173`.
2. Ensure the backend is active at `http://localhost:8000`.
3. In the **Run a Test** card:
   - **Target URL**: Enter `https://httpbin.org/get` (or your local API endpoint, e.g., `http://localhost:8000/health`).
   - **Total Requests**: Enter `100`.
   - **Concurrency**: Enter `10`.
   - **Test Mode**: Select `Normal`.
4. Click **Start Test**.
5. Once completed, review:
   - Success and Failure counts
   - Average, Min, and Max Latency
   - Requests per Second (RPS)
   - Percentiles: **P50**, **P90**, **P95**, and **P99**
   - Interactive Latency over Time graph
   - HTTP Status Code breakdown

---

## 🔄 5. Verifying Health Check

To quickly verify that the backend API is operational:

```bash
curl http://localhost:8000/health
```

Expected response:
```json
{
  "status": "ok"
}
```

---

## 📁 6. Data Directory Location

When load tests complete, their results are saved locally in the backend's data store:
```text
backend/data/history_<hash>.json
```
This data persists across server restarts and fuels the **History** tab in the UI.
