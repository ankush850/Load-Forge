# ✈️ Pre-Flight Load Testing Checklist

Follow this checklist before initiating high-concurrency load tests against target servers or staging environments.

---

## 🛑 1. Target Environment & Authorization

- [ ] **Authorization**: Ensure you have explicit permission to stress test the target endpoint.
- [ ] **Target Tier**: Confirm the target environment is a designated staging, perf-test, or isolated environment rather than customer-facing production.
- [ ] **Third-Party Services**: Verify whether the endpoint invokes paid third-party APIs (e.g., Stripe, Twilio, OpenAI, AWS SES) and mock them out if necessary.
- [ ] **Database & Seed Data**: Confirm backend databases have sufficient test records and won't get locked by foreign key cascades.

---

## 🌐 2. Network & Host Readiness

- [ ] **Local Resource Headroom**: Check that your local machine has sufficient CPU and memory headroom before launching 500+ concurrency.
- [ ] **Firewall & Rate Limiters**: Verify if WAF (Cloudflare, AWS WAF) or rate limiters are configured to block test IPs with HTTP 429.
- [ ] **DNS & Latency**: Test single-request ping/curl latency to establish a baseline before applying concurrent load.

---

## ⚙️ 3. LoadForge Test Configuration

- [ ] **URL Verification**: Ensure the target URL starts with `http://` or `https://` and points to the intended route.
- [ ] **Start Small**: Run a warm-up test first (e.g., 50 requests, concurrency 5) before ramping up to 5,000+ requests.
- [ ] **Appropriate Mode**:
  - Use **Normal** for standard throughput benchmarking.
  - Use **Spike** for sudden burst testing.
  - Use **Ramp** for scaling analysis.
- [ ] **Ramp Duration**: Ensure `ramp_up` is greater than 0 if running in **Ramp** mode.
