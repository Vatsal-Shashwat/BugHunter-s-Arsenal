# HTTP Basics: Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document HTTP ko zero se advanced pentesting level tak cover karta hai. Har concept ka breakdown, practical attack vectors aur testing notes isi Markdown file ke andar diye gaye hain.

---

## 1. What is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used for transmitting hypermedia documents between a client and a server.

### Core Characteristics
* **Stateless:** Each request is independent. Server does not remember previous requests by default. State is maintained via Cookies/Tokens.
* **Request-Response Model:** Client sends a request; server sends a response.
* **Plaintext by default:** HTTP does not encrypt traffic. HTTPS wraps HTTP inside TLS/SSL.
* **Text-based (HTTP/1.1):** Human-readable, easy to intercept and modify.

### How It Works
1. Client resolves domain to IP via DNS.
2. Client opens a TCP connection to server (port 80 for HTTP, 443 for HTTPS).
3. Client sends an HTTP Request.
4. Server processes and sends an HTTP Response.
5. Connection closes or stays alive (Keep-Alive).

**Pentester Note:** HTTP plaintext hota hai, isliye MITM attack mein request/response easily read aur modify ho sakta hai—jab tak HTTPS/TLS properly enforced na ho.

---

## 2. HTTP Request Structure

Every HTTP request consists of: **Request Line + Headers + Empty Line + Body**

### Raw Request Example
```http
POST /api/v1/login HTTP/1.1
Host: target.com
User-Agent: Mozilla/5.0
Content-Type: application/json
Content-Length: 45
Cookie: session=abc123

{"username":"admin","password":"test"}
```

### Breakdown of the Request
* **Request Line:** `POST /api/v1/login HTTP/1.1`
  * `POST` = HTTP Method
  * `/api/v1/login` = Request Target / Path
  * `HTTP/1.1` = Protocol Version
* **Headers:** Metadata key-value pairs (Host, User-Agent, Content-Type, Content-Length, Cookie).
* **Empty Line:** Separates headers from body (mandatory).
* **Body:** `{"username":"admin","password":"test"}` — Data sent to server.

**Pentester Note:** Burp Suite mein raw request edit karte waqt sirf body nahi, headers aur request line bhi tamper karo. `Content-Length` mismatch se request smuggling jaise bugs trigger hote hain.

---

## 3. HTTP Methods (Verbs)

| Method | Purpose | Pentester Note |
| :--- | :--- | :--- |
| **GET** | Retrieve data | Parameters visible in URL; cacheable; can leak data in logs. |
| **POST** | Submit data / Create | Body-based; not cached; login/forms. |
| **PUT** | Update/Replace resource | Check IDOR and unauthorized modification. |
| **PATCH** | Partial update | Test mass assignment & auth bypass. |
| **DELETE** | Remove resource | Test CSRF and authorization bypass. |
| **HEAD** | Same as GET, no body | Check headers without body. |
| **OPTIONS** | List supported methods | CORS preflight; reveals allowed methods. |
| **TRACE** | Echo request back | XST risk; often disabled. |
| **CONNECT** | Establish tunnel | Abused for SSRF tunneling / proxy abuse. |

### Advanced Testing Notes
* **Method Override:** Some frameworks accept `X-HTTP-Method-Override: DELETE` in a POST request. Test if it bypasses front-end method restrictions.
* **Idempotency:** GET/PUT/DELETE are idempotent; POST is not. If `GET /delete?id=1` changes state, it's a CSRF vulnerability.
* **Method Fuzzing:** Try POST endpoints with GET, PUT, PATCH, DELETE, OPTIONS, TRACE to uncover hidden functionality.

**Hinglish:** Har endpoint pe sirf wahi method mat try karo jo UI use karta hai. Kabhi kabhi GET request se bhi state change ho jata hai—woh CSRF ka signal hai.

---

## 4. HTTP Status Codes

### Categories
* **1xx:** Informational
* **2xx:** Success
* **3xx:** Redirection
* **4xx:** Client Error
* **5xx:** Server Error

### Important Codes for Pentesters

| Code | Meaning | Pentesting Insight |
| :--- | :--- | :--- |
| **200** | OK | Check response body for sensitive data. |
| **201** | Created | Check if created resource ID is predictable. |
| **204** | No Content | Success with empty body (e.g., DELETE). |
| **301 / 302** | Redirect | Test Open Redirect via Location header. |
| **304** | Not Modified | Caching behavior; header leaks possible. |
| **400** | Bad Request | Malformed syntax; test parameter pollution. |
| **401** | Unauthorized | Needs auth; test auth bypass. |
| **403** | Forbidden | Auth valid but no permission; test path traversal / header bypass. |
| **404** | Not Found | Enumeration; detect soft-404s. |
| **405** | Method Not Allowed | Reveals supported methods. |
| **429** | Too Many Requests | Rate limiting; test bypass via IP headers. |
| **500** | Internal Server Error | Stack trace / debug info leak. |
| **502 / 503** | Bad Gateway / Unavailable | Useful in SSRF / race condition testing. |

**Pentester Note:** Status code ke saath response length aur body bhi compare karo. Kabhi kabhi `200 OK` ke andar error message ya stack trace chhupa hota hai.

---

## 5. HTTP Headers (Deep Dive)

Headers carry metadata that dictates how requests and responses are processed. Misconfigurations lead to vulnerabilities.

### 5.1 Request Headers (Client to Server)
* **Host:** Target domain. Vulnerable to Host Header Injection (password reset poisoning, cache poisoning).
* **User-Agent:** Client info. Spoofable; WAF bypass.
* **Referer:** Previous URL. Can leak tokens; spoofable.
* **Origin:** Sent in CORS requests. Test arbitrary Origin trust.
* **Authorization:** Credentials (Basic, Bearer/JWT).
* **Cookie:** Session IDs. Test tampering, fixation, scope.
* **X-Forwarded-For / X-Real-IP:** Spoofable; IP-based access control bypass (`127.0.0.1`).
* **Content-Type:** Body format. Mismatch causes parser confusion.
* **Content-Length / Transfer-Encoding:** Request Smuggling (CL.TE / TE.CL desync).
* **Accept:** Expected response type.

### 5.2 Response Headers (Server to Client)
* **Server / X-Powered-By:** Version info leak.
* **Set-Cookie:** Assigns cookies. Critical attributes:
  * `HttpOnly` — blocks JS access (XSS mitigation).
  * `Secure` — HTTPS only.
  * `SameSite=Strict/Lax/None` — CSRF mitigation.
  * `Domain` / `Path` — scope; subdomain cookie tossing.
* **Location:** Redirect target. Test Open Redirect & CRLF Injection.
* **Access-Control-Allow-Origin (ACAO):** `*` or reflected origin dangerous.
* **Access-Control-Allow-Credentials (ACAC):** Should not be `true` with `*`.
* **Content-Security-Policy (CSP):** XSS mitigation; test bypass (`unsafe-inline`, wildcards, JSONP).
* **Strict-Transport-Security (HSTS):** Forces HTTPS.
* **X-Frame-Options / frame-ancestors:** Clickjacking protection.
* **X-Content-Type-Options: nosniff:** Stops MIME sniffing.

**Hinglish:** Headers sirf decoration nahi hain—yahi pe Host Injection, CORS misconfig, aur cache poisoning jaise bugs milte hain. Har response header Burp mein dhyan se dekho.

---

## 6. Cookies & Sessions

HTTP is stateless; cookies maintain state.

### Cookie Types
* **Session Cookie:** In-memory, deleted on browser close.
* **Persistent Cookie:** Has `Expires` / `Max-Age`.
* **Secure vs Non-Secure.**

### Pentesting Cookie Attacks
1. **Session Fixation:** Server accepts attacker-supplied session ID.
2. **Cookie Tossing:** Subdomain sets cookie for parent domain to hijack sessions.
3. **Weak Cookie Entropy:** Predictable session IDs.
4. **Missing Flags:** No `HttpOnly` means XSS can steal `document.cookie`.
5. **SameSite=None without Secure:** CSRF / cross-site leak.

**Pentester Note:** Cookie ka `Domain` attribute check karo. Agar parent domain pe cookie set ho rahi hai aur koi subdomain takeover vulnerable hai, toh cookie tossing se account takeover possible hai.

---

## 7. Authentication & Authorization over HTTP

### 7.1 Basic Auth
* Header: `Authorization: Basic base64(username:password)`
* Weakness: Base64 is encoding, not encryption. Must be over HTTPS. Brute-force vulnerable if no rate limit.

### 7.2 Bearer / Token Auth (JWT)
* Header: `Authorization: Bearer <token>`
* Pentesting JWT:
  * Algorithm confusion (`alg: none`, RS256 to HS256).
  * Weak secret (hashcat/john).
  * `kid` header injection (path traversal / SQLi).
  * Expired token acceptance.
  * Claim tampering (`role: admin`).

### 7.3 Session-based Auth
* Cookie + server-side session store.
* Test: IDOR in session IDs, expiration, concurrent sessions.

### 7.4 Digest Auth
* Challenge-response (`WWW-Authenticate: Digest`). Rare; replay risk if nonce reused.

**Hinglish:** JWT ko base64 decode karke claims padho. `alg:none` aur weak secret sabse common JWT bugs hain.

---

## 8. HTTP Caching & Intermediaries

### Caching Headers
* **Cache-Control:** `no-store`, `no-cache`, `private`, `public`, `max-age`.
* **ETag:** Validator; can leak info.
* **Vary:** Dictates caching by headers. Misconfig leads to Web Cache Poisoning / Deception.
* **Age:** Time since cached.

### Pentesting Cache Issues
* **Web Cache Poisoning:** Inject unkeyed headers (`X-Forwarded-Host`) that get cached and served to others.
* **Cache Deception:** Trick CDN into caching authenticated private pages (`/account/profile.css`).

**Pentester Note:** Unkeyed headers (jo cache key ka part nahi hain) pe fuzz karo. `X-Forwarded-Host`, `X-Original-URL`, `X-Rewrite-URL` commonly miss hote hain.

---

## 9. HTTP Versions & Protocol Evolution

### HTTP/1.1
* Text-based, Keep-Alive, pipelining (rare).
* Vulnerability: Request Smuggling via CL/TE desync.

### HTTP/2
* Binary framing, multiplexing, HPACK compression.
* Pentesting HTTP/2:
  * H2.CL / H2.TE smuggling.
  * Stream prioritization abuse (DoS).
  * HPACK bomb.
  * Server push abuse.
  * Downgrade to HTTP/1.1 smuggling.

### HTTP/3 (QUIC)
* Runs over UDP, built-in TLS 1.3.
* Tooling less mature; research ongoing for QUIC-specific attacks.

**Hinglish:** HTTP/2 mein header compression aur multiplexing ki wajah se smuggling bugs zyada subtle hote hain. Burp ka HTTP/2 support enable karke raw frames dekho.

---

## 10. Security Headers Audit Checklist (For Pentesters)

- [ ] HSTS present with adequate `max-age` and `includeSubDomains`.
- [ ] CSP present, no `unsafe-inline`/`unsafe-eval`, no wildcard `*`, strict `default-src`.
- [ ] `X-Content-Type-Options: nosniff` present.
- [ ] `X-Frame-Options: DENY/SAMEORIGIN` or CSP `frame-ancestors` present.
- [ ] `Referrer-Policy` set to `no-referrer` or `strict-origin-when-cross-origin`.
- [ ] `Permissions-Policy` restricts geolocation, camera, microphone.
- [ ] Cookies have `Secure`, `HttpOnly`, appropriate `SameSite`.
- [ ] No verbose headers (`Server`, `X-Powered-By`, stack traces).
- [ ] CORS: No `ACAO: *` with credentials; no arbitrary origin reflection.
- [ ] No `TRACE` method enabled.
- [ ] Redirects (3xx) validate `Location` (no Open Redirect).
- [ ] Rate limiting on auth endpoints (429 behavior tested).

**Hinglish:** Yeh checklist har target pe pehle run karo. Missing headers ya misconfig turant reportable findings ban sakte hain.

---

## 11. Common HTTP-based Vulnerabilities (Quick Reference)

| Vulnerability | HTTP Mechanism | Testing Hint |
| :--- | :--- | :--- |
| **Request Smuggling** | Content-Length vs Transfer-Encoding | Conflicting headers; observe desync. |
| **Host Header Injection** | Host reflection | Password reset, cache poisoning. |
| **CRLF Injection** | `%0d%0a` in headers/path | Inject response headers. |
| **Open Redirect** | Location / `?next=` | Manipulate redirect params. |
| **CSRF** | Cookie auth + state-changing GET/POST | Missing SameSite/CSRF token. |
| **CORS Misconfig** | Origin + ACAO/ACAC | Reflected origins, null origin. |
| **Web Cache Poisoning** | Unkeyed headers + Cache-Control | `X-Forwarded-Host`, `X-Original-URL`. |
| **JWT Attacks** | Authorization: Bearer | `alg:none`, key confusion, weak secret. |
| **HTTP Parameter Pollution** | Duplicate params | `?id=1&id=2` behavior differences. |
| **Method Override** | `X-HTTP-Method-Override` | Bypass method restrictions. |

**Hinglish:** Yeh table quick revision ke liye hai. Har vulnerability ka root HTTP parsing aur trust assumptions mein hai.

---

## 12. Tools & Practice (Hands-on)

* **Intercepting Proxy:** Burp Suite, OWASP ZAP.
* **CLI Tools:** `curl -v`, `httpie`, `wget`.
* **Raw Requests:** `nc` (netcat), `openssl s_client`.
* **HTTP/2 Tools:** `h2csmuggler`, `nghttp`, Burp HTTP/2.
* **Request Smuggling:** `smuggler`, `http2smugl`.
* **Labs:** PortSwigger Web Security Academy (Request Smuggling, Host Header, CORS), PentesterLab.

**Final Note:** HTTP sirf GET/POST nahi hai—yeh ek parser-heavy protocol hai jahan front-end proxy aur back-end server ke discrepancies se sabse critical bugs (smuggling, cache poisoning, host injection) nikalte hain.
