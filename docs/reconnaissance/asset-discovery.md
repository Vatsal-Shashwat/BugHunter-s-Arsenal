# Asset Discovery: Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document Asset Discovery ko beginner level se lekar advanced cybersecurity aur web pentesting level tak cover karta hai. Har concept, methodology, DNS/subdomain enumeration, cloud assets, OSINT, fingerprinting, validation, aur documentation isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What is Asset Discovery? (Beginner)

**Asset Discovery** is the process of identifying, enumerating, and mapping all digital assets belonging to a target organization within an authorized scope.

**What counts as an asset:**
- Root domains and subdomains
- IP addresses and network ranges (CIDR blocks)
- Web applications and APIs
- Mobile applications (Android/iOS)
- Cloud storage buckets (S3, GCS, Azure Blob)
- Mail servers and DNS infrastructure
- VPN portals, admin panels, and third-party SaaS instances
- Source code repositories and CI/CD pipelines

**Why it matters in Cybersecurity & Pentesting:**
- You cannot test what you do not know exists.
- Hidden/staging/legacy assets often have weaker security.
- Asset inventory is the foundation of attack surface management (ASM).
- Prevents out-of-scope testing and legal issues.
- Enables targeted, hypothesis-driven testing instead of blind fuzzing.

**Hinglish:** Asset discovery ka matlab hai target ki saari digital property dhoondhna—domains, subdomains, IPs, APIs, cloud buckets, mobile apps—taaki testing planned aur in-scope ho.

---

## 2. Asset Discovery vs Reconnaissance

| Aspect | Reconnaissance | Asset Discovery |
| :--- | :--- | :--- |
| Scope | Broad information gathering (people, org, tech, infra) | Specific enumeration of digital assets |
| Output | Context, hints, leads, technology info | Structured asset inventory |
| Focus | Understanding the target | Mapping the attack surface |
| Overlap | Includes DNS/OSINT | Uses recon outputs to identify assets |

**Note:** Asset discovery is a core subset of reconnaissance focused on identifying live, testable targets.

---

## 3. Scope & Authorization (Before Discovery)

Before discovering assets, confirm:
- Exact in-scope domains/wildcards (e.g., `*.target.com` vs `target.com`)
- IP ranges/CIDR blocks explicitly permitted
- Mobile apps and APIs in scope
- Third-party hosted assets (e.g., `target.herokuapp.com`) status
- Excluded domains/subdomains and acquisitions
- Rate limits and tool restrictions
- Prohibited actions (DoS, social engineering, intrusive scans)

**Rule:** Discovering an asset does not authorize testing it. Always validate against the program policy.

---

## 4. Asset Discovery Methodology (Workflow)

```text
          SCOPE & POLICY REVIEW
                    |
                    v
       ROOT DOMAIN IDENTIFICATION
                    |
                    v
        SUBDOMAIN ENUMERATION
     (Passive + Active + Permutation)
                    |
                    v
      IP & NETWORK RANGE MAPPING
                    |
                    v
       LIVE HOST & SERVICE PROBING
                    |
                    v
       TECHNOLOGY FINGERPRINTING
                    |
                    v
    CLOUD, API, MOBILE & THIRD-PARTY ASSETS
                    |
                    v
     VALIDATION & FALSE POSITIVE FILTERING
                    |
                    v
    STRUCTURED ASSET INVENTORY & HANDOFF
```

### Phase Breakdown

- **Phase 1 - Scope & Policy Review:** Extract in-scope rules, exclusions, rate limits, and tool restrictions.
- **Phase 2 - Root Domain Identification:** Identify primary domains, brands, acquisitions, and related root domains.
- **Phase 3 - Subdomain Enumeration:** Combine passive sources (CT logs, passive DNS, OSINT) with active brute-force, permutations, and recursive discovery.
- **Phase 4 - IP & Network Range Mapping:** Resolve domains to IPs, map to ASN/org, discover related ranges via BGP/PTR (only scan authorized ranges).
- **Phase 5 - Live Host & Service Probing:** Identify live hosts, open web ports, TLS info, and service banners within scope.
- **Phase 6 - Technology Fingerprinting:** Identify frameworks, servers, CMS, JS libraries, WAF/CDN, and versions.
- **Phase 7 - Cloud, API, Mobile & Third-Party Assets:** Enumerate cloud buckets, API docs/endpoints, mobile app backend URLs, SaaS integrations.
- **Phase 8 - Validation & False Positive Filtering:** Remove wildcard DNS, soft-404s, stale records, and out-of-scope assets.
- **Phase 9 - Structured Inventory & Handoff:** Normalize, deduplicate, tag assets, and hand off to vulnerability testing.

---

## 5. Root Domain & Organization Asset Identification

### 5.1 Identifying Root Domains
- Official website and brand names
- WHOIS/RDAP registrant organization and related domains
- Acquisitions and subsidiaries (from press releases, filings, LinkedIn)
- Brand variations and typo-squatted domains (authorized scope only)
- ASN ownership and IP range associations

### 5.2 Sources for Root Domain Discovery
- WHOIS/RDAP
- BGP/ASN lookups (e.g., Hurricane Electric BGP toolkit)
- SecurityTrails, VirusTotal, PassiveTotal
- Crunchbase, press releases, SEC filings
- Job postings and tech blogs
- Certificate Transparency logs (for SANs containing other domains)

---

## 6. Subdomain Enumeration (Beginner to Advanced)

### 6.1 Passive Subdomain Enumeration
- **Certificate Transparency logs:** `crt.sh`, certspotter, Censys, Facebook CT
- **Passive DNS databases:** SecurityTrails, VirusTotal, PassiveTotal, DNSDumpster
- **Search engines:** `site:target.com -www`, Google/Bing dorks
- **Wayback Machine:** historical subdomains and old endpoints
- **Shodan/Censys:** indexed hosts with hostnames containing target domain
- **Code repositories:** subdomains leaked in configs, docs, CI files
- **Public datasets:** Rapid7 Open Data, Project Sonar

### 6.2 Active Subdomain Enumeration
- **Brute-force with wordlists:** `amass`, `subfinder`, `assetfinder`, `ffuf`, `gobuster`
- **Custom wordlists:** combine common prefixes (`dev`, `staging`, `api`, `admin`, `test`, `beta`, `internal`, `vpn`, `mail`, `cdn`)
- **DNS resolution:** `dnsx`, `massdns` for fast resolution
- **Wildcard detection:** resolve random nonexistent subdomain first; filter wildcard IPs
- **Recursive enumeration:** feed discovered subdomains back into the loop

### 6.3 Permutation & Alteration
- Generate mutations of known subdomains: `dev-api`, `api-dev`, `staging2`, `test-admin`
- Tools: `altdns`, `dnsgen`, `gotator`
- Useful for catching non-standard naming patterns missed by static wordlists

### 6.4 Subdomain Takeover Candidates
- Dangling CNAMEs pointing to unclaimed third-party services (Heroku, GitHub Pages, Azure, S3)
- Tools: `subjack`, `nuclei` takeover templates, `dnsx` + fingerprinting
- Detection: CNAME resolves to service error page or NXDOMAIN while CNAME exists

### 6.5 Subdomain Enumeration Commands Reference

```bash
# Passive enumeration
subfinder -d target.com -all -silent -o subfinder.txt
amass enum -passive -d target.com -o amass_passive.txt
assetfinder --subs-only target.com > assetfinder.txt

# Certificate transparency
curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u

# Active brute-force
ffuf -u https://FUZZ.target.com -w subdomains.txt -mc 200,301,302,401,403 -t 50

# Fast DNS resolution
dnsx -l all_subs.txt -a -resp -o resolved.txt

# Wildcard detection
dig random12345.target.com
```

---

## 7. IP & Network Range Mapping

### 7.1 Resolving Assets to IPs
- Resolve in-scope domains/subdomains to A/AAAA records
- Group by IP to identify shared hosting, CDN, or load balancers
- Use `dnsx`, `massdns`, or `dig` for resolution

### 7.2 ASN & IP Range Discovery
- Map IPs to ASN and organization using BGP data (Hurricane Electric, bgpview.io)
- Identify related IP ranges owned by the target organization
- Only scan ranges explicitly authorized in scope

### 7.3 Reverse DNS (PTR)
- Discover hostnames from IPs to understand naming conventions and hosting providers
- Useful for identifying internal naming patterns or shared infrastructure

### 7.4 CDN & Origin IP Discovery
- Identify CDN/WAF by headers (`cf-ray`, `x-amz-cf-id`, `x-akamai-*`)
- Historical DNS/passive DNS may reveal pre-CDN origin IPs
- Check if origin responds to `Host` header (only within scope)
- Tools: `SecurityTrails`, `ViewDNS`, `Shodan`, `Censys`

### 7.5 Network Mapping Commands Reference

```bash
# Resolve subdomains
dnsx -l subs.txt -a -aaaa -resp

# Reverse DNS
dig -x 1.2.3.4 +short

# ASN lookup (example with whois/bgp)
whois -h whois.cymru.com " -v 1.2.3.4"
```

---

## 8. Live Host & Service Probing

### 8.1 HTTP/HTTPS Probing
- Use `httpx` to check status codes, titles, TLS info, and tech headers across discovered hosts
- Filter out dead hosts and wildcard responses
- Capture screenshots for quick triage (`gowitness`, `aquatone`)

### 8.2 Port & Service Scanning
- Use `nmap -sV` only on authorized IPs/ranges
- Respect rate limits; avoid aggressive timing unless explicitly allowed
- Common web ports: 80, 443, 8080, 8443, 8000, 3000, 5000

### 8.3 TLS Certificate Inspection
- Inspect SANs, issuer, expiry, and protocol versions
- SANs often reveal additional hostnames not found in DNS enumeration
- Tools: `openssl s_client`, `testssl.sh`, `httpx -tls-grab`

### 8.4 Management & Debug Endpoints
- Check common paths: `/admin`, `/debug`, `/health`, `/metrics`, `/actuator`, `/swagger-ui`, `/graphql`, `/.well-known/security.txt`
- Use `ffuf`/`gobuster` within rate limits

### 8.5 Probing Commands Reference

```bash
# HTTP probe
httpx -l resolved_hosts.txt -status-code -title -tech-detect -tls-grab -o httpx_out.txt

# Port scan (authorized only)
nmap -sV -p 80,443,8080,8443 -iL inscope_ips.txt -oA nmap_out

# TLS inspection
openssl s_client -connect target.com:443 -servername target.com </dev/null 2>/dev/null | openssl x509 -noout -text

# Screenshotting
gowitness file -f httpx_out.txt
```

---

## 9. Technology Fingerprinting

### 9.1 HTTP Headers & Cookies
- `Server`, `X-Powered-By`, `Via`, `X-Cache`, custom headers
- Framework-specific cookie names (`JSESSIONID`, `PHPSESSID`, `ASP.NET_SessionId`, `csrftoken`)

### 9.2 Error Pages & Default Files
- Stack traces, default error templates, debug pages
- `robots.txt`, `sitemap.xml`, `security.txt`, `.env` (if exposed)

### 9.3 JS Bundles & Source Maps
- Inspect JS bundles for endpoints, API keys, library versions, internal hostnames
- Source maps (`.map`) can expose original source code and secrets

### 9.4 Favicon & Visual Fingerprinting
- Compute MD5 of favicon and match against Shodan/Fofa favicon databases
- Screenshots help quickly identify login panels, admin dashboards, and error pages

### 9.5 WAF/CDN Detection
- Response behavior, challenge pages, header anomalies
- `cf-ray`, `x-amz-cf-id`, `x-akamai-*` indicate CDN/WAF presence

### 9.6 Fingerprinting Commands Reference

```bash
whatweb https://target.com
curl -sI https://target.com
curl -s https://target.com/robots.txt
curl -s https://target.com/favicon.ico | md5sum
```

---

## 10. Cloud, API, Mobile & Third-Party Assets

### 10.1 Cloud Storage Buckets
- Enumerate S3/GCS/Azure Blob using naming patterns (`target-backup`, `target-dev`, `target-static`)
- Read-only checks where permitted; look for public listing or misconfigured permissions
- Tools: `cloud_enum`, `S3Scanner`, `gobuster s3`

### 10.2 API Assets
- Discover Swagger/OpenAPI specs (`/swagger.json`, `/openapi.json`, `/api-docs`)
- GraphQL endpoints (`/graphql`, `/graphiql`) and introspection
- Postman collections, developer portals, versioned endpoints (`/v1/`, `/v2/`, `/beta/`)

### 10.3 Mobile Applications
- Identify official apps on Play Store/App Store
- Static analysis (authorized only) reveals hardcoded endpoints, API keys, backend domains
- Tools: `MobSF`, `apktool`, `jadx`, `frida` (authorized testing only)

### 10.4 Third-Party & SaaS Integrations
- Payment gateways, OAuth providers, analytics, webhook receivers
- Callback URLs and webhook patterns may reveal additional assets
- Check for signature validation and callback URL trust issues

---

## 11. OSINT for Asset Discovery

- **Search engines & dorks:** `site:`, `inurl:`, `filetype:`, `intitle:`
- **Code repositories:** GitHub, GitLab, Bitbucket for leaked subdomains, internal URLs, configs
- **Job postings & tech blogs:** reveal tech stack and infrastructure hints
- **Social media & professional networks:** employee posts, company pages (non-intrusive)
- **Archives:** Wayback Machine, archive.today for old subdomains and removed pages
- **WHOIS/RDAP:** registrant org, nameservers, related domains
- **Breach/leak data:** only within legal and ethical boundaries; understand credential exposure patterns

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

---

## 12. Validation & False Positive Filtering

### 12.1 Wildcard DNS
- Resolve a random nonexistent subdomain first; if it resolves, wildcard is present
- Filter results that match wildcard IPs

### 12.2 Soft 404s
- Compare response length and content for nonexistent paths before trusting directory discovery results
- Use baseline requests to detect soft-404 behavior

### 12.3 CDN Shared IPs
- Multiple domains may share CDN IPs; do not assume ownership based on IP alone
- Validate via DNS records, TLS certs, and content

### 12.4 Stale Records
- Historical records may no longer be active
- Verify with multiple resolvers and timestamps
- Cross-validate across passive and active sources

### 12.5 Scope Compliance
- Confirm every discovered asset is within authorized scope before testing
- Treat out-of-scope discoveries as leads only; document and report without probing

---

## 13. Organizing Findings & Asset Inventory

### 13.1 Asset Inventory Fields
- Hostname / URL
- IP address(es)
- Ports and services
- Technology stack
- Scope status (in-scope / out-of-scope / unknown)
- Source of discovery (tool/source)
- Confidence level (confirmed / likely / unverified)
- Notes and observations

### 13.2 Asset Inventory Template

| Hostname | IP | Ports | Tech Stack | Scope | Source | Confidence | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `api.target.com` | `1.2.3.4` | 443 | Nginx, Node.js | In-scope | `subfinder` | Confirmed | Login API |
| `dev.target.com` | `5.6.7.8` | 80, 443 | Apache, PHP 7.4 | Unknown | CT logs | Likely | Staging, check scope |
| `old.target.com` | `9.9.9.9` | 443 | CloudFront | Out-of-scope | Wayback | Stale | Do not test |

### 13.3 Documentation Practices
- **Single source of truth:** Use a spreadsheet, Markdown table, or note tool (Obsidian/Notion)
- **Reproducibility:** Record exact tool commands, timestamps, and raw outputs
- **Deduplication:** Normalize hostnames (lowercase, strip trailing dots) and merge results
- **Prioritization:** Tag assets by type (login, API, admin, staging) and risk relevance
- **Unknowns tracking:** Maintain a list of gaps and follow-up actions for next phase

### 13.4 Data Hygiene & Ethics
- Do not store sensitive personal data or credentials accidentally discovered
- Redact secrets in reports and notes
- Follow responsible disclosure and program rules for any sensitive findings
- Encrypt or securely delete discovery data after engagement if required by policy

---

## 14. Automation & Tooling Reference

| Category | Tools |
| :--- | :--- |
| Subdomain enumeration | `amass`, `subfinder`, `assetfinder`, `findomain`, `dnsx`, `altdns`, `dnsgen` |
| DNS analysis | `dig`, `dnsrecon`, `dnsenum`, `dnsx`, `massdns` |
| HTTP probing | `httpx`, `curl`, `whatweb` |
| Port/service scanning | `nmap`, `masscan` (only if authorized) |
| Content discovery | `ffuf`, `gobuster`, `feroxbuster` |
| OSINT/CT logs | `crt.sh`, `SecurityTrails`, `Shodan`, `Censys`, `Wayback` |
| Tech fingerprinting | `Wappalyzer`, `whatweb`, `nuclei` tech templates |
| Screenshotting | `gowitness`, `aquatone` |
| Cloud enumeration | `cloud_enum`, `S3Scanner`, `gobuster s3` |
| Secret scanning | `trufflehog`, `gitleaks` |
| Note-taking | Obsidian, Notion, Markdown tables, spreadsheets |

### Tool Usage Breakdown

- **`amass` / `subfinder` / `assetfinder`:** Passive and active subdomain enumeration; combine sources for coverage.
- **`dnsx`:** Fast DNS resolution and wildcard filtering.
- **`altdns` / `dnsgen`:** Generate subdomain permutations.
- **`httpx`:** Probe live hosts, grab titles, status codes, TLS info, tech headers.
- **`nmap` / `masscan`:** Port and service discovery only on authorized ranges.
- **`ffuf` / `gobuster`:** Directory and endpoint brute-force within rate limits.
- **`whatweb` / `Wappalyzer`:** Technology fingerprinting from HTTP responses.
- **`crt.sh` / `SecurityTrails` / `Shodan` / `Censys`:** Passive/semi-passive intelligence sources.
- **`cloud_enum` / `S3Scanner`:** Cloud storage bucket enumeration.
- **`trufflehog` / `gitleaks`:** Secret scanning in repositories and filesystems.
- **`gowitness` / `aquatone`:** Visual screenshotting for quick triage.

---

## 15. Common Pitfalls & False Positives

- Treating wildcard DNS responses as real subdomains
- Assuming all discovered domains are in scope
- Relying on a single data source without cross-validation
- Ignoring historical data that may still be live
- Failing to record source and timestamp of each finding
- Accidentally running intrusive scans on out-of-scope assets
- Storing sensitive data found during discovery without safeguards
- Not deduplicating results across tools, leading to messy inventories

---

## 16. Asset Discovery Checklist (For Web Pentesters)

- [ ] Scope document prepared and reviewed
- [ ] In-scope and out-of-scope assets explicitly listed
- [ ] Root domains and acquisitions identified
- [ ] Passive subdomain enumeration completed (CT logs, OSINT, passive DNS)
- [ ] Active subdomain enumeration completed within rate limits
- [ ] Subdomain permutations and alterations tested
- [ ] Wildcard DNS detected and filtered
- [ ] DNS record types enumerated (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SOA`, `SRV`, `CAA`)
- [ ] Zone transfer tested on authoritative nameservers
- [ ] Dangling CNAMEs and takeover candidates identified
- [ ] IPs resolved and mapped to ASN/organization
- [ ] Live hosts and web ports probed within scope
- [ ] TLS certificates inspected (SANs, issuer, expiry)
- [ ] Technology fingerprints recorded (headers, cookies, JS, favicon)
- [ ] CDN/WAF detected and origin exposure checked (non-intrusively)
- [ ] Cloud buckets enumerated (read-only where permitted)
- [ ] API docs/endpoints and mobile app backends identified
- [ ] Robots.txt, sitemap.xml, security.txt reviewed
- [ ] OSINT sources reviewed (search engines, repos, archives)
- [ ] False positives filtered and findings validated
- [ ] Asset inventory organized, deduplicated, and documented
- [ ] Next-phase plan and handoff notes prepared

---

## 17. Asset Discovery-to-Testing Handoff

Good asset discovery directly feeds the next phase of testing:

- **Authentication endpoints:** Credential testing, session analysis, MFA bypass checks
- **API endpoints:** BOLA/IDOR, mass assignment, rate limit testing
- **Admin panels / staging hosts:** Access control, default credentials, exposed debug features
- **Technology stack:** Targeted CVE research and configuration review
- **Cloud/CDN exposure:** Cache poisoning, origin bypass, storage misconfig checks
- **Mobile app backends:** Hardcoded secrets, insecure transport, API auth flaws

### Handoff Breakdown

- **Hypothesis-driven testing:** Each discovered asset should map to a test hypothesis (e.g., "staging API lacks auth")
- **Prioritization matrix:** Rank assets by exposure, sensitivity, and technology risk
- **Documentation continuity:** Pass the asset inventory and notes to the exploitation phase to avoid duplicate work
- **Scope re-check:** Before active testing, re-verify that each target asset is still in scope

---

## 18. Final Note

Asset discovery is not about hoarding data—it is about building an accurate, in-scope, well-documented map of the target's attack surface so that subsequent testing is precise, lawful, and effective.
