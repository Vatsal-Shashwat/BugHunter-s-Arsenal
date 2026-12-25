# DNS Basics: Beginner to Elite Level (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document DNS (Domain Name System) ko beginner level se lekar elite cybersecurity aur web pentesting level tak cover karta hai. Har concept ka brief explanation, resolution flow, record types, aur attack vectors isi Markdown file ke andar diya gaya hai.

---

## 1. What is DNS? (Beginner)

**DNS (Domain Name System)** is a hierarchical, decentralized naming system that translates human-readable domain names (e.g., `example.com`) into machine-readable IP addresses (e.g., `93.184.216.34`).

**Why it matters in Cybersecurity & Pentesting:**
* Every web request starts with DNS resolution.
* Reconnaissance starts with DNS enumeration (subdomains, IPs, mail servers).
* Misconfigurations lead to subdomain takeover, cache poisoning, and data leaks.
* DNS is often allowed through firewalls, making it a covert channel (DNS tunneling).

---

## 2. DNS Architecture & Hierarchy

DNS is organized as an inverted tree.

### Hierarchy Levels
* **Root (`.`):** Top of the tree. 13 root server clusters worldwide.
* **TLD (Top-Level Domain):** `.com`, `.org`, `.in`, `.gov`, `.edu`.
* **Second-Level Domain:** `example` in `example.com`.
* **Subdomains:** `api.example.com`, `admin.example.com`.
* **FQDN (Fully Qualified Domain Name):** Complete name ending with a dot, e.g., `api.example.com.`

### Key Server Roles
* **Recursive Resolver:** Does the legwork for the client (ISP resolver, `8.8.8.8`, `1.1.1.1`).
* **Root Nameserver:** Points to TLD nameservers.
* **TLD Nameserver:** Points to authoritative nameservers for the domain.
* **Authoritative Nameserver:** Holds the actual DNS records for the domain.
* **Forwarder:** Forwards queries to another resolver.

**Pentester Note:** Recursive resolvers can be open (Open Resolver) — abused for DNS amplification DDoS.

---

## 3. DNS Resolution Flow (Step-by-Step)

1. **Local Cache Check:** Browser cache, OS cache (`ipconfig /displaydns`, `systemd-resolve --statistics`), router cache.
2. **Recursive Resolver Query:** Client asks resolver for `api.example.com`.
3. **Root Query:** Resolver asks a root server; root replies with `.com` TLD server.
4. **TLD Query:** Resolver asks `.com` TLD; TLD replies with authoritative NS for `example.com`.
5. **Authoritative Query:** Resolver asks authoritative NS; gets the `A`/`AAAA` record.
6. **Response & Caching:** Resolver returns IP to client and caches it based on TTL.

### Query Types
* **Recursive Query:** Resolver must return final answer or error.
* **Iterative Query:** Resolver receives referral to next server.
* **Non-Recursive Query:** Answer already cached or resolver refuses recursion.

---

## 4. DNS Record Types (Beginner to Advanced)

| Record | Purpose | Pentester Note |
| :--- | :--- | :--- |
| **A** | Maps name to IPv4 address | Primary recon target; enumerate IPs. |
| **AAAA** | Maps name to IPv6 address | Often forgotten; IPv6 bypasses possible. |
| **CNAME** | Alias to another domain | Dangling CNAME = Subdomain Takeover. |
| **MX** | Mail server for domain | SMTP recon, email spoofing checks (SPF/DMARC). |
| **NS** | Authoritative nameservers | Zone transfer attempts; NS takeover. |
| **TXT** | Arbitrary text | SPF, DKIM, DMARC, verification tokens, leaks. |
| **SOA** | Zone metadata (serial, refresh, contact) | Info disclosure (admin email, serial). |
| **PTR** | Reverse DNS (IP to name) | Identify hosting providers, internal naming. |
| **SRV** | Service location (host + port) | Discover hidden services (LDAP, SIP, Kerberos). |
| **CAA** | Certificate Authority Authorization | Misconfig allows rogue cert issuance. |
| **NAPTR** | Regex-based name authority | SIP/ENUM, sometimes legacy service discovery. |
| **DS / DNSKEY / RRSIG** | DNSSEC records | Validate DNSSEC; misconfig = spoofing risk. |
| **HTTPS / SVCB** | Modern service binding (ALPN, ports) | New attack surface; parse differentials. |
| **WILDCARD (`*`)** | Matches any subdomain | Wildcard detection during enum is critical. |

**Pentester Note:** Always check `TXT` records for leaked internal info (e.g., Google verification, Atlassian, SPF includes) and `CAA` for weak issuer policies.

---

## 5. DNS Ports & Transport

* **UDP/53:** Standard queries (fast, no handshake).
* **TCP/53:** Large responses, zone transfers (`AXFR`), DNSSEC.
* **TCP/853 (DoT):** DNS over TLS.
* **TCP/443 / UDP/443 (DoH / DoQ):** DNS over HTTPS / QUIC — encrypted, hard to inspect.

**Pentester Note:** Firewalls often allow UDP/53 outbound. This makes **DNS Tunneling** (data exfil via TXT/subdomain queries) a common bypass.

---

## 6. DNS Enumeration & Reconnaissance (Core Pentesting)

### 6.1 Passive Recon
* **Certificate Transparency Logs:** `crt.sh`, `censys.io` — discover subdomains from issued certs.
* **OSINT & Search Engines:** `site:example.com`, Shodan, SecurityTrails.
* **Public Datasets:** Rapid7 Open Data, Project Sonar.

### 6.2 Active Recon
* **Brute Force:** `dnsenum`, `dnsrecon`, `amass`, `subfinder`, `ffuf` with wordlists.
* **Zone Transfer (AXFR):** If NS allows `AXFR` from any host, entire zone leaks.
  * Command: `dig axfr @ns1.example.com example.com`
* **Reverse DNS Sweeps:** PTR lookups over IP ranges.
* **SRV Record Discovery:** `_ldap._tcp.example.com`, `_kerberos._tcp`.
* **Wildcard Detection:** Resolve random nonexistent subdomain; if it resolves, wildcard is present (requires filtering).

**Pentester Note:** Always compare results from multiple sources. Passive + active + CT logs give maximum coverage without early detection.

---

## 7. DNS Security Vulnerabilities & Attack Vectors (Elite Level)

### 7.1 Subdomain Takeover
* **Mechanism:** A `CNAME` points to a third-party service (e.g., `herokuapp.com`, `github.io`, `azurewebsites.net`) that is no longer claimed.
* **Exploitation:** Attacker registers the unclaimed service and serves content under the victim domain.
* **Detection:** Dangling CNAME + `NXDOMAIN` / service-specific error page.
* **Tools:** `subjack`, `nuclei` takeover templates, `dnsx`, manual fingerprinting.

### 7.2 DNS Cache Poisoning / Spoofing
* **Mechanism:** Inject forged responses into resolver cache using predictable TXIDs, birthday attacks, or Kaminsky-style attacks.
* **Mitigation:** DNSSEC, random source ports, 0x20 encoding, bailiwick checking.
* **Testing:** Check resolver behavior for source port randomization and transaction ID entropy.

### 7.3 DNS Rebinding
* **Mechanism:** Attacker domain initially resolves to attacker IP, then re-resolves to `127.0.0.1` or internal IP, bypassing Same-Origin Policy for internal service access.
* **Mitigation:** DNS pinning, `Host` header validation, browser protections.

### 7.4 DNS Tunneling & Exfiltration
* **Mechanism:** Encode data in subdomain labels or TXT queries/responses to bypass egress filtering.
* **Tools:** `iodine`, `dnscat2`, `dns2tcp`.
* **Detection:** High volume of unique subdomains, long labels, high entropy.

### 7.5 DNS Amplification DDoS
* **Mechanism:** Spoof victim IP, send small queries to open resolvers requesting large `ANY` responses.
* **Mitigation:** Disable open recursion, rate limit, response rate limiting (RRL).

### 7.6 NS Takeover / Dangling NS
* **Mechanism:** Domain's NS records point to expired/decommissioned nameservers that an attacker can claim.
* **Impact:** Full DNS control of the domain.

### 7.7 Zone Transfer Misconfiguration (AXFR/IXFR)
* **Mechanism:** Authoritative server allows zone transfer to arbitrary IPs.
* **Impact:** Complete record dump (subdomains, internal IPs, TXT secrets).
* **Testing:** `dig AXFR`, `host -l`.

### 7.8 DNSSEC Misconfigurations
* **Issues:** Missing `RRSIG`, expired signatures, `NSEC` zone walking (reveals all names), weak algorithms.
* **Testing:** `dig +dnssec`, `dnsviz.net`, `delv`.

### 7.9 Email / DNS Spoofing (SPF, DKIM, DMARC)
* **SPF:** Missing or overly permissive (`~all`, `+all`) allows spoofing.
* **DKIM:** Weak/absent signatures.
* **DMARC:** `p=none` means no enforcement.
* **Testing:** `dig TXT example.com`, `dmarc` record `_dmarc.example.com`, use `mailspoof` tools.

### 7.10 Wildcard & Shadow IT
* Wildcard DNS can mask subdomain existence during brute force.
* Shadow IT subdomains (dev, staging) often have weaker security.

---

## 8. DNSSEC (Brief but Elite)

* **Purpose:** Cryptographic integrity and authenticity of DNS responses.
* **Chain of Trust:** Root `DS` → TLD `DS` → Domain `DNSKEY` → `RRSIG`.
* **Records:** `DNSKEY`, `DS`, `RRSIG`, `NSEC`/`NSEC3`.
* **NSEC Zone Walking:** Enumerates all names in a zone if NSEC is used without NSEC3.
* **Pentester Note:** Even with DNSSEC, misconfigurations (expired sigs, weak keys) can be exploited or cause DoS.

---

## 9. DNS in Web Architecture & Cloud

* **CDN & Load Balancers:** CNAME to CDN edges; check for origin IP leaks via historical DNS (`SecurityTrails`, `ViewDNS`).
* **Cloud Providers:** Internal DNS zones (e.g., `*.compute.internal`, `*.azurewebsites.net`) may expose internal services.
* **Kubernetes:** `*.svc.cluster.local` — internal service discovery; test from SSRF.
* **Split-Horizon DNS:** Internal vs external views; external recon may miss internal names.

---

## 10. DNS Recon Checklist (For Pentesters)

- [ ] Enumerate subdomains (passive: CT logs, OSINT; active: brute force, DNSDumpster, amass).
- [ ] Check for wildcard DNS and filter results.
- [ ] Attempt AXFR/IXFR zone transfer on all NS.
- [ ] Enumerate `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SOA`, `SRV`, `CAA`.
- [ ] Check for dangling CNAMEs and subdomain takeover.
- [ ] Check SPF/DKIM/DMARC for email spoofing.
- [ ] Check DNSSEC validity and NSEC zone walking.
- [ ] Identify origin IPs behind CDN via historical DNS/PTR.
- [ ] Test open recursion and amplification potential.
- [ ] Look for internal naming leaks in TXT/SOA/PTR.

---

## 11. DNS Tools Reference

| Tool | Purpose |
| :--- | :--- |
| `dig`, `nslookup`, `host` | Manual queries and record inspection. |
| `amass`, `subfinder`, `assetfinder` | Subdomain enumeration. |
| `dnsrecon`, `dnsenum` | Automated DNS recon. |
| `dnsx` | Fast DNS toolkit (resolution, wildcard filtering). |
| `subjack`, `nuclei` | Subdomain takeover detection. |
| `dnsviz` | DNSSEC visualization and validation. |
| `iodine`, `dnscat2` | DNS tunneling (lab/red team). |
| `SecurityTrails`, `crt.sh`, `Shodan` | Passive/OSINT sources. |

---

## 12. Quick Reference: DNS-Driven Vulnerabilities

| Vulnerability | DNS Mechanism | Testing Hint |
| :--- | :--- | :--- |
| **Subdomain Takeover** | Dangling CNAME | Resolve CNAME, check third-party service error. |
| **Cache Poisoning** | Predictable TXID / port | Check resolver entropy, DNSSEC presence. |
| **DNS Rebinding** | TTL=0 + IP switch | Test internal IP access via attacker domain. |
| **Zone Transfer Leak** | AXFR allowed | `dig axfr @ns target.com`. |
| **Email Spoofing** | Weak SPF/DKIM/DMARC | Check TXT and `_dmarc` records. |
| **NSEC Zone Walking** | DNSSEC NSEC | Enumerate names via NSEC chain. |
| **Open Resolver Abuse** | Recursion enabled | Test from external IP for recursion. |
| **Origin IP Leak** | Historical DNS / PTR | Compare CDN IPs with historical A records. |
| **DNS Tunneling** | TXT/subdomain exfil | Monitor high-entropy subdomain queries. |

---

**Final Elite Note:** DNS is the first touchpoint of every web interaction and one of the most overlooked attack surfaces. Recon, takeover, spoofing, and tunneling all start here. Master DNS records, resolution flow, and misconfigurations—because if you control or poison DNS, you control the trust boundary before HTTPS even begins.
