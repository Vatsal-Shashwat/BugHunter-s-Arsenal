# Service Enumeration: Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document Service Enumeration ko beginner level se lekar advanced cybersecurity aur web pentesting level tak cover karta hai. Har concept, banner grabbing, protocol-specific enumeration, authentication checks, misconfiguration discovery, Nmap NSE, false-positive handling, aur reporting workflow isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What is Service Enumeration? (Beginner)

**Service Enumeration** is the process of identifying, probing, and extracting detailed information from services running on open ports of a target host.

While port scanning tells you *which ports are open*, service enumeration tells you:
- *What service* is running (e.g., Apache 2.4.49, OpenSSH 8.2p1, Redis 6.0.9)
- *What version* is installed
- *What configuration* is exposed
- *What authentication mechanisms* are in place
- *What data or functionality* the service exposes

**Why it matters in Cybersecurity & Pentesting:**
- Version information maps directly to CVEs and known exploits.
- Misconfigurations (anonymous login, default credentials, open relays) are discovered here.
- Enumeration reveals hidden functionality (admin panels, shares, debug endpoints).
- It bridges the gap between "port is open" and "here is a testable vulnerability."
- Accurate enumeration reduces false positives and focuses exploitation efforts.

**Hinglish:** Port scan batata hai ki darwaza khula hai; service enumeration batata hai ki andar kaun hai, kaunsa version hai, aur kya kamzoriyan hain.

---

## 2. Service Enumeration vs Port Scanning

| Aspect | Port Scanning | Service Enumeration |
| :--- | :--- | :--- |
| Goal | Identify open/closed/filtered ports | Identify service, version, config, exposed data |
| Output | Port states | Service banners, versions, shares, users, configs |
| Tools | `nmap -sS`, `masscan` | `nmap -sV -sC`, `nc`, `curl`, protocol clients |
| Risk | Low to moderate | Moderate to high (application logs, auth attempts) |
| Depth | Surface-level | Deep, protocol-specific |

**Note:** Enumeration is more intrusive than scanning; always ensure authorization and respect rate limits.

---

## 3. Scope & Authorization

Before enumeration:
- Confirm the target IPs/ports/services are explicitly in scope.
- Understand prohibited actions (brute-force, DoS, intrusive scripts).
- Respect rate limits and request restrictions.
- Check whether authentication attempts or data access are permitted.
- Never assume ownership based on IP or banner alone.

**Rule:** Discovering a service does not authorize exploiting it. Validate against program policy.

---

## 4. Service Enumeration Workflow

```text
        SCOPE & POLICY REVIEW
                  |
                  v
     OPEN PORT & SERVICE IDENTIFICATION
                  |
                  v
       BANNER GRABBING (ACTIVE/PASSIVE)
                  |
                  v
     VERSION & TECHNOLOGY FINGERPRINTING
                  |
                  v
    PROTOCOL-SPECIFIC ENUMERATION
                  |
                  v
   AUTH MECHANISM & MISCONFIG CHECKS
                  |
                  v
     DEFAULT CREDENTIALS / ANONYMOUS ACCESS
                  |
                  v
    CVE MAPPING & VULNERABILITY TRIAGE
                  |
                  v
   FALSE POSITIVE VALIDATION & SCOPE CHECK
                  |
                  v
    SERVICE INVENTORY & HANDOFF
```

### Phase Breakdown

- **Phase 1 - Scope & Policy Review:** Confirm in-scope IPs, ports, permitted actions, rate limits.
- **Phase 2 - Open Port & Service ID:** Use scan results to list open ports and initial service guesses.
- **Phase 3 - Banner Grabbing:** Actively/passively grab banners and headers.
- **Phase 4 - Version Fingerprinting:** Identify exact service versions and technologies.
- **Phase 5 - Protocol-Specific Enumeration:** Deep-dive into HTTP, DNS, SMB, SSH, SMTP, SNMP, databases, etc.
- **Phase 6 - Auth & Misconfig Checks:** Identify auth mechanisms, default configs, anonymous access.
- **Phase 7 - Default Credentials / Anonymous Access:** Test only within scope; document results safely.
- **Phase 8 - CVE Mapping:** Match versions to known vulnerabilities for further testing.
- **Phase 9 - False Positive Validation:** Confirm findings with multiple probes and scope checks.
- **Phase 10 - Service Inventory & Handoff:** Document findings and prepare next-phase plan.

---

## 5. Banner Grabbing (Active & Passive)

### 5.1 Active Banner Grabbing
- Connect directly to service and read its banner.
- Tools: `nc`, `telnet`, `curl`, `openssl s_client`.
- Works well for SSH, SMTP, FTP, POP3, IMAP.

```bash
nc -nv target.com 22
nc -nv target.com 25
curl -sI http://target.com
```

### 5.2 Passive Banner Grabbing
- Inspect responses from normal requests or third-party indexes (Shodan, Censys).
- HTTP headers, TLS certificates, error pages.

### 5.3 Banner Spoofing & Honeypots
- Banners can be faked; cross-validate with multiple probes and behavior.
- WAFs may return generic headers.

---

## 6. Version & Technology Fingerprinting

### 6.1 Nmap Service/Version Detection
- `nmap -sV` probes services to identify version.
- `--version-intensity 0–9` controls aggressiveness.

```bash
nmap -sV -p 22,80,443 target.com
nmap -sV --version-intensity 5 -p- target.com
```

### 6.2 HTTP Fingerprinting
- Headers (`Server`, `X-Powered-By`), cookies, error pages, JS bundles.
- Tools: `whatweb`, `Wappalyzer`, `curl -sI`, `httpx -tech-detect`.

### 6.3 TLS Fingerprinting
- Certificate SANs, issuer, expiry, protocol versions, cipher suites.
- Tools: `openssl s_client`, `testssl.sh`, `sslscan`.

### 6.4 Favicon & Visual Fingerprinting
- MD5 of favicon matched against Shodan/Fofa databases.
- Screenshots for quick triage.

---

## 7. Protocol-Specific Enumeration (Deep Dive)

### 7.1 HTTP/HTTPS (80, 443, 8080, 8443)
- Headers, titles, robots.txt, sitemap.xml, security.txt.
- Directory and endpoint discovery within rate limits.
- TLS configuration, HTTP methods, CORS, security headers.
- JS bundles and source maps for endpoints/secrets.

```bash
curl -sI https://target.com
httpx -u https://target.com -status-code -title -tech-detect -tls-grab
whatweb https://target.com
```

### 7.2 SSH (22/tcp)
- Banner grab, supported auth methods, version info.
- Check weak configs (password auth enabled, old versions).

```bash
nc -nv target.com 22
ssh -v target.com
```

### 7.3 FTP (21/tcp)
- Banner, anonymous login check (authorized only), FTP bounce.
- Tools: `ftp`, `nmap --script ftp-anon`.

### 7.4 SMTP (25, 465, 587)
- Banner, VRFY/EXPN user enumeration, open relay checks (authorized only).
- NSE: `smtp-enum-users`, `smtp-open-relay`.

### 7.5 DNS (53/tcp/udp)
- Zone transfer (`AXFR`), recursion check, `version.bind`.
- Tools: `dig`, `dnsrecon`, `dnsenum`.

### 7.6 SMB (445/tcp)
- Share enumeration, null sessions, OS discovery.
- NSE: `smb-enum-shares`, `smb-os-discovery`, `smb-security-mode`.

### 7.7 SNMP (161/udp)
- Default community strings (`public`, `private`), system info.
- Tools: `snmpwalk`, `onesixtyone`, `nmap --script snmp-*`.

### 7.8 LDAP (389/636)
- Anonymous bind, base DN discovery, user enumeration.
- Tools: `ldapsearch`, NSE `ldap-search`.

### 7.9 Databases (3306, 5432, 1433, 1521, 27017, 6379, 9200)
- Banner/version, auth requirements, exposed data (within scope).
- Redis: `INFO`, `CONFIG GET` if unauthenticated (authorized only).
- Elasticsearch: indices, cluster info.
- MongoDB: unauthenticated access check.

### 7.10 Container & Orchestration (2375, 2376, 6443, 10250, 2379)
- Docker API: unauthenticated access = container creation/RCE (authorized only).
- Kubernetes API/Kubelet: version, auth, exposed endpoints.
- etcd: cluster data exposure.

### 7.11 Remote Access (3389, 5900, 5985/5986)
- RDP, VNC, WinRM banner/version and auth requirements.

### 7.12 Mail Clients (110, 143, 993, 995)
- Banner, auth mechanisms, TLS support.

---

## 8. Nmap Scripting Engine (NSE)

### 8.1 NSE Categories
- `default`, `safe`, `discovery`, `auth`, `vuln`, `intrusive`.

### 8.2 Safe & Discovery Scripts
- `http-title`, `http-headers`, `ssl-enum-ciphers`, `smb-os-discovery`, `dns-zone-transfer`.

```bash
nmap -sV -sC target.com
nmap --script http-title,http-headers -p 80,443 target.com
nmap --script ssl-enum-ciphers -p 443 target.com
```

### 8.3 Auth & Vuln Scripts (Authorized Only)
- `smb-enum-shares`, `ftp-anon`, `smtp-enum-users`, `vuln` category.
- Use only with explicit permission; may be noisy or intrusive.

---

## 9. Authentication & Misconfiguration Checks

### 9.1 Authentication Mechanisms
- Basic, Digest, Bearer/JWT, API keys, session cookies.
- Identify auth type from headers/responses.

### 9.2 Anonymous Access
- FTP anonymous login, Redis/Mongo/Elasticsearch unauthenticated, LDAP anonymous bind.
- Test only within scope.

### 9.3 Default Credentials
- Common defaults for admin panels, databases, management interfaces.
- Test sparingly and responsibly; avoid account lockout.

### 9.4 TLS & Protocol Misconfigurations
- Weak TLS versions/ciphers, expired certs, missing HSTS.
- Plaintext services (Telnet, FTP) exposed.

---

## 10. CVE Mapping & Vulnerability Triage

- Map identified versions to CVEs (NVD, Exploit-DB, vendor advisories).
- Prioritize by exposure, exploitability, and scope relevance.
- Validate findings with safe probes before reporting.
- Avoid running exploit scripts without explicit authorization.

---

## 11. False Positives & Validation

- **Banner spoofing:** Cross-validate with multiple probes.
- **Honeypots:** Suspiciously open services or fake banners.
- **CDN/proxy edge:** Port scans may hit edge, not origin.
- **open|filtered UDP:** Confirm with service-specific probes.
- **Default pages:** Distinguish live service from unconfigured default page.

---

## 12. Organizing Findings & Service Inventory

### 12.1 Service Inventory Fields
- Host / IP
- Port / protocol
- Service name / version
- Banner / TLS info
- Auth mechanism / misconfig notes
- Technology stack
- Scope status
- Source of discovery
- Confidence level
- Notes (default creds, CVEs, exposed data)

### 12.2 Service Inventory Template

| Host | IP | Port | Protocol | Service | Version/Banner | Auth/Config | Scope | Confidence | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `target.com` | `1.2.3.4` | 443 | TCP | HTTPS | nginx 1.18 | TLS 1.2 | In-scope | Confirmed | CSP missing |
| `db.target.com` | `5.6.7.8` | 3306 | TCP | MySQL | 5.7.30 | Auth required | In-scope | Confirmed | Exposed DB port |
| `target.com` | `1.2.3.4` | 6379 | TCP | Redis | 6.0.9 | No auth | Unknown | Likely | Check scope before testing |

### 12.3 Documentation Practices
- Record exact commands, timestamps, raw outputs.
- Deduplicate across tools.
- Tag by severity/risk relevance.
- Maintain unknowns and follow-ups.

### 12.4 Data Hygiene & Ethics
- Do not store credentials or sensitive data accidentally discovered.
- Redact secrets in reports.
- Follow responsible disclosure and scope rules.
- Securely delete enumeration data after engagement if required.

---

## 13. Automation & Tooling Reference

| Category | Tools |
| :--- | :--- |
| Service detection | `nmap -sV`, `nc`, `curl`, `openssl` |
| NSE scripts | `nmap --script` |
| Web fingerprinting | `whatweb`, `httpx`, `Wappalyzer`, `curl` |
| TLS inspection | `openssl s_client`, `testssl.sh`, `sslscan` |
| DNS enumeration | `dig`, `dnsrecon`, `dnsenum` |
| SMB enumeration | `smbclient`, `enum4linux`, NSE |
| SNMP enumeration | `snmpwalk`, `onesixtyone` |
| LDAP enumeration | `ldapsearch` |
| Database clients | `mysql`, `psql`, `redis-cli`, `mongo` |
| Vuln scanning | `nuclei`, `nikto` (authorized only) |
| Note-taking | Obsidian, Notion, Markdown tables |

### Tool Usage Breakdown

- **`nmap -sV` / NSE:** Core service detection and safe enumeration scripts.
- **`nc` / `curl` / `openssl`:** Manual banner grabbing and protocol interaction.
- **`whatweb` / `httpx`:** Web technology fingerprinting.
- **`testssl.sh` / `sslscan`:** TLS configuration inspection.
- **`smbclient` / `enum4linux`:** SMB share and user enumeration.
- **`snmpwalk` / `onesixtyone`:** SNMP community string and system info enumeration.
- **`ldapsearch`:** LDAP anonymous bind and directory enumeration.
- **`nuclei` / `nikto`:** Known-issue scanning (authorized only).

---

## 14. Common Pitfalls & False Positives

- Trusting banners blindly (spoofing/honeypots).
- Treating `open|filtered` as open.
- Running intrusive NSE `vuln` scripts without permission.
- Triggering account lockouts with default cred tests.
- Ignoring rate limits and causing service disruption.
- Not validating findings across multiple probes.
- Storing sensitive data discovered during enumeration.
- Not recording commands/timestamps for reproducibility.

---

## 15. Service Enumeration Checklist (For Web Pentesters)

- [ ] Scope and permitted actions confirmed.
- [ ] Open ports and initial service IDs loaded.
- [ ] Banner grabbing completed for key services.
- [ ] Version/technology fingerprinting completed.
- [ ] Web services probed (headers, TLS, robots, sitemap).
- [ ] Protocol-specific enumeration completed (SSH, FTP, SMTP, DNS, SMB, SNMP, LDAP, DBs).
- [ ] Auth mechanisms and anonymous access checked (within scope).
- [ ] Default credentials/misconfigs tested responsibly.
- [ ] NSE safe scripts run where appropriate.
- [ ] CVE mapping and triage completed.
- [ ] False positives validated and scope checked.
- [ ] Service inventory documented with source and confidence.
- [ ] Next-phase plan and handoff notes prepared.

---

## 16. Service Enumeration-to-Testing Handoff

Good service enumeration directly feeds the next phase of testing:

- **Web services:** Endpoint discovery, auth testing, tech-specific CVEs.
- **Database services:** Default creds, unauthenticated access (within scope).
- **Management interfaces:** Auth bypass, exposed dashboards, default creds.
- **Mail services:** Open relay, user enumeration (authorized only).
- **Container/K8s APIs:** Unauthenticated access, misconfigurations.

### Handoff Breakdown

- **Hypothesis-driven testing:** Each service maps to a test hypothesis (e.g., "Redis on 6379 may be unauthenticated").
- **Prioritization matrix:** Rank by exposure, sensitivity, and known vulnerability likelihood.
- **Documentation continuity:** Pass service inventory to exploitation phase.
- **Scope re-check:** Re-verify each service is in scope before active testing.

---

## 17. Final Note

Service enumeration turns a raw port list into a structured map of running services, versions, and configurations. Done carefully and lawfully, it is the bridge between reconnaissance and precise vulnerability testing.
