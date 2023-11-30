# 🔒 Security Audit Checklist

This checklist provides essential security safeguards, input hardening steps, and mitigations against vulnerabilities like Server-Side Request Forgery (SSRF).

---

## 🛡️ 1. Server-Side Request Forgery (SSRF) Protection

Because LoadForge executes HTTP requests to arbitrary URLs provided by users:
- [ ] **Private IP Blocking**: Block requests targeting local subnet / internal metadata endpoints:
  - `127.0.0.1` / `localhost`
  - `10.0.0.0/8`
  - `172.16.0.0/12`
  - `192.168.0.0/16`
  - `169.254.169.254` (Cloud Instance Metadata Service)
- [ ] **Protocol Whitelist**: Restrict URL schemes strictly to `http` and `https` (block `file://`, `ftp://`, `gopher://`).
- [ ] **DNS Rebinding Protection**: Resolve target IP once and bind connection directly to verified public IP.

---

## 🔐 2. Input Validation & Request Throttling

- [ ] **Pydantic Bounds Check**: Maintain strict caps on `total_requests <= 10000` and `concurrency <= 500`.
- [ ] **Timeout Enforcement**: Ensure client sessions enforce strict timeout bounds (`timeout_s = 10.0`) so hung sockets terminate cleanly.
- [ ] **Rate Limiting**: Protect the `/test` endpoint from concurrent execution spam with API-level rate limiters (e.g., slowapi).

---

## 🌐 3. Network & Transport Security

- [ ] **TLS Verification**: Enforce valid SSL/TLS certificates when requesting HTTPS targets unless explicit insecure flag is specified.
- [ ] **CORS Restriction**: Tighten backend CORS origins in production deployment.
- [ ] **HTTP Security Headers**: Apply standard security headers (Content-Security-Policy, X-Frame-Options, X-Content-Type-Options) via reverse proxy.
