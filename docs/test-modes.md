# 🎯 Load Testing Modes in LoadForge

LoadForge supports three distinct traffic generation modes to simulate different real-world traffic profiles: **Normal**, **Spike**, and **Ramp**.

Choosing the right mode allows you to benchmark baseline latency, observe how your system handles sudden surges, or determine its capacity limits under gradually escalating load.

---

## 📊 Summary Comparison

| Mode | Traffic Shape | Concurrency Behavior | Best Used For |
| :--- | :--- | :--- | :--- |
| **Normal** | Steady, continuous | Bounded by configured `concurrency` (1–500) | Baseline benchmarks, SLA verification, standard throughput |
| **Spike** | Instant burst / impulse | Maximum instantaneous concurrency (`concurrency = total_requests`) | Flash sales, push notification surges, DDoS resilience |
| **Ramp** | Gradual linear increase | Dispatches requests staged across `ramp_up` seconds | Autoscaling verification, cold-start analysis, finding tipping points |

---

## 1. 🟢 Normal Mode (Steady State)

### How It Works:
In **Normal mode**, LoadForge schedules all requests concurrently while bounding simultaneous connections using an asynchronous semaphore:
- Effective Concurrency: `min(concurrency, total_requests)`
- As workers complete requests, subsequent requests are immediately dispatched from the pool until `total_requests` is reached.

```text
Requests / Sec
  ▲
  │    ┌─────────────────────────┐
  │    │  Steady Concurrent Load │
  │    │                         │
  └────┴─────────────────────────┴────► Time
```

### When to Use:
- To measure baseline response times under typical production traffic.
- To verify that API performance meets standard Service Level Objectives (SLOs).
- To establish reliable P50, P95, and P99 latency benchmarks.

---

## 2. ⚡ Spike Mode (Sudden Burst)

### How It Works:
In **Spike mode**, LoadForge bypasses standard concurrency throttling and attempts to dispatch **all total requests simultaneously**:
- Effective Concurrency: `total_requests`
- Creates an instantaneous wave of HTTP GET calls hitting the server at the exact same millisecond.

```text
Requests / Sec
  ▲
  │      █
  │      █ (Sudden Surge)
  │      █
  └──────┴───────────────────────────► Time
```

### When to Use:
- Testing how backend web servers (e.g., Nginx, Gunicorn, Envoy) handle queue overflows and worker exhaustion.
- Simulating flash sales, marketing campaigns, or breaking news alerts.
- Uncovering concurrency race conditions and database connection pool starvation.

> [!WARNING]
> Spike mode can easily saturate local networking ports and remote connection limits. Recommended request counts for spike mode are typically 100–1,000 requests.

---

## 3. 📈 Ramp-up Mode (Gradual Scaling)

### How It Works:
In **Ramp mode**, LoadForge spaces out task creation across a configurable `ramp_up` duration (in seconds):
- Dispatch interval: $\Delta t = \frac{\text{ramp\_up\_s}}{\text{total\_requests}}$
- Each request task is scheduled after an `asyncio.sleep(interval)` delay, while maintaining the overall concurrency ceiling.

```text
Requests / Sec
  ▲
  │              ┌───────────────┐
  │            ┌─┘               │
  │          ┌─┘                 │ (Linear Ramp-Up)
  │        ┌─┘                   │
  └────────┴─────────────────────┴────► Time
```

### When to Use:
- Testing horizontal pod autoscaling (HPA) in Kubernetes or cloud auto-scaling groups.
- Preventing artificial cold-start latency spikes when warming up serverless functions or database caches.
- Pinpointing the precise RPS threshold where response times begin to degrade.

---

## ⚙️ Configuration Matrix in Code

In `backend/engine/load_tester.py`:

```python
if self.mode == "ramp":
    interval = self.ramp_up_s / self.total_requests
    for index in range(self.total_requests):
        tasks.append(
            asyncio.create_task(
                self._single_request(session, semaphore, index, records)
            )
        )
        if interval > 0:
            await asyncio.sleep(interval)
else:
    tasks = [
        asyncio.create_task(
            self._single_request(session, semaphore, index, records)
        )
        for index in range(self.total_requests)
    ]
```
