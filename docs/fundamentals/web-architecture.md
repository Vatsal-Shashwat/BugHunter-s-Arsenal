# Web Architecture: Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document Web Architecture ko beginner level se lekar advanced cybersecurity aur web pentesting level tak cover karta hai. Har component, technical term, request flow, trust boundary, aur security implication isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What is Web Architecture? (Beginner)

**Web Architecture** refers to the structure and interaction of components that deliver content and functionality over the web—from the user's browser to backend databases, caches, and third-party services.

**Why it matters in Cybersecurity & Pentesting:**
* Vulnerabilities exist at **trust boundaries** between components.
* Understanding architecture reveals where to test: client, proxy, server, database, cloud.
* Misconfigurations (CDN, proxy, cache, cloud metadata) are common high-impact bugs.
* Modern apps are distributed—attack surface spans APIs, microservices, and third parties.

### Basic Request Flow (High-Level)
* **Browser** sends request after resolving DNS.
* **DNS** maps domain to IP address.
* **CDN / WAF** filters malicious traffic and serves cached edge content.
* **Load Balancer** distributes traffic across backend nodes.
* **Reverse Proxy / API Gateway** handles routing, TLS termination, and rate limiting.
* **App Server** executes backend logic and authentication.
* **Database / Cache** stores and retrieves application state and data.

**Hinglish:** Jab aap website kholte ho, request sirf server tak nahi jaati—beech mein DNS, CDN, WAF, load balancer, proxy, app server, aur database sab involved hote hain. Har layer pe alag attack surface hota hai.

---

## 2. Core Components of Web Architecture

### 2.1 Client (Frontend)
* **What:** Browser, mobile app, SPA (React/Vue/Angular), or API client.
* **Technologies:** HTML, CSS, JavaScript, WebAssembly.
* **Security Relevance:**
  * Client is **untrusted** — all input can be modified.
  * XSS, DOM clobbering, CSRF, clickjacking, client-side prototype pollution.
  * Secrets in JS bundles (API keys, endpoints, debug tokens).
  * Source maps (`.map` files) leaking source code.

**Pentester Note:** Always inspect JS files, source maps, and localStorage/sessionStorage. Client-side validation is never security control.

### 2.2 Web Server (Static/Edge)
* **What:** Serves static files and forwards dynamic requests.
* **Examples:** Nginx, Apache, IIS, Caddy.
* **Security Relevance:**
  * Misconfigured headers, directory listing, path traversal.
  * Default pages and version disclosure (`Server` header).
  * HTTP request smuggling at proxy/server boundary.

### 2.3 Application Server (Backend)
* **What:** Executes business logic, authentication, and data processing.
* **Examples:** Node.js (Express), Python (Django/Flask/FastAPI), PHP, Java (Spring), Go, Ruby on Rails.
* **Security Relevance:**
  * Injection (SQLi, NoSQLi, Command, SSTI).
  * Authentication/authorization flaws (IDOR, BOLA, JWT issues).
  * Deserialization vulnerabilities.
  * Business logic bugs.

### 2.4 Database Layer
* **What:** Persistent data storage.
* **Types:**
  * **Relational (SQL):** MySQL, PostgreSQL, MSSQL, Oracle.
  * **NoSQL:** MongoDB, Redis, Cassandra, DynamoDB.
* **Security Relevance:**
  * SQLi/NoSQLi, mass assignment, exposed DB ports.
  * Weak credentials, unauthenticated Redis/Mongo.
  * Data exfil via backup files or misconfigured snapshots.

### 2.5 Caching Layer
* **What:** Stores frequently accessed data for speed.
* **Types:** Browser cache, CDN cache, reverse proxy cache (Varnish/Nginx), application cache (Redis/Memcached).
* **Security Relevance:**
  * **Web Cache Poisoning:** Unkeyed headers cached and served to others.
  * **Cache Deception:** Private pages cached publicly.
  * Sensitive data in Redis/Memcached (sessions, tokens).

### 2.6 Load Balancer
* **What:** Distributes traffic across multiple servers.
* **Examples:** HAProxy, Nginx, AWS ALB/ELB, F5.
* **Security Relevance:**
  * Session persistence (sticky sessions) manipulation.
  * Header trust issues (`X-Forwarded-For` spoofing).
  * Request smuggling between LB and backend.
  * Health check endpoint exposure.

### 2.7 CDN (Content Delivery Network)
* **What:** Globally distributed cache and edge proxy.
* **Examples:** Cloudflare, Akamai, AWS CloudFront, Fastly.
* **Security Relevance:**
  * Origin IP leakage (bypass CDN/WAF via historical DNS or PTR).
  * Cache poisoning/deception.
  * WAF bypass via CDN edge differentials.
  * Misconfigured CORS and headers at edge.

### 2.8 Reverse Proxy & API Gateway
* **What:** Front door for backend services; handles routing, TLS termination, auth, rate limiting.
* **Examples:** Nginx, Envoy, Kong, AWS API Gateway, Traefik.
* **Security Relevance:**
  * Path normalization differentials (`/admin`, `//admin`, `%2e%2e`).
  * Header spoofing (`X-Original-URL`, `X-Rewrite-URL`).
  * Auth bypass via route mismatches.
  * SSRF pivot to internal services.

### 2.9 WAF (Web Application Firewall)
* **What:** Inspects and filters HTTP traffic based on rules.
* **Examples:** ModSecurity, Cloudflare WAF, AWS WAF, Imperva.
* **Security Relevance:**
  * Bypasses via encoding, case variation, HTTP/2, chunked encoding.
  * Rule gaps, false positives, path confusion.
  * IP allowlisting bypass via `X-Forwarded-For`.

### 2.10 Message Queues & Async Workers
* **What:** Decouple heavy tasks from request-response cycle (e.g., email sending, image processing).
* **Examples:** RabbitMQ, Kafka, AWS SQS, Redis Queues, Celery.
* **Security Relevance:**
  * Unauthenticated queue access (e.g., exposed RabbitMQ management).
  * Deserialization in queue payloads.
  * SSRF / RCE via worker processing untrusted jobs.
  * Race conditions and job replay.

### 2.11 Third-Party Integrations & External Services
* **What:** Payment gateways, OAuth providers, analytics, cloud storage (S3), webhooks.
* **Security Relevance:**
  * SSRF via webhook URLs and URL previews.
  * Insecure OAuth flows (redirect_uri, state, PKCE).
  * Webhook signature validation bypass.
  * S3 bucket misconfigurations (public read/write).

---

## 3. Rendering Models & Client-Server Interaction

### 3.1 SSR (Server-Side Rendering)
* HTML generated on server per request (traditional PHP, Django templates, Next.js SSR).
* **Attack surface:** Server-side rendering bugs, SSTI, cache issues.
* **Security note:** Less client logic exposed, but server templates are high-risk.

### 3.2 CSR (Client-Side Rendering / SPA)
* JavaScript renders UI in browser; data fetched via APIs.
* **Attack surface:** DOM XSS, exposed API endpoints, token storage in localStorage.
* **Security note:** Frontend code is fully visible; never store secrets in JS.

### 3.3 SSG (Static Site Generation) & ISR (Incremental Static Regeneration)
* Pages built at build time or regenerated in background.
* **Attack surface:** Build pipeline supply chain, stale cache poisoning, CDN misconfig.

### 3.4 Hybrid & Edge Rendering
* SSR + CSR mix, edge functions (Cloudflare Workers, Vercel Edge).
* **Attack surface:** Edge runtime injection, cache key confusion, header trust.

---

## 4. Trust Boundaries & Data Flow (Core Concept for Pentesters)

A **trust boundary** is any point where data crosses from a less trusted zone to a more trusted zone.

### Common Trust Boundaries
* Browser to Server (all client input is untrusted).
* CDN/WAF to Backend (headers like `X-Forwarded-For` must be sanitized).
* Reverse Proxy to App Server (path normalization differences).
* App Server to Database (parameterized queries).
* Backend to Internal Microservices (service-to-service auth).
* App Server to Cloud Metadata (`169.254.169.254` — SSRF target).

**Pentester Note:** Map the architecture first. Every arrow in the diagram is a potential trust boundary and a place where parser differentials or auth bypasses occur.

---

## 5. Deployment & Infrastructure Models

### 5.1 Monolithic Architecture
* Single deployable unit containing all features.
* **Security:** Simpler attack surface, but one bug compromises everything; harder to isolate.

### 5.2 Microservices Architecture
* Independent services communicating via HTTP/REST, gRPC, or message queues.
* **Security:** Larger attack surface; internal APIs often lack auth (zero-trust failures); service mesh misconfigurations.

### 5.3 Serverless / FaaS
* Functions run on demand (AWS Lambda, Cloud Functions).
* **Security:** Event injection, insecure environment variables, IAM over-permission, function URL exposure.

### 5.4 Containers & Orchestration
* Docker, Kubernetes.
* **Security:** Exposed Docker API, Kubernetes RBAC misconfig, unauthenticated etcd, container escape, secrets in env vars.

### 5.5 Cloud Infrastructure (AWS/Azure/GCP)
* **Security:** IAM misconfigurations, public S3 buckets, exposed metadata service, overly permissive security groups.

---

## 6. API & Service Communication Patterns

### 6.1 REST
* Stateless, resource-based HTTP APIs.
* **Security:** BOLA/IDOR, mass assignment, excessive data exposure, rate limit bypass.

### 6.2 GraphQL
* Single endpoint, client-defined queries.
* **Security:** Introspection enabled, query depth/complexity DoS, batching brute-force, field-level auth bypass.

### 6.3 gRPC / Protobuf
* Binary RPC over HTTP/2.
* **Security:** Reflection enabled, auth at service mesh level, deserialization issues.

### 6.4 WebSockets
* Full-duplex persistent connection.
* **Security:** Origin check bypass, CSWSH (Cross-Site WebSocket Hijacking), lack of per-message auth.

---

## 7. Security Architecture Controls (Defense in Depth)

* **Authentication:** OAuth2, OIDC, SAML, JWT, session cookies.
* **Authorization:** RBAC, ABAC, policy engines (OPA).
* **Input Validation:** Server-side validation, allowlists, schema validation.
* **Output Encoding:** Context-aware encoding to prevent XSS.
* **TLS Everywhere:** Including internal service-to-service traffic.
* **Secrets Management:** Vault, KMS, environment isolation.
* **Logging & Monitoring:** Centralized logs, anomaly detection, WAF alerts.
* **Rate Limiting & Anti-Automation:** Per-IP, per-user, per-endpoint.

---

## 8. Web Architecture Pentesting Checklist

- [ ] Map all domains, subdomains, and IP ranges (recon).
- [ ] Identify CDN/WAF and test origin IP exposure.
- [ ] Inspect frontend JS bundles and source maps for secrets/endpoints.
- [ ] Enumerate API endpoints from network traffic and JS.
- [ ] Test path normalization differentials between proxy and backend.
- [ ] Check headers trusted by backend (`X-Forwarded-For`, `X-Original-URL`).
- [ ] Test cache poisoning/deception on CDN and reverse proxy.
- [ ] Identify microservices and internal endpoints via SSRF/error leaks.
- [ ] Test cloud metadata access (`169.254.169.254`) via SSRF.
- [ ] Review authentication flows (OAuth redirect_uri, state, PKCE, JWT).
- [ ] Check for exposed admin panels, health checks, debug endpoints.
- [ ] Verify rate limiting and brute-force protections on auth endpoints.
- [ ] Review message queues/webhooks for unauthenticated access.
- [ ] Check storage buckets (S3/GCS/Azure Blob) for public access.

---

## 9. Common Web Architecture Vulnerabilities (Quick Reference)

| Vulnerability | Architectural Layer | Testing Hint |
| :--- | :--- | :--- |
| **SSRF** | App Server / Internal Network | URL params, webhooks, PDF generators. |
| **Cache Poisoning** | CDN / Reverse Proxy | Unkeyed headers (`X-Forwarded-Host`). |
| **Request Smuggling** | Proxy ↔ Backend | CL/TE desync, HTTP/2 downgrade. |
| **Host Header Injection** | Reverse Proxy / App | `Host`, `X-Forwarded-Host` reflection. |
| **Path Confusion** | Proxy ↔ App Server | `//admin`, `%2e%2e`, semicolon tricks. |
| **IDOR / BOLA** | API / App Server | Object ID manipulation, missing auth checks. |
| **Mass Assignment** | App Server / ORM | Extra JSON fields mapped to model. |
| **Exposed Cloud Metadata** | Cloud Infrastructure | SSRF to `169.254.169.254`. |
| **Webhook Signature Bypass** | Third-Party Integration | Missing/weak HMAC validation. |
| **Container/K8s Misconfig** | Infrastructure | Exposed API, RBAC, secrets in env. |

---

## 10. Tools & Practice

* **Recon:** `amass`, `subfinder`, `httpx`, `nuclei`, `Shodan`, `crt.sh`.
* **Intercept & Map:** Burp Suite (Proxy, Repeater, Scanner), OWASP ZAP.
* **API Testing:** Postman, `ffuf`, `kiterunner`, GraphQL Voyager.
* **Cloud/Infra:** `cloud_enum`, `S3Scanner`, `kube-hunter`, `trivy`.
* **Cache/Smuggling:** `Param Miner` (Burp), `smuggler`, `http2smugl`.
* **Labs:** PortSwigger Web Security Academy, PentesterLab, HackTheBox, TryHackMe.

---

**Final Elite Note:** Web architecture is not just a diagram—it is a chain of parsers, caches, trust boundaries, and network hops. The most critical vulnerabilities (SSRF, cache poisoning, smuggling, auth bypass) emerge where two components interpret the same data differently. Always map the full request path before testing.
