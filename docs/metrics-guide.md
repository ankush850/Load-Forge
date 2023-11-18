# 📊 LoadForge Metrics & Percentiles Guide

LoadForge calculates granular performance indicators to provide deep visibility into system latency, throughput, and error distributions under load.

---

## 📈 Metric Definitions

| Metric | Code Key | Unit | Description |
| :--- | :--- | :--- | :--- |
| **Total Requests** | `total_requests` | count | Total count of HTTP GET attempts launched. |
| **Success Count** | `success_count` | count | Requests returning HTTP status code `200 <= status < 400`. |
| **Failure Count** | `failure_count` | count | Requests returning HTTP `4xx`, `5xx`, connection errors, or timeouts. |
| **RPS** | `requests_per_second` | req/sec | Throughput rate: $\frac{\text{Total Requests}}{\text{Total Duration (s)}}$. |
| **Total Time** | `total_time_s` | seconds | Wall-clock execution time from first dispatch to final completion. |
| **Average Latency**| `avg_latency_ms` | ms | Arithmetic mean of all request round-trip durations. |
| **Minimum Latency**| `min_latency_ms` | ms | Fastest recorded response time in the batch. |
| **Maximum Latency**| `max_latency_ms` | ms | Slowest recorded response time in the batch. |

---

## 🎯 Latency Percentiles (P50, P90, P95, P99)

Averages can hide latency outliers. Percentiles provide true insight into user experience distribution:

```text
Requests (%)
 100% ┼─────────────────────────────────────────────┐
      │                                             │ (P99: Worst 1%)
  95% ┼───────────────────────────────────────┐     │ (P95: Worst 5%)
      │                                       │     │
  50% ┼─────────────────────┐                 │     │ (P50: Median)
      │                     │                 │     │
   0% ┴─────────────────────┴─────────────────┴─────┴──────► Latency (ms)
```

### Percentile Formula in LoadForge:
Percentiles are computed using the nearest-rank method:
$$\text{Rank} = \left\lceil \frac{P}{100} \times N \right\rceil - 1$$
Where $P$ is the percentile (50, 90, 95, 99) and $N$ is the number of sorted latency values.

- **P50 (Median)**: 50% of all requests completed faster than this time. Represents typical user experience.
- **P90**: 90% of requests completed faster than this time.
- **P95 (Highlighted in UI)**: 95% of requests completed faster than this time. Vital for SLA compliance.
- **P99 (Highlighted in UI)**: 99% of requests completed faster than this time. Captures tail latency, GC pauses, database contention, and disk I/O bottlenecks.

---

## 📉 Moving Average Smoothing

In the **Latency Over Time** line chart, raw request-by-request latency can appear noisy. LoadForge includes an optional **Rolling Moving Average** with a window size of $W = 6$:

$$\text{MA}_i = \frac{1}{k} \sum_{j=\max(0, i-W+1)}^{i} \text{Latency}_j$$

Where $k = i - \max(0, i-W+1) + 1$.

Enabling this toggle smooths out transient jitter to reveal the macro performance trajectory.

---

## 🚦 HTTP Status Code Aggregation

LoadForge tallies all response codes into discrete buckets:
- **`200` Bucket**: Successful responses (`200–299`)
- **`400` Bucket**: Client errors (`400–499`, e.g., 400 Bad Request, 401 Unauthorized, 404 Not Found, 429 Too Many Requests)
- **`500` Bucket**: Server errors (`500–599`, e.g., 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout)
- **`error` Bucket**: Network-level failures where no HTTP response code was received (e.g., DNS resolution failure, connection refused, or client socket timeout).
