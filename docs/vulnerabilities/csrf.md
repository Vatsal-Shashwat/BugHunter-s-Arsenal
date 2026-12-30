# Cross-Site Request Forgery (CSRF): Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document Cross-Site Request Forgery (CSRF) ko beginner level se lekar advanced cybersecurity, exploitation, aur web pentesting level tak cover karta hai. Har concept, attack mechanics, SameSite/CORS interaction, token validation flaws, bypass techniques, chaining, JSON CSRF, aur mitigation isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What is CSRF? (Beginner)

**Cross-Site Request Forgery (CSRF)** is a web vulnerability that tricks an authenticated user's browser into sending an unintended request to a vulnerable application where the user is currently logged in.

Because the browser automatically includes credentials (cookies, HTTP auth, client certs), the server treats the forged request as legitimate and performs the action on behalf of the victim.

**Simple Example:**
- Victim is logged into `bank.com`.
- Attacker hosts a page with `<img src="https://bank.com/transfer?to=attacker&amount=1000">`.
- Victim visits attacker's page; browser sends the request with bank cookies.
- Bank processes the transfer without verifying user intent.

**Why it matters in Cybersecurity & Pentesting:**
- CSRF bypasses authentication because the victim is already authenticated.
- Can perform state-changing actions: password change, email change, fund transfer, account deletion.
- Frequently overlooked in modern SPA/API apps, but still relevant when cookies are used without proper protections.
- Chains well with XSS, open redirects, and social engineering.

**Hinglish:** CSRF matlab attacker victim ke browser ko dhokhe se target website pe request bhejwata hai. Victim already logged in hai, isliye browser cookies automatically bhej deta hai aur server samajhta hai request user ne hi ki hai.

---

## 2. How CSRF Works (Attack Mechanics)

### 2.1 Required Conditions for Classic CSRF
For a classic CSRF attack to succeed, three conditions typically must be met:
1. **Relevant action:** There is a state-changing action (POST/GET) worth abusing.
2. **Cookie-based session handling:** Application relies on cookies (or other ambient credentials) for authentication.
3. **No unpredictable parameters:** All request parameters are known or guessable (no CSRF token or other anti-CSRF mechanism).

### 2.2 Attack Flow
1. Victim logs into target application; session cookie set.
2. Attacker crafts a malicious page or link.
3. Victim visits attacker's page while still authenticated.
4. Browser sends request to target with victim's cookies.
5. Server processes request, assuming user intent.
6. Action performed without victim's knowledge.

### 2.3 Delivery Mechanisms
- `<img src="...">` (GET requests)
- `<form action="..." method="POST">` auto-submitted via JS
- `fetch()` / `XMLHttpRequest` (subject to CORS/SameSite)
- `<iframe>` with hidden form
- Links in emails/messages (for GET-based CSRF)

---

## 3. Types of CSRF

### 3.1 Classic CSRF (HTML Form-Based)
- Uses `<form>` to send POST requests.
- Works even with `SameSite=Lax` if top-level navigation triggers.
- Most common in traditional web apps.

### 3.2 GET-Based CSRF
- State-changing actions performed via GET requests.
- Easiest to exploit via `<img>`, `<link>`, or simple link.
- Example: `GET /deleteAccount?id=123` or `GET /transfer?amount=1000`.

### 3.3 POST-Based CSRF
- Action performed via POST form submission.
- Attacker page auto-submits form via JavaScript.

### 3.4 JSON CSRF / API CSRF
- SPA/API apps using JSON bodies and cookie auth.
- Exploitation depends on:
  - Content-Type acceptance (e.g., `text/plain` with JSON body).
  - CORS policy allowing attacker origin with credentials.
  - CSRF token absence in JSON APIs.
- Fetch/XHR with `credentials: 'include'` requires permissive CORS.

### 3.5 Login CSRF
- Force victim to log in to attacker's account.
- Victim's subsequent actions are stored in attacker's account (data exfiltration).

### 3.6 Logout CSRF
- Force logout; low severity but can be chained with other attacks.

### 3.7 File Upload CSRF
- Force victim to upload attacker's file (e.g., malicious avatar, document).

### 3.8 OAuth CSRF / Consent CSRF
- Manipulate OAuth flow state or consent to bind attacker's account.
- Related to OAuth state parameter flaws.

---

## 4. CSRF vs SSRF vs XSS

| Vulnerability | Attacker Controls | Victim Role | Impact |
| :--- | :--- | :--- | :--- |
| **CSRF** | Request sent from victim's browser | Authenticated victim | State-changing actions as victim |
| **SSRF** | Request sent from server | Target server | Internal access from server |
| **XSS** | Script execution in victim's browser | Victim's session | Full client-side control |

---

## 5. Testing Methodology (Beginner to Advanced)

### 5.1 Step 1 - Identify State-Changing Actions
- Profile update, password change, email change, fund transfer, order creation, account deletion, admin actions.
- Note HTTP method, parameters, and whether cookies are used.

### 5.2 Step 2 - Check for Anti-CSRF Protections
- **CSRF tokens:** Hidden form field, custom header (`X-CSRF-Token`), meta tag.
- **SameSite cookies:** `Strict`, `Lax`, `None`.
- **Origin/Referer checks:** Server validates `Origin` or `Referer`.
- **Custom headers:** API requiring `X-Requested-With` or similar.
- **Double-submit cookies:** Token in cookie and body/header must match.

### 5.3 Step 3 - Remove Token / Modify Request
- Remove CSRF token parameter entirely.
- Use attacker's token instead of victim's (token sharing test).
- Change token to random value.
- Test whether token is validated server-side or only client-side.

### 5.4 Step 4 - Test Without Origin/Referer
- Remove `Origin`/`Referer` headers; see if request succeeds.
- Change them to attacker domain; test if server validates them.

### 5.5 Step 5 - Test Cookie Behavior
- Check `SameSite` attribute in `Set-Cookie`.
- Test cross-site form submission behavior.
- Test with different browsers/versions if needed.

### 5.6 Step 6 - Craft PoC
- HTML form auto-submit PoC.
- Include `target` action and method.
- Verify victim's session triggers action without consent.

### 5.7 Step 7 - Assess Impact
- What state is changed?
- Is the action reversible?
- Can it chain with other bugs (e.g., email change → password reset)?

---

## 6. CSRF Token Validation Flaws (Advanced)

### 6.1 Token Absent
- No token at all; classic CSRF applicable.

### 6.2 Token Validation Flaws
- Server checks token presence but not correctness.
- Token tied to user session but not to specific action.
- Token reuse allowed across sessions or users.
- Token reflected from cookie without server-side check (double-submit weakness if cookie not signed).
- Token in URL (leaks via Referer/logs).

### 6.3 Token Sharing / Reuse
- Use attacker's CSRF token in victim's request; if server accepts, vulnerability exists.

### 6.4 Partial Validation
- Some endpoints validate token; others do not.
- Validation only on UI, not API.

---

## 7. SameSite Cookie Bypass (Advanced)

### 7.1 SameSite Types
- `Strict`: Cookie not sent on cross-site requests.
- `Lax`: Sent on top-level GET navigations.
- `None`: Sent on all requests (requires `Secure`).

### 7.2 Bypass Techniques (Authorized Only)
- **GET-based actions:** SameSite=Lax allows top-level GET navigation.
- **Method override:** POST form with `_method=GET` if framework supports.
- **Open redirects:** Use target's own open redirect to trigger same-site navigation.
- **Client-side redirects:** `window.location` to target URL from same-site page if attacker can inject there (chained with XSS).
- **Subdomain trust:** If attacker controls a sibling subdomain, cookies with `Domain` may be sent on cross-origin but same-site requests.
- **Browser inconsistencies:** Older browsers may not enforce SameSite strictly.
- **Chrome's "Lax+POST" 2-minute window:** Recently set cookies without SameSite may be sent on cross-site POST in some scenarios (historical/edge behavior).

---

## 8. JSON CSRF & API CSRF (Advanced)

### 8.1 Why JSON CSRF Is Different
- Classic HTML forms cannot send `application/json` bodies.
- Exploitation requires either:
  - Server accepting `text/plain` or `application/x-www-form-urlencoded` with JSON body.
  - CORS misconfiguration allowing attacker origin with credentials.
  - Flash/Java applet (legacy) or fetch with permissive CORS.

### 8.2 Testing JSON CSRF
- Send JSON body with `Content-Type: text/plain`; check server acceptance.
- Test `Content-Type: application/json` via fetch from another origin; inspect CORS headers.
- Check `Access-Control-Allow-Origin` reflection and `Access-Control-Allow-Credentials: true`.
- Test CSRF token requirement for JSON endpoints.

### 8.3 CORS + CSRF Chains
- Misconfigured CORS (`ACAO: *` with `ACAC: true` is invalid, but origin reflection with credentials is dangerous).
- CORS misconfig allows reading responses, not just sending requests.

---

## 9. CORS & CSRF Interaction

### 9.1 CORS Basics
- CORS relaxes Same-Origin Policy for cross-origin requests.
- Controlled by response headers: `Access-Control-Allow-Origin`, `Allow-Credentials`, `Allow-Methods`, `Allow-Headers`.

### 9.2 Dangerous CORS + CSRF
- Reflected `Origin` with `Allow-Credentials: true` → attacker can read cross-origin responses.
- This turns CSRF-like state-changing requests into data-reading attacks.
- CSRF is about sending requests; CORS misconfig can allow reading responses too.

---

## 10. CSRF in Modern SPA/API Architectures

### 10.1 Cookie-Based APIs
- If API uses cookie auth and no CSRF token, classic CSRF may apply.
- JSON CSRF may be possible if Content-Type validation is weak.

### 10.2 Token-Based Auth (Bearer)
- If API uses `Authorization: Bearer` header, browsers do not send it automatically; classic CSRF not applicable.
- BUT if tokens are stored in cookies or localStorage with XSS, CSRF-like effects may still occur via XSS.

### 10.3 Hybrid Apps
- Mix of cookie auth and token auth; analyze per endpoint.

---

## 11. CSRF Exploitation Chains

- **CSRF + Stored XSS:** XSS can bypass CSRF tokens by reading them from DOM.
- **CSRF + Open Redirect:** SameSite=Lax bypass via top-level navigation.
- **CSRF + OAuth:** State parameter flaws and consent CSRF.
- **CSRF + Account Takeover:** Email change → password reset → account takeover.
- **CSRF + File Upload:** Upload malicious file to victim's account.

---

## 12. False Positives & Verification

- **Token present but not validated:** Test carefully; some frameworks validate only presence.
- **SameSite blocking:** Browser may block cookie; verify with actual cross-site PoC.
- **WAF blocking:** Distinguish WAF block from app behavior.
- **Method restrictions:** Some actions require POST; GET CSRF may not apply.
- **CSRF token tied to session:** Sharing tokens may not work; verify with actual victim session.
- **CORS preflight:** Preflighted requests may be blocked; test without preflight (`text/plain`) where possible.

---

## 13. Defense & Mitigation (For Reporting/Remediation)

- **Anti-CSRF tokens:** Synchronizer token pattern, per-request or per-session tokens, validated server-side.
- **SameSite cookies:** `Lax` or `Strict` for session cookies; `None` only with `Secure` and justified.
- **Origin/Referer validation:** Check `Origin`/`Referer` for state-changing requests.
- **Custom headers:** Require non-simple headers (`X-CSRF-Token`, `X-Requested-With`) for APIs.
- **Double-submit cookies:** Signed cookie + header/body token match.
- **Avoid GET for state changes:** Use POST/PUT/DELETE for state-changing operations.
- **CORS discipline:** Avoid reflecting arbitrary origins with credentials; allowlist trusted origins.
- **Re-authentication for sensitive actions:** Password change, fund transfer require re-auth.
- **Framework defaults:** Use built-in CSRF protection (Django, Rails, Laravel, Spring Security).

---

## 14. CSRF Testing Checklist (For Web Pentesters)

- [ ] Scope and permitted testing confirmed.
- [ ] All state-changing actions identified (profile, password, email, transfers, admin actions).
- [ ] Cookie attributes reviewed (`SameSite`, `Secure`, `HttpOnly`, `Domain`).
- [ ] CSRF tokens identified (form fields, headers, meta tags).
- [ ] Token removal/modification tested.
- [ ] Token reuse across sessions/users tested.
- [ ] Origin/Referer validation tested (removed, changed).
- [ ] SameSite bypass scenarios tested (top-level GET, method override, redirects).
- [ ] JSON/API CSRF tested (Content-Type variations, CORS behavior).
- [ ] CORS misconfigurations noted.
- [ ] CSRF PoC crafted and verified with victim session.
- [ ] Impact assessed and documented.
- [ ] False positives filtered and confidence assigned.
- [ ] Findings documented with PoC, request/response, and remediation.

---

## 15. Tools & Practice Labs

| Category | Tools / Resources |
| :--- | :--- |
| Intercept/Proxy | Burp Suite (Repeater, CSRF PoC generator), OWASP ZAP |
| Out-of-band | Burp Collaborator (for blind interactions) |
| Browser DevTools | Cookie inspection, SameSite testing |
| Custom PoC | HTML form generator, JS fetch PoCs |
| Labs | PortSwigger Web Security Academy (CSRF labs), PentesterLab, HackTheBox, TryHackMe, OWASP Juice Shop |

### Tool Usage Breakdown

- **Burp Suite:** Intercept requests, generate CSRF PoC HTML, test token manipulation.
- **Browser DevTools:** Inspect cookies, SameSite attributes, CORS headers.
- **Custom HTML PoCs:** Auto-submit forms, fetch with credentials (subject to CORS).

---

## 16. Final Note

CSRF is fundamentally about abusing the browser's automatic credential inclusion. Modern browser protections (SameSite, CORS) reduce exposure, but misconfigurations, legacy endpoints, and JSON/API quirks keep CSRF relevant. Always test state-changing actions with and without tokens, check SameSite behavior, and verify CORS configuration.
