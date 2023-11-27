# 🌐 Distributed Multi-Node Load Testing Plan

To scale beyond a single machine's socket and network card limits (50,000+ RPS), LoadForge will introduce a distributed Master-Worker cluster architecture.

---

## 🏛️ Master-Worker Topology

```mermaid
graph TD
    UI[Frontend Dashboard] -->|REST / WebSocket| Master[LoadForge Coordinator / Master Node]
    
    subgraph MessageBroker ["Task Broker & Aggregation Layer (Redis)"]
        Queue[Work Partition Queue]
        PubSub[Result Metrics Pub/Sub]
    end

    Master -->|Publish Test Plan| Queue
    
    subgraph WorkerPool ["Distributed Load Generators"]
        W1[Worker Node 1 - us-east]
        W2[Worker Node 2 - eu-central]
        W3[Worker Node 3 - ap-south]
    end

    Queue --> W1
    Queue --> W2
    Queue --> W3

    W1 -->|HTTP Flood| Target[Target System]
    W2 -->|HTTP Flood| Target
    W3 -->|HTTP Flood| Target

    W1 -->|Push Telemetry| PubSub
    W2 -->|Push Telemetry| PubSub
    W3 -->|Push Telemetry| PubSub

    PubSub --> Master
    Master --> UI
```

---

## 🚀 Key Architectural Components

### 1. Master Coordinator Node:
- Validates total workload (e.g., 100,000 requests, concurrency 5,000).
- Divides the workload proportionally across $K$ active registered worker nodes.
- Synchronizes test start times across all workers using NTP timestamps to ensure uniform traffic arrival.
- Merges individual worker latency arrays into global percentiles.

### 2. Lightweight Worker Agent (`loadforge-worker`):
- Runs as a headless Docker container or daemon process.
- Receives partitioned test instructions via Redis / RabbitMQ.
- Executes async load using local event loops and reports batched latency metrics back to the coordinator.

### 3. Geographic Traffic Distribution:
- Enables benchmarking multi-region CDNs and geographically distributed APIs by assigning traffic percentages to specific worker regions (e.g., 40% US, 30% EU, 30% APAC).
