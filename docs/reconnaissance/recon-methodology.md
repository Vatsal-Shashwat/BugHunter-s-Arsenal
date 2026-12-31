# Reconnaissance Methodology

Reconnaissance is the process of collecting and organizing information about a target before conducting security testing.

In web security, it helps researchers understand an application's publicly visible assets, technologies, services, and overall structure.

Good reconnaissance is not about collecting the largest amount of data. It is about collecting relevant information, understanding it, and keeping reliable records.

---

## 1. What Is Reconnaissance?

Reconnaissance is an information-gathering phase of a security assessment.

It helps answer questions such as:

- What assets are included in the authorized scope?
- Which domains and applications belong to the target?
- What technologies are publicly identifiable?
- Which services are intended to be publicly accessible?
- What information is still unknown?
- What should be examined during the next phase?

The findings help researchers plan their assessment instead of testing randomly.

### Why It Matters for Cybersecurity Engineers & Web Pentesters

- **Expands the attack surface map:** Finds forgotten subdomains, staging environments, legacy APIs, and shadow IT.
- **Prevents wasted effort:** Focuses testing on live, relevant, in-scope assets instead of blind fuzzing.
- **Enables targeted testing:** Technology fingerprints dictate which vulnerability classes to prioritize.
- **Improves reporting quality:** Well-structured notes make findings reproducible and easier to triage.
- **Reduces risk of out-of-scope testing:** Clear asset inventory prevents accidental testing of unauthorized systems.

### Beginner vs Advanced Mindset

| Aspect | Beginner Mindset | Advanced / Elite Mindset |
| :--- | :--- | :--- |
| Data collection | Collects everything blindly | Collects relevant, hypothesis-driven data |
| Tool output | Trusts raw output | Cross-validates across multiple sources |
| False positives | Reports everything | Filters wildcard DNS, soft-404s, stale records |
| Testing | Random fuzzing | Maps architecture & trust boundaries first |
| Scope | Often ignores boundaries | Strictly enforces in-scope / out-of-scope |
| Documentation | Scattered notes | Structured, reproducible inventory with timestamps |

---

## 2. Authorization and Scope

Before collecting information, understand exactly what you are allowed to assess.

In bug bounty programs, scope is defined by the program owner.

It may include:

- Specific domains
- Subdomains
- Mobile applications
- APIs
- IP ranges
- Particular environments

Some assets may be explicitly excluded.

### Scope Review

Before beginning:

- Read the program policy.
- Identify all in-scope assets.
- Identify excluded assets.
- Understand permitted testing methods.
- Check restrictions on automated tools.
- Review rate limits and request restrictions.
- Understand reporting requirements.

A domain that appears related to a company is not automatically authorized for testing.

Never assume ownership or permission based only on naming or DNS relationships.

### Scope Validation Breakdown

- **Wildcard rules:** `*.target.com` includes all subdomains, but `target.com` alone usually does not. Always verify exact wording in policy.
- **Third-party hosted assets:** Assets like `target.herokuapp.com` or `target.github.io` may be owned by the company but hosted externally. Check if explicitly listed as in-scope.
- **Excluded domains and subdomains:** If `dev.target.com` is excluded, its subdomains (e.g., `api.dev.target.com`) are typically excluded too unless stated otherwise.
- **Acquisitions and subsidiaries:** A subsidiary domain may look related but is not in scope unless explicitly mentioned in the program policy.
- **Prohibited testing types:** Social engineering, physical testing, and denial-of-service are commonly prohibited even on in-scope assets.
- **Safe harbor and disclosure:** Note whether the program offers legal safe harbor for good-faith testing and what the disclosure timeline is.
- **Policy versioning:** Record the program URL, policy version, and the date you reviewed it in case rules change during testing.

### Legal and Ethical Boundaries Breakdown

- **Authorization:** Only test assets explicitly permitted by written policy or contract. Verbal or assumed permission is not valid.
- **Data handling:** Do not exfiltrate, store, or share real user data encountered during recon. If sensitive data is accidentally exposed, report it without downloading or distributing it.
- **Rate limits:** Respect declared rate limits to avoid accidental denial of service. Automated tools can easily overwhelm small services.
- **Disclosure:** Follow responsible disclosure timelines and reporting channels defined by the program.
- **Out-of-scope discoveries:** If an out-of-scope asset is accidentally touched or discovered, document it and report it without further probing.

### Scope Validation Checklist

- [ ] Confirm exact domain wildcard rules (`*.target.com` vs `target.com` only).
- [ ] Check whether third-party hosted assets are in scope.
- [ ] Verify if subdomains of excluded domains are also excluded.
- [ ] Check if acquisitions/subsidiaries are in scope or out of scope.
- [ ] Confirm whether social engineering, DoS, or physical testing is prohibited.
- [ ] Note disclosure policy and safe harbor clauses.
- [ ] Record program URL, policy version, and date of review.

---

## 3. Types of Reconnaissance

Reconnaissance is commonly divided into two categories.

### Passive Reconnaissance

Passive reconnaissance uses information that is already publicly available without directly probing the target's systems.

Examples of information sources:

- Official websites
- Public documentation
- Certificate transparency information
- Public DNS information
- Search engine indexes
- Public code repositories
- Official technology documentation
- Job postings and press releases
- Social media and professional networks
- Historical DNS and WHOIS records
- Public cloud storage indexes
- Breach and leak datasets (authorized/ethical use only)

Advantages:

- Generally produces less direct interaction with target infrastructure.
- Helps build an initial understanding.
- Can identify useful leads before active testing.

Limitations:

- Information may be outdated.
- Public records may be incomplete.
- A discovered asset is not automatically in scope.

### Active Reconnaissance

Active reconnaissance involves directly interacting with systems to collect information.

Examples include:

- Reviewing publicly accessible web pages.
- Inspecting HTTP responses.
- Checking permitted DNS information.
- Identifying publicly exposed services within authorized scope.
- Technology fingerprinting via response headers and behavior.
- Directory and endpoint discovery (within rate limits).
- TLS certificate inspection.

Active reconnaissance must follow the target's rules and testing restrictions.

Do not perform intrusive or disruptive checks without explicit authorization.

### Semi-Passive / Hybrid Reconnaissance

Semi-passive reconnaissance sits between passive and active methods.

- Queries public DNS resolvers for target records without touching target infrastructure directly.
- Uses third-party scanning services (e.g., Shodan, Censys) that already indexed the target.
- Uses certificate transparency logs combined with active DNS resolution.
- Useful middle ground when direct probing is restricted or noisy.

### Passive vs Semi-Passive vs Active Breakdown

| Aspect | Passive | Semi-Passive | Active |
| :--- | :--- | :--- | :--- |
| Direct interaction with target | None | Indirect / third-party indexed | Direct |
| Detection risk | Very low | Low | Moderate to High |
| Data freshness | May be stale | Moderate | Real-time |
| Scope risk | Low | Low to Moderate | Must be strictly in-scope |
| Typical tools | `crt.sh`, Shodan, Wayback, GitHub | Public resolvers, Censys | `httpx`, `nmap`, `ffuf`, `nuclei` |
| Target logs | Not touched | Rarely triggered | Directly logged |

---

## 4. OSINT vs SECMINT (Security Intelligence / Technical Footprinting)

### OSINT Breakdown

**OSINT (Open Source Intelligence)** is the collection and analysis of information from publicly available sources. In web security, it focuses on the organization, people, brands, infrastructure clues, and historical data.

- **Search Engines & Dorks:** Google, Bing, DuckDuckGo using operators like `site:`, `inurl:`, `filetype:`, `intitle:`, `cache:`.
- **Code Repositories:** GitHub, GitLab, Bitbucket for leaked secrets, internal URLs, config files, CI/CD configs, and commit history.
- **Social & Professional Networks:** LinkedIn, Twitter/X, company blogs, employee posts for tech stack hints and organizational structure.
- **Job Postings:** Reveal technologies in use (e.g., "AWS, Kubernetes, Nginx") and internal tooling.
- **Public Documents & Metadata:** PDFs, DOCX, XLSX metadata (author, software, internal paths) and public presentations.
- **Archived Content:** Wayback Machine, archive.today for removed pages, old endpoints, and historical versions.
- **Breach & Leak Data:** Only within legal and ethical boundaries; used to understand credential exposure patterns, not to access accounts.
- **WHOIS & RDAP:** Registrar, registrant org, creation date, nameservers, historical ownership changes.
- **Certificate Transparency Logs:** `crt.sh`, Censys, certspotter for subdomain discovery from issued certificates.
- **DNS History:** SecurityTrails, ViewDNS, PassiveTotal for historical A/NS/MX records and origin IP discovery.

### SECMINT Breakdown

**SECMINT (Security Intelligence / Technical Footprinting)** refers to structured security-relevant intelligence derived from technical data sources: DNS, TLS, HTTP, cloud indexes, network ranges, and vulnerability metadata.

- **DNS Intelligence:** Enumerating all record types, zone transfer checks, wildcard detection, dangling CNAMEs, SPF/DKIM/DMARC posture.
- **TLS/SSL Intelligence:** Certificate SANs, issuer, expiry, weak protocols, historical certificates for hidden hostnames.
- **HTTP Intelligence:** Header analysis, technology fingerprinting, cookie attributes, error pages, JS bundle and source map inspection.
- **Cloud Intelligence:** S3/GCS/Azure Blob naming patterns, public bucket indexes, CDN/WAF detection, origin IP exposure.
- **Network Intelligence:** ASN mapping, IP range ownership, reverse DNS, BGP data, service banners.
- **Vulnerability Intelligence:** CVE mapping from fingerprints, known misconfigurations per technology, default credentials and default pages.
- **Threat Intelligence:** Passive DNS, blocklists, historical compromise data, certificate anomalies.

### OSINT vs SECMINT Comparison Breakdown

| Aspect | OSINT | SECMINT |
| :--- | :--- | :--- |
| Primary focus | People, orgs, brands, documents, public posts | Technical infrastructure: DNS, TLS, HTTP, cloud, network |
| Data sources | Search engines, social media, code repos, archives, WHOIS | DNS resolvers, CT logs, Shodan/Censys, TLS scanners, HTTP probes |
| Output | Organizational context, tech hints, leaked secrets, historical pages | Asset inventory, tech stack, exposed services, misconfiguration leads |
| Scope sensitivity | Mostly passive, low risk | Semi-passive to active depending on source |
| Pentester usage | Guides target understanding & context | Directly feeds vulnerability testing & attack surface mapping |

---

## 5. Reconnaissance Workflow

A structured workflow makes research easier to organize.

```text
       SCOPE REVIEW
             |
             v
    INITIAL INFORMATION
             |
             v
   ASSET IDENTIFICATION
             |
             v
     DNS INFORMATION
             |
             v
   SERVICE INFORMATION
             |
             v
   TECHNOLOGY OVERVIEW
             |
             v
     ORGANIZE FINDINGS
             |
             v
      REVIEW RESULTS
             |
             v
    PLAN NEXT PHASE
```

### Workflow Phase Breakdown

- **Phase 1 - Scope Review:** Parse policy, extract in-scope and out-of-scope rules, and create a scope document with domains, IP ranges, apps, and exclusions.
- **Phase 2 - Initial Information:** Identify the organization's primary domains and brands; gather WHOIS, ASN, and organizational metadata; review official documentation, job posts, and public repos for tech hints.
- **Phase 3 - Asset Identification:** Enumerate subdomains using passive sources and active resolution; discover mobile apps, APIs, and third-party integrations; identify acquisitions and related brand domains.
- **Phase 4 - DNS Information:** Enumerate `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SOA`, `SRV`, `CAA` records; check for wildcard DNS, dangling CNAMEs, and zone transfer misconfigurations; map IP ranges and hosting providers.
- **Phase 5 - Service Information:** Identify live hosts and open ports within scope; detect web servers, TLS configurations, and exposed services; check for non-HTTP services (SSH, FTP, databases) only if in scope.
- **Phase 6 - Technology Overview:** Fingerprint frameworks, CMS, JS libraries, and server versions; inspect response headers, cookies, error pages, and JS bundles; identify WAF/CDN presence and potential origin exposure.
- **Phase 7 - Organize Findings:** Normalize data into a structured inventory; deduplicate results from multiple tools; tag assets by priority and relevance.
- **Phase 8 - Review Results:** Validate findings and remove false positives; confirm scope compliance for all discovered assets; identify gaps and unknowns.
- **Phase 9 - Plan Next Phase:** Prioritize endpoints and technologies for vulnerability testing; define hypotheses based on architecture and tech stack; prepare targeted test cases for the exploitation phase.

---

## 6. Asset Identification & Attack Surface Mapping

### Domain & Subdomain Enumeration Breakdown

- **Passive sources:** Certificate Transparency logs (`crt.sh`), SecurityTrails, VirusTotal, Wayback Machine, Shodan, Censys, FOFA reveal historically known subdomains without touching the target.
- **Active sources:** Brute-force with curated wordlists using `amass`, `subfinder`, `assetfinder`, `dnsx`, and `ffuf` sends DNS queries to discover live subdomains.
- **Permutation and alteration:** Generate mutations of known subdomains (e.g., `dev-api`, `api-staging`, `test-admin`) to catch non-standard naming patterns.
- **Wildcard filtering:** Detect wildcard DNS responses by resolving random nonexistent subdomains; compare baseline IPs and filter false positives.
- **Recursive enumeration:** Feed newly discovered subdomains back into the enumeration loop to discover nested assets.

### IP & Network Range Discovery Breakdown

- **Resolution and ASN mapping:** Resolve in-scope domains to IPs and map them to ASN and organization ownership.
- **Reverse DNS (PTR):** Identify hostnames from IPs to understand naming conventions and hosting providers.
- **BGP data:** Use public BGP data to find related IP ranges owned by the target organization, but only scan explicitly authorized ranges.
- **Hosting provider identification:** Distinguish between self-hosted and cloud-hosted assets to anticipate misconfigurations.

### Mobile & API Assets Breakdown

- **Mobile apps:** Identify official apps on Play Store/App Store; static analysis (authorized only) reveals hardcoded endpoints, API keys, and backend domains.
- **API documentation:** Look for Swagger/OpenAPI specs, GraphQL introspection endpoints, Postman collections, and developer portals.
- **Versioned endpoints:** Discover `/v1/`, `/v2/`, `/beta/` API paths which often have weaker security.

### Third-Party & Shadow IT Breakdown

- **SaaS integrations:** Identify third-party services (payment, auth, analytics) and their callback/webhook patterns.
- **Cloud buckets:** Enumerate S3/GCS/Azure Blob using naming patterns; read-only checks where permitted.
- **Staging/dev/admin hosts:** Identify via naming patterns and CT logs; treat as leads, not automatically in-scope.

---

## 7. DNS Reconnaissance Deep Dive

- Enumerate all common record types: `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SOA`, `SRV`, `CAA`, `PTR`.
- Check for zone transfer (`AXFR`/`IXFR`) on authoritative nameservers.
- Analyze `TXT` records for SPF, DKIM, DMARC, and verification tokens that leak third-party services.
- Check DNSSEC configuration and NSEC zone walking where applicable.
- Detect wildcard DNS and dangling CNAMEs (subdomain takeover candidates).
- Map nameservers and hosting providers for infrastructure understanding.
- Identify historical IPs via passive DNS databases to find origin servers behind CDN.

### DNS Record Breakdown for Recon

- **A / AAAA:** Map hostnames to IPv4/IPv6; check for multiple IPs indicating load balancing or CDN.
- **CNAME:** Alias chains can reveal third-party services (e.g., `target.com.cdn.cloudflare.net`); dangling CNAMEs indicate takeover risk.
- **MX:** Mail servers reveal email infrastructure and potential SPF/DMARC misconfigurations.
- **TXT:** Contains SPF, DKIM, DMARC, domain verification tokens, and sometimes leaked internal info.
- **NS:** Authoritative nameservers; check for zone transfer and NS takeover risks.
- **SOA:** Zone metadata; admin email and serial can leak info.
- **SRV:** Service discovery records (e.g., `_ldap._tcp`, `_kerberos._tcp`) reveal internal services.
- **CAA:** Certificate Authority Authorization; misconfig can allow rogue cert issuance.

### DNS Commands Reference

```bash
# Basic record lookup
dig target.com A
dig target.com AAAA
dig target.com MX
dig target.com TXT
dig target.com NS
dig target.com SOA
dig target.com ANY

# Zone transfer attempt
dig axfr @ns1.target.com target.com

# Wildcard detection
dig random12345.target.com

# DMARC / SPF
dig TXT _dmarc.target.com
dig TXT target.com

# Reverse DNS
dig -x 1.2.3.4
```

---

## 8. Service & Port Discovery

- Resolve live hosts and probe common web ports (80, 443, 8080, 8443, etc.) within scope.
- Use `nmap` with service/version detection only on authorized ranges.
- Inspect TLS certificates for SANs, issuer, and expiry; SANs often reveal additional hostnames.
- Identify exposed management interfaces, health checks, and debug endpoints.
- Record service banners and version strings for later CVE research.
- Respect rate limits and avoid intrusive scans unless explicitly allowed.

### Service Discovery Breakdown

- **HTTP/HTTPS probing:** Use `httpx` to check status codes, titles, TLS info, and technology headers across discovered hosts.
- **Port scanning:** Use `nmap -sV` for version detection only on in-scope IPs; avoid aggressive timing unless authorized.
- **TLS inspection:** Use `openssl s_client` or `testssl.sh` to inspect certificate SANs, protocols, and ciphers.
- **Management interfaces:** Look for `/admin`, `/debug`, `/health`, `/metrics`, `/actuator`, `/swagger-ui` endpoints.

### Service Discovery Commands Reference

```bash
# Probe live hosts
httpx -l hosts.txt -status-code -title -tech-detect -tls-grab

# Port scan (authorized only)
nmap -sV -p 80,443,8080,8443 -iL inscope_ips.txt

# TLS certificate inspection
openssl s_client -connect target.com:443 -servername target.com </dev/null 2>/dev/null | openssl x509 -noout -text

# Check common management paths
ffuf -u https://target.com/FUZZ -w common_admin.txt -mc 200,301,302,401,403
```

---

## 9. Technology Fingerprinting

- **HTTP headers:** `Server`, `X-Powered-By`, `Via`, `X-Cache`, custom headers.
- **Cookies:** Framework-specific cookie names and attributes.
- **Error pages:** Stack traces, default error templates, debug info.
- **JS bundles & source maps:** Endpoints, API keys, library versions, internal hostnames.
- **Favicon hashes:** Match against known framework favicons.
- **Robots.txt, sitemap.xml, security.txt:** Reveal hidden paths, contact info, and policies.
- **WAF/CDN detection:** Response behavior, challenge pages, header anomalies.

### Fingerprinting Breakdown

- **Server headers:** `Server: nginx/1.18.0` or `X-Powered-By: PHP/7.4` directly disclose versions for CVE lookup.
- **Cookie names:** `JSESSIONID` (Java), `PHPSESSID` (PHP), `ASP.NET_SessionId` (ASP.NET), `csrftoken` (Django).
- **Error pages:** Framework-specific default errors (e.g., Django debug page, Laravel Ignition) reveal stack and config.
- **JS bundles:** Source maps (`.map`) can expose original source code, internal endpoints, and secrets.
- **Favicon hash:** Compute MD5 of favicon and match against Shodan/Fofa favicon databases.
- **Robots.txt / sitemap.xml:** May list disallowed admin paths, staging directories, or API endpoints.
- **WAF/CDN detection:** `cf-ray` (Cloudflare), `x-amz-cf-id` (CloudFront), `x-akamai-*`, challenge pages indicate WAF presence.

### Fingerprinting Commands Reference

```bash
# HTTP headers and tech
curl -sI https://target.com
whatweb https://target.com

# Robots, sitemap, security.txt
curl -s https://target.com/robots.txt
curl -s https://target.com/sitemap.xml
curl -s https://target.com/.well-known/security.txt

# Favicon hash (for Shodan/Fofa lookup)
curl -s https://target.com/favicon.ico | md5sum

# JS bundle / source map discovery
curl -s https://target.com | grep -Eo 'src="[^"]+\.js"'
```

---

## 10. OSINT & Public Information Sources Deep Dive

- Search engines with advanced operators (`site:`, `inurl:`, `filetype:`, `intitle:`).
- Code repositories (GitHub, GitLab, Bitbucket) for leaked keys, internal URLs, and config files.
- Job postings and tech blogs for infrastructure and stack hints.
- Social media and professional networks for employee/tech context (non-intrusive).
- Public presentations, conference talks, and documentation.
- Archive.org / Wayback Machine for historical endpoints and removed pages.
- Breach datasets only within legal and ethical boundaries.

### Google Dorking Breakdown

- `site:target.com` — restrict results to target domain.
- `inurl:admin` — find admin panels.
- `filetype:pdf` / `filetype:xlsx` — find documents that may contain metadata or sensitive info.
- `intitle:"index of"` — find directory listings.
- `site:target.com -www` — find subdomains excluding main site.
- `cache:target.com` — view cached versions (deprecated in some engines but still useful historically).

### GitHub & Code Repository Breakdown

- Search for organization name, domain, internal hostnames, API keys (`AKIA`, `ghp_`, `sk_live_`).
- Review commit history for accidentally committed secrets that were later removed.
- Check `.env`, `config.json`, `docker-compose.yml`, CI/CD configs (`.github/workflows`).
- Use tools like `trufflehog` and `gitleaks` for automated secret scanning.

### Wayback & Historical Data Breakdown

- Old endpoints may still be live even if removed from current site.
- Historical JS bundles may contain old API keys or internal URLs.
- Archived admin panels or debug pages may reveal version info and structure.
- Compare historical DNS records to find origin IPs behind current CDN.

### OSINT Sources Quick Reference

| Source | What to Look For |
| :--- | :--- |
| `crt.sh` | Subdomains from certificate transparency |
| `SecurityTrails` | Historical DNS, A/NS/MX records |
| `VirusTotal` | Passive DNS, domain relationships |
| `Shodan` / `Censys` | Indexed hosts, open ports, banners |
| `Wayback Machine` | Historical pages, old JS, removed endpoints |
| `GitHub` / `GitLab` | Leaked secrets, internal URLs, configs |
| `WHOIS` / `RDAP` | Registrar, org, nameservers, creation date |
| `archive.today` | Snapshot archives of removed content |

---

## 11. Cloud & Third-Party Exposure Recon

- Cloud storage enumeration (S3, GCS, Azure Blob) using naming patterns—read-only checks where permitted.
- Identify CDN/WAF providers and test for origin IP exposure via historical DNS and PTR.
- Check for exposed cloud metadata endpoints only via authorized SSRF testing (not direct scanning).
- Identify third-party integrations (payment, auth, analytics) and their callback/webhook patterns.

### Cloud Recon Breakdown

- **S3 bucket naming:** Common patterns like `target-backup`, `target-dev`, `target-static`; use read-only checks to see if listing is enabled.
- **CDN origin exposure:** Historical DNS may show pre-CDN IPs; check if origin still responds to `Host` header.
- **Cloud metadata:** `169.254.169.254` is the AWS/GCP/Azure metadata endpoint; only test via authorized SSRF, never direct scan.
- **Third-party integrations:** Identify OAuth providers, payment gateways, analytics, and webhook receivers; check for signature validation and callback URL trust.

---

## 12. Organizing Findings & Data Management

### Asset Inventory Structure

- Hostname / URL
- IP address(es)
- Ports and services
- Technology stack
- Scope status (in-scope / out-of-scope / unknown)
- Source of discovery (tool/source)
- Confidence level (confirmed / likely / unverified)
- Notes and observations

### Asset Inventory Template

| Hostname | IP | Ports | Tech Stack | Scope | Source | Confidence | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `api.target.com` | `1.2.3.4` | 443 | Nginx, Node.js | In-scope | `subfinder` | Confirmed | Login API |
| `dev.target.com` | `5.6.7.8` | 80, 443 | Apache, PHP 7.4 | Unknown | CT logs | Likely | Staging, check scope |
| `old.target.com` | `9.9.9.9` | 443 | CloudFront | Out-of-scope | Wayback | Stale | Do not test |

### Documentation Practices Breakdown

- **Single source of truth:** Use a spreadsheet, Markdown table, or note tool (Obsidian/Notion) to avoid scattered data.
- **Reproducibility:** Record exact tool commands, timestamps, and raw outputs so findings can be re-verified.
- **Deduplication:** Normalize hostnames (lowercase, strip trailing dots) and merge results from multiple tools.
- **Prioritization:** Tag assets by type (login, API, admin, staging) and risk relevance.
- **Unknowns tracking:** Maintain a list of gaps and follow-up actions for the next phase.

### Data Hygiene & Ethics Breakdown

- Do not store sensitive personal data or credentials accidentally discovered.
- Redact secrets in reports and notes.
- Follow responsible disclosure and program rules for any sensitive findings.
- Encrypt or securely delete recon data after engagement if required by policy.

---

## 13. Automation & Tooling Reference

| Category | Tools |
| :--- | :--- |
| Subdomain enumeration | `amass`, `subfinder`, `assetfinder`, `findomain`, `dnsx` |
| DNS analysis | `dig`, `dnsrecon`, `dnsenum`, `dnsx`, `massdns` |
| HTTP probing | `httpx`, `curl`, `whatweb` |
| Port/service scanning | `nmap`, `masscan` (only if authorized) |
| Content discovery | `ffuf`, `gobuster`, `feroxbuster` |
| OSINT/CT logs | `crt.sh`, `SecurityTrails`, `Shodan`, `Censys`, `Wayback` |
| Tech fingerprinting | `Wappalyzer`, `whatweb`, `nuclei` tech templates |
| Screenshotting | `gowitness`, `aquatone` |
| Secret scanning (repos) | `trufflehog`, `gitleaks` |
| Note-taking | Obsidian, Notion, Markdown tables, spreadsheets |

### Tool Usage Breakdown

- **`amass` / `subfinder` / `assetfinder`:** Passive and active subdomain enumeration; combine multiple sources for coverage.
- **`dnsx`:** Fast DNS resolution and wildcard filtering.
- **`httpx`:** Probe live hosts, grab titles, status codes, TLS info, and technology headers.
- **`nmap` / `masscan`:** Port and service discovery only on authorized ranges; respect rate limits.
- **`ffuf` / `gobuster`:** Directory and endpoint brute-force within rate limits.
- **`whatweb` / `Wappalyzer`:** Technology fingerprinting from HTTP responses.
- **`crt.sh` / `SecurityTrails` / `Shodan` / `Censys`:** Passive and semi-passive intelligence sources.
- **`trufflehog` / `gitleaks`:** Secret scanning in repositories and filesystems.
- **`gowitness` / `aquatone`:** Visual screenshotting of discovered hosts for quick triage.

---

## 14. Common Pitfalls & False Positives

- Treating wildcard DNS responses as real subdomains.
- Assuming all discovered domains are in scope.
- Relying on a single data source without cross-validation.
- Ignoring historical data (old subdomains, old IPs) that may still be live.
- Failing to record the source and timestamp of each finding.
- Accidentally running intrusive scans on out-of-scope assets.
- Storing sensitive data found during recon without proper safeguards.

### False Positive Handling Breakdown

- **Wildcard DNS:** Always resolve a random nonexistent subdomain first; if it resolves, wildcard is present and results must be filtered.
- **Soft 404s:** Compare response length and content for nonexistent paths before trusting directory discovery results.
- **CDN shared IPs:** Multiple domains may share CDN IPs; do not assume ownership based on IP alone.
- **Stale records:** Verify with multiple resolvers and timestamps; historical records may no longer be active.

---

## 15. Recon Checklist (For Web Pentesters)

- [ ] Scope document prepared and reviewed.
- [ ] In-scope and out-of-scope assets explicitly listed.
- [ ] Passive subdomain enumeration completed (CT logs, OSINT, passive DNS).
- [ ] Active subdomain enumeration completed within rate limits.
- [ ] Wildcard DNS detected and filtered.
- [ ] DNS record types enumerated (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SOA`, `SRV`, `CAA`).
- [ ] Zone transfer tested on authoritative nameservers.
- [ ] Dangling CNAMEs and takeover candidates identified.
- [ ] Live hosts and web ports probed within scope.
- [ ] TLS certificates inspected (SANs, issuer, expiry).
- [ ] Technology fingerprints recorded (headers, cookies, JS, favicon).
- [ ] CDN/WAF detected and origin exposure checked (non-intrusively).
- [ ] Robots.txt, sitemap.xml, security.txt reviewed.
- [ ] OSINT sources reviewed (search engines, repos, social, archives).
- [ ] SECMINT sources reviewed (DNS, TLS, HTTP, cloud, network).
- [ ] Asset inventory organized and deduplicated.
- [ ] Findings reviewed, false positives removed, next-phase plan documented.

---

## 16. Recon-to-Testing Handoff

Good reconnaissance directly feeds the next phase of testing:

- **Authentication endpoints:** Credential testing, session analysis, MFA bypass checks.
- **API endpoints:** BOLA/IDOR, mass assignment, rate limit testing.
- **Admin panels / staging hosts:** Access control, default credentials, exposed debug features.
- **Technology stack:** Targeted CVE research and configuration review.
- **Cloud/CDN exposure:** Cache poisoning, origin bypass, storage misconfig checks.

### Handoff Breakdown

- **Hypothesis-driven testing:** Each discovered asset should map to a test hypothesis (e.g., "staging API lacks auth").
- **Prioritization matrix:** Rank assets by exposure, sensitivity, and technology risk.
- **Documentation continuity:** Pass the asset inventory and notes to the exploitation phase to avoid duplicate work.
- **Scope re-check:** Before active testing, re-verify that each target asset is still in scope.

---

## Final Note

Reconnaissance is not about hoarding data—it is about building an accurate, in-scope, well-documented map of the target's attack surface so that subsequent testing is precise, lawful, and effective.

> **Next:** [Post-Recon Actions](./post-recon-actions.md)
