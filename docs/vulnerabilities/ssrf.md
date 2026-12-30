# Server-Side Request Forgery (SSRF): Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document Server-Side Request Forgery (SSRF) ko beginner level se lekar advanced cybersecurity, exploitation, aur web pentesting level tak cover karta hai. Har concept, SSRF types, internal network targets, cloud metadata exploitation, filter/WAF bypass, blind SSRF, protocol smuggling, chaining, aur mitigation isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What is SSRF? (Beginner)

**Server-Side Request Forgery (SSRF)** is a vulnerability that occurs when an attacker can make a server-side application send HTTP (or other protocol) requests to arbitrary destinations chosen by the attacker.

**Simple Example:**
- Application fetches a URL provided by the user: `GET /fetch?url=http://example.com`
- Attacker supplies: `url=http://169.254.169.254/latest/meta-data/`
- Server fetches AWS instance metadata and returns sensitive credentials.

**Why it matters in Cybersecurity & Pentesting:**
- SSRF bypasses network perimeter controls because requests originate from the trusted server.
- Often used to access internal services not exposed to the internet.
- Cloud metadata endpoints can leak credentials leading to full cloud account compromise.
- Can chain with other bugs (e.g., Redis RCE, internal admin panels, Gopher smuggling).
- High severity in bug bounty programs and real-world breaches.

**Hinglish:** SSRF matlab attacker server ko bolta hai ki woh kisi arbitrary URL pe request bheje. Server ke andar se request jaati hai, isliye internal network aur cloud metadata tak access mil sakta hai jo bahar se accessible nahi hote.

---

## 2. How SSRF Works (Mechanics)

### 2.1 Request Flow in Vulnerable App
1. User provides a URL or hostname.
2. Server-side code fetches that URL (via HTTP client, curl, urllib, etc.).
3. Response may be returned to user, partially reflected, or processed internally.

### 2.2 Attack Surface
- URL parameters (`?url=`, `?image=`, `?feed=`, `?callback=`, `?webhook=`)
- JSON body fields (`{"url": "..."}`)
- HTTP headers (`Referer`, `X-Forwarded-Host`, `Host`)
- File uploads (remote URL fetch)
- PDF/image generators that fetch remote resources
- Webhooks, importers, link previews, RSS readers
- OAuth/OIDC callback handling
- XML parsers with external entities (XXE is a related but distinct class)

### 2.3 Why Server-Side Matters
- Server often has access to internal networks (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, localhost/127.0.0.1).
- Server may have IAM roles, environment variables, and cloud metadata credentials.
- Server bypasses firewalls that block inbound internet traffic.

---

## 3. Types of SSRF

### 3.1 Basic / In-Band SSRF
- Server fetches attacker-controlled URL and returns the response to the attacker.
- Easiest to detect and exploit.
- Example: "Fetch image from URL" feature returning image content.

### 3.2 Blind SSRF
- Server fetches the URL but does not return response content to attacker.
- Attacker infers execution via out-of-band callbacks (DNS, HTTP, timing).
- Often discovered via Burp Collaborator / Interactsh.
- Impact may still be high (internal service interactions, data exfil via DNS).

### 3.3 Semi-Blind SSRF
- Response not returned directly, but some side channel reveals success/failure (e.g., different error messages, timing, status codes).

### 3.4 SSRF via File Upload / Document Processing
- PDF generators, image processors, video converters fetch remote resources (e.g., HTML to PDF, image URL fetch).
- Common in report generators and content importers.

### 3.5 SSRF via Redirects
- Server fetches an allowed URL that redirects (301/302) to internal targets.
- Bypasses allowlist checks that only validate initial URL.

### 3.6 SSRF via DNS Rebinding
- Attacker-controlled domain resolves to allowed IP at check time, then resolves to internal IP at fetch time.
- Defeats DNS-based allowlists without proper re-validation.

### 3.7 Protocol-Based SSRF
- SSRF is not limited to HTTP; depending on the client, attacker may use:
  - `file://` (local file read)
  - `gopher://` (craft arbitrary TCP payloads — Redis, SMTP, etc.)
  - `dict://` (Redis, Memcached)
  - `ftp://`, `ldap://`, `tftp://`
  - `http://`/`https://`
- Protocol availability depends on the underlying HTTP library.

---

## 4. SSRF Impact & Business Risk

- **Internal network scanning:** Discover internal services and ports.
- **Cloud metadata access:** AWS/GCP/Azure metadata endpoints → credentials, tokens.
- **Internal service abuse:** Redis, Memcached, Elasticsearch, Docker API, Kubernetes API.
- **Authentication bypass:** Access internal admin panels or debug endpoints.
- **Data exfiltration:** Read internal files (`file://`), query internal APIs.
- **RCE chaining:** Redis → SSH key write, Gopher → SMTP, Docker API → container RCE.
- **Bypassing firewalls:** Requests originate from trusted server.
- **Denial of Service:** Resource exhaustion via large fetches or slow-loris to internal services (authorized testing only).

---

## 5. Internal Network Targets & Cloud Metadata

### 5.1 Internal IP Ranges
- `127.0.0.0/8` (localhost)
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`
- `169.254.0.0/16` (link-local, cloud metadata)
- IPv6 equivalents (`::1`, `fc00::/7`, `fe80::/10`)

### 5.2 Cloud Metadata Endpoints
- **AWS:** `http://169.254.169.254/latest/meta-data/` (IMDSv1)
  - IMDSv2 requires token via `PUT` + header; still vulnerable if app supports custom methods/headers.
- **GCP:** `http://metadata.google.internal/computeMetadata/v1/` (requires `Metadata-Flavor: Google` header).
- **Azure:** `http://169.254.169.254/metadata/instance?api-version=2021-02-01` (requires `Metadata: true` header).
- **DigitalOcean:** `http://169.254.169.254/metadata/v1/`
- **Alibaba:** `http://100.100.100.200/latest/meta-data/`
- **Oracle:** `http://192.0.0.192/opc/v1/instance/`

### 5.3 Common Internal Services
- Redis (`6379`), Memcached (`11211`), Elasticsearch (`9200`), Docker API (`2375`), Kubernetes API (`6443`/`10250`), etcd (`2379`), Consul (`8500`), internal admin panels.
- Redis/Memcached often unauthenticated → data exposure or RCE via crafted payloads.

---

## 6. SSRF Detection & Testing Methodology

### 6.1 Step 1 - Identify URL Inputs
- Map all features that fetch remote URLs: image fetch, link preview, webhook, importer, PDF generator, RSS reader, OAuth callback, avatar fetch.
- Check JSON bodies, URL params, headers, form fields.

### 6.2 Step 2 - Basic Detection
- Provide a controlled URL (e.g., Burp Collaborator / Interactsh).
- Observe DNS/HTTP callback to confirm server-side fetch.
- Test with `http://127.0.0.1`, `http://localhost`, `http://169.254.169.254/`.
- Note response differences (timeouts, errors, content).

### 6.3 Step 3 - Blind Detection
- Use out-of-band DNS/HTTP callbacks.
- Check for timing differences when targeting internal IPs.
- Use unique subdomains to detect DNS resolution by the server.

### 6.4 Step 4 - Context & Protocol Testing
- Determine if only HTTP is allowed or other schemes (`file://`, `gopher://`).
- Check if redirects are followed.
- Test both IPv4 and IPv6 targets.
- Test decimal/octal/hex IP encodings.

### 6.5 Step 5 - Filter & WAF Bypass
- Try IP encoding tricks: `127.1`, `2130706433`, `0x7f000001`, `0177.0.0.1`, IPv6 mapped addresses (`::ffff:127.0.0.1`).
- Use DNS rebinding services for allowlist bypass.
- Use redirects on attacker-controlled domain to internal targets.
- Test URL parsing differentials (`@`, `#`, `?`, backslashes).
- Test Unicode/IDN tricks.

### 6.6 Step 6 - Internal Service Exploitation (Authorized Only)
- Port scanning via response timing/errors.
- Query internal metadata/services and document exposure.
- Use `gopher://` to craft arbitrary TCP payloads (Redis, SMTP) where applicable.

---

## 7. SSRF Bypass Techniques (Advanced)

### 7.1 IP Encoding & Representation
- Decimal: `2130706433` = `127.0.0.1`
- Hex: `0x7f000001`
- Octal: `0177.0.0.1`
- Shortened: `127.1`, `127.0.1`
- IPv6: `[::1]`, `[::ffff:127.0.0.1]`
- Mixed forms and leading zeros.

### 7.2 URL Parsing Differentials
- Use `@` to confuse host parsing: `http://attacker.com@127.0.0.1/`
- Use `#`, `?`, backslashes, encoded slashes.
- Different libraries parse URLs differently (e.g., Java vs Python vs Node.js).

### 7.3 Allowlist Bypass
- Redirect from allowed domain to internal target.
- DNS rebinding: domain resolves to allowed IP then internal IP.
- Open redirects on allowed domains.
- Wildcard subdomains / wildcard CDN behavior.

### 7.4 Redirect Chains
- Use multiple redirects to bypass checks that only validate initial URL.
- Chain through trusted domains.

### 7.5 DNS Rebinding
- Services like `rbndr.us`, `1u.ms`, `nip.io` (careful: use only within authorized scope).
- Domain initially resolves to allowed IP, then to internal IP on subsequent queries.
- Requires proper validation logic flaws (TOCTOU in DNS resolution).

### 7.6 Protocol Smuggling
- `gopher://` to send arbitrary bytes (e.g., Redis `SLAVEOF`, `CONFIG SET`).
- `dict://` for Memcached/Redis.
- `file://` for local file read if supported.
- `ldap://` for internal LDAP queries.
- `jar://`, `netdoc://`, `mailto://` in Java-based clients.

### 7.7 Header Injection
- CRLF injection in URL to inject headers (rare, library-dependent).
- `Host` header manipulation.

### 7.8 Method & Body Control
- If app allows only GET, try bypassing via redirect to endpoint that accepts POST.
- Some SSRF filters only check method; use redirects or alternate protocols.

---

## 8. Exploiting Cloud Metadata

### 8.1 AWS IMDSv1
- Endpoint: `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>`
- Returns temporary access keys (AccessKeyId, SecretAccessKey, Token).
- Use with AWS CLI to access cloud resources (authorized testing only).
- IMDSv2 requires token: `PUT /latest/api/token` with `X-aws-ec2-metadata-token-ttl-seconds`; then `GET` with `X-aws-ec2-metadata-token` header.
- SSRF exploitation may still work if app allows custom headers/methods or via gopher.

### 8.2 GCP
- Endpoint: `http://metadata.google.internal/computeMetadata/v1/`
- Requires `Metadata-Flavor: Google` header.
- May be accessible via redirects/header smuggling in some clients.

### 8.3 Azure
- Endpoint: `http://169.254.169.254/metadata/instance?api-version=...`
- Requires `Metadata: true` header.

### 8.4 Impact
- Access to cloud credentials → full account compromise, data exfiltration, lateral movement.
- Always report metadata exposure as critical; never use obtained credentials beyond PoC.

---

## 9. Blind SSRF & Out-of-Band Techniques

- Use Burp Collaborator / Interactsh to confirm server-side fetch.
- Inject unique subdomains to detect DNS resolution.
- Use timing-based detection for internal targets (response delays vs. connection refused).
- Monitor callback for HTTP method, headers, body — reveals client behavior.
- Chain blind SSRF with internal service interactions that trigger out-of-band effects (e.g., Redis `SLAVEOF` to attacker server).

---

## 10. Chaining SSRF with Other Vulnerabilities

- **SSRF + Redis:** `gopher://` to write SSH keys or cron jobs → RCE.
- **SSRF + Cloud Metadata:** Access credentials → full cloud account access.
- **SSRF + Internal Admin Panels:** Bypass auth boundaries and invoke admin actions.
- **SSRF + Docker API (2375):** Create container with host mount → RCE.
- **SSRF + Kubernetes API/Kubelet:** Access cluster resources.
- **SSRF + SMTP:** Use internal SMTP to send emails/spoofing.
- **SSRF + XXE:** Use XML external entities to fetch internal URLs.
- **SSRF + Open Redirect:** Bypass allowlists via redirect chains.

---

## 11. False Positives & Verification

- **Client-side fetch vs server-side fetch:** Ensure request originates from server (observe callbacks).
- **WAF/Proxy blocking:** Responses may come from edge, not origin; verify.
- **Cached responses:** Use cache-busting to confirm live fetch.
- **DNS rebinding detection:** Confirm resolution behavior with controlled DNS.
- **Timing anomalies:** Network latency can mimic internal access; validate with multiple probes.
- **Egress restrictions:** Some environments block outbound traffic; confirm via callbacks.

---

## 12. Defense & Mitigation (For Reporting/Remediation)

- **Allowlist destinations:** Restrict fetch targets to known, trusted domains/IPs.
- **Block internal IP ranges:** Deny requests to private/link-local ranges after DNS resolution (not just URL parsing).
- **DNS rebinding protection:** Resolve DNS first, validate IP, then fetch using resolved IP (pin IP).
- **Disable unnecessary protocols:** Allow only `http`/`https`; block `file://`, `gopher://`, etc.
- **Metadata protection:** Use IMDSv2, enforce headers for GCP/Azure, restrict metadata access from app.
- **Network segmentation:** Isolate application server from sensitive internal services.
- **Egress filtering:** Restrict outbound traffic to required destinations only.
- **Disable redirects or validate each hop:** Validate each redirect target.
- **Authentication for internal services:** Do not rely on network perimeter alone.
- **Timeout and response size limits:** Prevent DoS via large/slow responses.

---

## 13. SSRF Testing Checklist (For Web Pentesters)

- [ ] Scope and permitted testing confirmed.
- [ ] All URL-fetching features mapped (params, JSON, headers, uploads).
- [ ] In-band SSRF tested with controlled callback URL.
- [ ] Blind SSRF tested with out-of-band callbacks.
- [ ] Internal IP ranges tested (`127.0.0.1`, `10.0.0.0/8`, `169.254.169.254`).
- [ ] Cloud metadata endpoints tested where applicable.
- [ ] Protocol support tested (`file://`, `gopher://`, `dict://`).
- [ ] Redirect behavior and allowlist validation tested.
- [ ] IP encoding and URL parsing bypasses attempted.
- [ ] DNS rebinding tested if allowlist based on DNS.
- [ ] Port scanning via SSRF responses/timing (authorized).
- [ ] Internal service exploitation attempted only within scope.
- [ ] Chaining opportunities identified (Redis, metadata, admin panels).
- [ ] False positives filtered and confidence assigned.
- [ ] Findings documented with request/response evidence and remediation.

---

## 14. Tools & Practice Labs

| Category | Tools / Resources |
| :--- | :--- |
| Intercept/Proxy | Burp Suite (Repeater, Collaborator), OWASP ZAP |
| Out-of-band | Burp Collaborator, Interactsh, canarytokens |
| DNS rebinding | `rbndr.us`, `1u.ms`, `nip.io` (authorized only) |
| Protocol smuggling | `gopherus`, custom scripts |
| Cloud testing | `cloud_metadata` checks, AWS CLI (authorized) |
| Payload lists | PayloadsAllTheThings (SSRF section), SecLists |
| Labs | PortSwigger Web Security Academy (SSRF labs), PentesterLab, HackTheBox, TryHackMe |

### Tool Usage Breakdown

- **Burp Collaborator / Interactsh:** Confirm blind SSRF via DNS/HTTP callbacks.
- **`gopherus`:** Generate `gopher://` payloads for Redis, MySQL, FastCGI, etc. (authorized only).
- **`nip.io` / `sslip.io`:** Map domains to IPs for testing (`127.0.0.1.nip.io`).
- **Custom scripts:** Automate IP encoding and redirect chain testing.

---

## 15. Final Note

SSRF is fundamentally about abusing a server's trust position to reach systems the attacker cannot access directly. The most impactful cases involve cloud metadata, internal services, and protocol smuggling. Always validate with controlled callbacks, respect scope, and report metadata exposure as critical.
