# Insecure Direct Object Reference (IDOR) / BOLA: Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document IDOR (Insecure Direct Object Reference) aur BOLA (Broken Object Level Authorization) ko beginner level se lekar advanced cybersecurity aur web pentesting level tak cover karta hai. Har concept, object reference patterns, testing methodology, enumeration, bypass techniques, impact assessment, chaining, aur mitigation isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What is IDOR? (Beginner)

**IDOR (Insecure Direct Object Reference)** is an access control vulnerability where an application exposes a direct reference to an internal object (such as a database key, file name, account number, or record ID) and fails to verify that the requesting user is authorized to access that specific object.

**BOLA (Broken Object Level Authorization)** is the API-centric term for the same class of vulnerability, commonly referenced in OWASP API Security Top 10 (API1:2023).

**Simple Example:**
- A user accesses their invoice at `GET /api/invoices/1024`.
- Changing the ID to `GET /api/invoices/1025` returns another user's invoice because the server does not check ownership.
- That is IDOR/BOLA.

**Why it matters in Cybersecurity & Pentesting:**
- IDOR is one of the most common and high-impact web/API vulnerabilities.
- It exposes private user data, financial records, PII, internal files, and admin functionality.
- Often easy to test manually; automated scanners frequently miss it because logic varies per endpoint.
- Frequently leads to account takeover, data breach, and regulatory compliance failures.

**Hinglish:** IDOR matlab application kisi object (record, file, user) ka direct reference expose karta hai—jaise URL mein `id=1024`—lekin check nahi karta ki request karne wala user us object ka owner hai ya nahi. ID badal do, doosre ka data mil jayega.

---

## 2. Access Control Fundamentals (Refresher)

Before testing IDOR, understand access control models:

- **Authentication:** Who are you? (login, session, token)
- **Authorization:** What are you allowed to do? (roles, ownership, policies)
- **Object-level authorization:** Can this user access *this specific object*?
- **Function-level authorization:** Can this user access *this endpoint/action*?
- **Horizontal privilege escalation:** User A accesses User B's objects (same privilege level) — classic IDOR.
- **Vertical privilege escalation:** Normal user accesses admin functionality/objects — function-level or object-level auth flaw.

**Key insight:** IDOR is primarily an **object-level authorization** failure, not just an identifier guessing problem.

---

## 3. Where IDOR Occurs (Object Reference Patterns)

IDOR can appear wherever an application references an object by an identifier or predictable value. Common patterns:

### 3.1 Direct Numeric IDs
- `/api/users/1234`
- `/orders/98765`
- `/invoices?id=1024`
- Sequential, incremental, predictable.

### 3.2 UUIDs / GUIDs
- `/api/files/550e8400-e29b-41d4-a716-446655440000`
- Often considered "unpredictable," but still vulnerable if authorization is missing—an attacker may obtain UUIDs from responses, emails, links, logs, or leaks.

### 3.3 Filenames and Paths
- `/download?file=report_2024.pdf`
- Path traversal combined with IDOR: `../../etc/passwd`
- Attachment URLs, export files, backups.

### 3.4 Account / Username / Email References
- `/profile?user=alice@example.com`
- `/api/messages?to=bob`
- Username-based object references.

### 3.5 Encoded / Hashed / Obfuscated IDs
- Base64 (`dXNlcj0xMjM0`), hex, MD5 hashes, JWT claims, signed URLs.
- Obfuscation is not authorization; test if decoding/replacing works.

### 3.6 Composite Keys
- `tenant_id` + `user_id`, `org_id` + `project_id`.
- Multi-tenant SaaS apps often leak across tenants if `tenant_id` is not validated.

### 3.7 Indirect References
- Order numbers, ticket IDs, tracking numbers, invoice references, booking references.
- Even random-looking references may be leaked or enumerable via other endpoints.

### 3.8 File/Blob Storage References
- S3 object keys, cloud storage URLs, signed URL parameters.
- Test if signed URLs are reusable, shareable, or guessable.

### 3.9 API Resource IDs in JSON Bodies
- `PATCH /api/users/me {"id": 1025, "role": "admin"}`
- Mass assignment can combine with IDOR to modify other objects.

### 3.10 GraphQL Node IDs
- Global object IDs in GraphQL (`node(id: "...")`).
- Base64-encoded `Type:id` format; replacing ID may expose other objects.

---

## 4. IDOR vs Related Vulnerabilities

| Vulnerability | Focus | Example |
| :--- | :--- | :--- |
| **IDOR / BOLA** | Object-level authorization missing | Changing `invoice_id` to access others |
| **BFLA** | Function-level authorization missing | Normal user calling `/admin/deleteUser` |
| **Mass Assignment** | Over-posting fields | Setting `role=admin` in profile update |
| **Path Traversal** | File path manipulation | `../../etc/passwd` |
| **Broken Access Control** | Broad category | Includes IDOR, BFLA, forced browsing |
| **Insecure Deserialization** | Object injection | Not IDOR, but can grant object access |

---

## 5. IDOR Testing Methodology (Beginner to Advanced)

### 5.1 Step 1 - Map Endpoints and Objects
- Identify all endpoints that take an identifier (URL, body, header, cookie, GraphQL).
- List object types: users, orders, invoices, files, messages, comments, tickets, projects, tenants.
- Note which endpoints return object data, modify objects, or delete objects.

### 5.2 Step 2 - Establish Two Test Accounts
- Create User A and User B (same privilege level).
- Perform actions as User A and capture all requests/responses.
- Identify objects owned by User A (IDs, filenames, tokens).

### 5.3 Step 3 - Test Cross-User Access
- Replace User A's object ID with User B's object ID in requests.
- Observe if server returns User B's data or allows modification.
- Test across all HTTP methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.

### 5.4 Step 4 - Test Unauthenticated Access
- Remove session cookies/tokens and replay the request with object ID.
- Check if object is exposed without auth (broken auth + IDOR).

### 5.5 Step 5 - Test Horizontal and Vertical Access
- **Horizontal:** User A accesses User B's objects.
- **Vertical:** Normal user accesses admin objects/endpoints.

### 5.6 Step 6 - Test Enumeration and Predictability
- If IDs are sequential, enumerate nearby IDs.
- Check if UUIDs can be harvested from other responses, emails, or public pages.
- Test if deleted/inactive objects still accessible (soft-delete IDOR).

### 5.7 Step 7 - Test Bypass Techniques (Advanced)
- Change HTTP method (`GET` → `POST`, `PUT` → `PATCH`).
- Add alternate ID parameters (`?id=1&user_id=2`, `?id=1&id=2`).
- Use headers (`X-User-Id`, `X-Tenant-Id`, `X-Original-URL`).
- Use JSON body vs query param vs path param variations.
- Test GraphQL aliases and batching.
- Test encoded/decoded IDs (double encoding, base64, hex).
- Test nested objects: `{"user": {"id": 2}}` in body.

### 5.8 Step 8 - Assess Impact
- What data is exposed? (PII, financial, internal)
- Can attacker modify/delete objects?
- Can attacker escalate privileges or chain with other bugs?
- Is the affected object tenant-scoped or globally scoped?

---

## 6. Contexts Where IDOR Appears

### 6.1 Web Pages & URLs
- Profile pages, order pages, invoice downloads, file viewers.
- Query params, path segments, POST forms.

### 6.2 REST APIs
- `GET /api/v1/users/{id}`
- `PUT /api/v1/orders/{id}`
- `DELETE /api/v1/files/{id}`
- JSON body fields referencing objects.

### 6.3 GraphQL
- Node queries, object IDs, aliases, batching.
- Base64 global IDs often reveal object type + ID.

### 6.4 Mobile APIs
- Often less tested; same endpoints as web but weaker auth checks.
- Object IDs may be leaked in app traffic, logs, or push notifications.

### 6.5 Multi-Tenant SaaS
- `tenant_id` / `org_id` references; cross-tenant access is high impact.
- Test whether tenant context is derived from session or blindly trusted from request.

### 6.6 Cloud & Storage
- S3 object URLs, signed URLs, blob storage paths.
- Test if signed URLs can be shared, reused, or modified.

### 6.7 WebSockets & Real-Time
- Object IDs in socket messages; room IDs, user IDs.
- Check if server validates subscription/message object ownership.

### 6.8 File Uploads & Downloads
- Attachment download endpoints, export files, backup files.
- Filename or path references may allow IDOR + path traversal.

---

## 7. Bypass & Evasion Techniques (Advanced)

### 7.1 Parameter Manipulation
- Duplicate parameters: `?id=1&id=2` (server may use first/last).
- Parameter pollution: `?id=1&id[]=2`.
- Alternate param names: `user_id`, `uid`, `account`, `owner`.
- Nested JSON objects: `{"id": {"$ne": null}}` (NoSQL-style).

### 7.2 Method & Endpoint Variation
- Change HTTP method to bypass front-end restrictions.
- Append path suffixes: `/api/users/123/`, `/api/users/123.json`, `/api/users/123/..;/`.
- Use alternate endpoints: `/api/v2/users/123`, `/users/123`.

### 7.3 Header Trust Abuse
- `X-User-Id`, `X-Account-Id`, `X-Tenant-Id`, `X-Forwarded-User`.
- If backend trusts these headers, IDOR can be triggered by header manipulation.

### 7.4 Encoding & Obfuscation
- Base64 decode/re-encode, URL double-encoding, hex.
- UUID case variations, leading zeros (`000123`), whitespace.

### 7.5 GraphQL-Specific
- Aliases to query multiple objects in one request.
- Batching to brute-force IDs.
- Introspection to discover object types and fields.
- Node interface `node(id: "...")` with base64 `Type:id`.

### 7.6 Authentication & Session Confusion
- Replay with expired tokens (some apps still honor).
- Replay with token from a different tenant/user.
- Session fixation + IDOR chaining.

### 7.7 Business Logic Chaining
- Change object ID during multi-step flows (e.g., checkout, password reset).
- Race conditions in ownership checks (TOCTOU).

---

## 8. Common IDOR Patterns in Modern Apps

- `GET /api/users/{id}/profile`
- `GET /api/orders/{order_id}`
- `GET /api/invoices/{invoice_id}/download`
- `POST /api/messages/send {"to_user_id": ...}`
- `PATCH /api/settings {"user_id": ...}`
- `DELETE /api/comments/{comment_id}`
- `GET /api/attachments/{attachment_id}`
- `POST /api/export {"project_id": ...}`
- GraphQL `node(id: "VXNlcjoxMjM0")`
- S3 signed URL with object key

**Pentester Note:** Every object reference is a potential IDOR candidate. Focus on endpoints that return or modify user-specific data.

---

## 9. IDOR Impact Assessment

- **Confidentiality:** Exposure of PII, financial data, health records, internal documents.
- **Integrity:** Unauthorized modification/deletion of objects.
- **Availability:** Deletion of critical objects; DoS via mass deletion (authorized testing only).
- **Account takeover:** Accessing another user's profile or password reset token.
- **Tenant isolation breach:** Cross-tenant data access in SaaS.
- **Compliance impact:** GDPR, HIPAA, PCI-DSS violations.

---

## 10. False Positives & Verification

- **Authorization present but not obvious:** Some apps enforce auth via middleware or ownership checks not visible in response.
- **UUID unpredictability:** UUIDs may be hard to enumerate, but if leaked elsewhere, still vulnerable.
- **Rate limiting / WAF blocking:** May mask vulnerability; test carefully.
- **Read-only vs write:** A read IDOR is still a finding; write IDOR is higher impact.
- **Cross-check with two accounts:** Always verify with User A/B to avoid false claims.
- **Document exact requests/responses** for reproducibility.

---

## 11. Defense & Mitigation (For Reporting/Remediation)

- **Server-side authorization checks:** Verify ownership on every object access, not just UI.
- **Use session-derived identity:** Never trust client-supplied user/tenant IDs.
- **Access control middleware:** Centralize authorization policies; test with unit tests.
- **UUIDs are not authorization:** Random IDs reduce enumeration but do not replace checks.
- **Least privilege:** Users should only access objects they own or are explicitly granted.
- **Audit logging:** Log object access for detection and forensics.
- **Automated tests:** Include IDOR tests in CI/CD for critical endpoints.
- **Rate limiting:** Reduces enumeration risk but does not fix root cause.

---

## 12. IDOR Testing Checklist (For Web Pentesters)

- [ ] Scope and permitted testing confirmed.
- [ ] Endpoint inventory created with object references identified.
- [ ] Two test accounts (User A / User B) created.
- [ ] All HTTP methods tested for cross-user access.
- [ ] Unauthenticated access tested.
- [ ] Horizontal and vertical access tested.
- [ ] Enumeration and predictability assessed (sequential IDs, UUID leaks).
- [ ] Alternate parameters, headers, and body fields tested.
- [ ] GraphQL/API-specific IDOR tested where applicable.
- [ ] Multi-tenant boundaries tested.
- [ ] Cloud/storage references tested.
- [ ] Bypass techniques attempted (method change, encoding, pollution).
- [ ] Impact assessed and documented.
- [ ] False positives filtered and confidence assigned.
- [ ] Findings documented with request/response evidence and remediation.

---

## 13. Tools & Practice Labs

| Category | Tools / Resources |
| :--- | :--- |
| Intercept/Proxy | Burp Suite (Repeater, Intruder, Autorize), OWASP ZAP |
| Authorization testing | Burp Autorize extension, Authz, AuthMatrix |
| GraphQL | GraphQL Voyager, InQL, GraphQL Raider |
| Automation | Custom scripts, `ffuf` for ID enumeration (rate-limited) |
| Payload lists | SecLists, PayloadsAllTheThings |
| Labs | PortSwigger Web Security Academy (Access Control labs), PentesterLab, HackTheBox, TryHackMe, OWASP Juice Shop |

### Tool Usage Breakdown

- **Burp Autorize:** Replays requests with different user sessions to detect authorization flaws automatically.
- **Burp Intruder:** Enumerates numeric IDs or fuzzes object references.
- **GraphQL tools:** Discover object types, aliases, and node IDs.
- **Custom scripts:** Compare responses across users and flag differences.

---

## 14. Final Note

IDOR is not about guessing IDs—it is about broken object-level authorization. If the server does not verify that the authenticated user owns or is permitted to access the requested object, every object reference becomes a potential vulnerability. Test with two accounts, map every object reference, and validate ownership checks on the server side.
