# Subdomain Enumeration: Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document Subdomain Enumeration ko beginner level se lekar advanced cybersecurity aur web pentesting level tak cover karta hai. Har concept, methodology, passive/active techniques, DNS mechanics, wordlists, permutations, takeover checks, automation, aur validation isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What is Subdomain Enumeration? (Beginner)

**Subdomain Enumeration** is the process of discovering all subdomains (e.g., `api.target.com`, `dev.target.com`, `admin.target.com`) associated with a target root domain (`target.com`).

**Why subdomains matter:**
- Organizations often have staging, dev, test, internal, and legacy subdomains that are forgotten or weakly secured.
- Subdomains expand the attack surface: login portals, APIs, admin panels, mail servers, VPN gateways.
- Misconfigured subdomains (dangling CNAMEs) can lead to **subdomain takeover**.
- Recon often reveals hidden services not linked from the main website.

**Why it matters in Cybersecurity & Pentesting:**
- You cannot test what you do not know exists.
- Subdomain enumeration is the primary way to map a target's web attack surface.
- Many high-impact bugs (auth bypass, IDOR, exposed admin panels, takeover) live on non-main subdomains.
- Proper enumeration prevents blind fuzzing and focuses testing on live, in-scope assets.

**Hinglish:** Subdomain enumeration ka matlab hai target domain ke saare hidden subdomains dhoondhna—jaise `api`, `dev`, `staging`, `admin`, `mail`—jo main website se linked nahi hote lekin attack surface ka bada hissa hote hain.

---

## 2. DNS Basics Refresher (Needed for Enumeration)

Before enumerating, understand how DNS resolves names to assets.

### Common Record Types
- **A / AAAA:** Maps hostname to IPv4 / IPv6.
- **CNAME:** Alias to another domain (often third-party services).
- **MX:** Mail servers.
- **TXT:** SPF, DKIM, DMARC, verification tokens (can leak third-party services).
- **NS:** Authoritative nameservers (zone transfer target).
- **SOA:** Zone metadata (admin email, serial).
- **SRV:** Service discovery records (`_ldap._tcp`, `_kerberos._tcp`).
- **CAA:** Certificate Authority Authorization.
- **PTR:** Reverse DNS (IP to hostname).

### Resolution Flow (Brief)
1. Browser/local cache → recursive resolver → root → TLD → authoritative NS → answer.
2. Enumeration tools either query public sources (passive) or send DNS queries (active).

### Wildcard DNS
- A wildcard record (`*.target.com`) resolves any nonexistent subdomain to a default IP.
- Must be detected before brute-force; otherwise all results appear "valid."
- Detection: resolve a random string like `random12345.target.com`; if it resolves, wildcard is present.

---

## 3. Scope & Authorization

Before enumerating:
- Confirm exact in-scope wildcard rules (`*.target.com` vs `target.com` only).
- Check excluded subdomains/domains.
- Understand rate limits and tool restrictions.
- Confirm whether third-party hosted assets are in scope.
- Never assume a discovered subdomain is authorized just because it resolves.

**Rule:** Discovery does not equal authorization. Validate against program policy before active testing.

---

## 4. Types of Subdomain Enumeration

### 4.1 Passive Enumeration
Uses publicly available data without sending direct queries to target infrastructure.
- Certificate Transparency logs
- Passive DNS databases
- Search engine indexes
- Public code repositories
- Historical archives
- Third-party scanners (Shodan, Censys)

**Advantages:** Low detection risk, no direct traffic to target.
**Limitations:** May be stale, incomplete, or contain out-of-scope assets.

### 4.2 Active Enumeration
Directly sends DNS queries to discover live subdomains.
- Brute-force with wordlists
- DNS resolution of candidate names
- Zone transfer attempts
- Recursive enumeration
- Permutation/alteration + resolution

**Advantages:** Real-time, discovers live assets missed by passive sources.
**Limitations:** Generates logs on DNS servers; must respect rate limits and scope.

### 4.3 Semi-Passive / Hybrid
- Combine CT logs with active resolution.
- Use public resolvers and third-party indexed data.
- Useful middle ground when direct probing is restricted or noisy.

### Comparison Breakdown

| Aspect | Passive | Semi-Passive | Active |
| :--- | :--- | :--- | :--- |
| Direct queries to target | None | Indirect / public resolver | Direct DNS queries |
| Detection risk | Very low | Low | Moderate to High |
| Data freshness | May be stale | Moderate | Real-time |
| Scope risk | Low | Low to Moderate | Must be strictly in-scope |
| Typical tools | `crt.sh`, SecurityTrails, Shodan | Censys, public resolvers | `subfinder` active, `ffuf`, `dnsx` |

---

## 5. Subdomain Enumeration Workflow

```text
        SCOPE & POLICY REVIEW
                  |
                  v
       ROOT DOMAIN IDENTIFICATION
                  |
                  v
      PASSIVE ENUMERATION
   (CT logs, passive DNS, OSINT)
                  |
                  v
      ACTIVE BRUTE-FORCE
      (wordlists + resolution)
                  |
                  v
    PERMUTATION & ALTERATION
                  |
                  v
      RECURSIVE ENUMERATION
                  |
                  v
    WILDCARD DETECTION & FILTERING
                  |
                  v
     LIVE HOST & HTTP PROBING
                  |
                  v
    SUBDOMAIN TAKEOVER CHECKS
                  |
                  v
   VALIDATION, DEDUPLICATION & INVENTORY
```

### Phase Breakdown

- **Phase 1 - Scope & Policy Review:** Extract in-scope wildcard rules, exclusions, rate limits.
- **Phase 2 - Root Domain Identification:** Identify primary domain, brand variations, acquisitions.
- **Phase 3 - Passive Enumeration:** Gather subdomains from CT logs, passive DNS, OSINT, archives.
- **Phase 4 - Active Brute-Force:** Use curated wordlists and fast resolvers to find live subdomains.
- **Phase 5 - Permutation & Alteration:** Generate mutations of known subdomains to catch non-standard naming.
- **Phase 6 - Recursive Enumeration:** Feed discovered subdomains back into enumeration for nested assets.
- **Phase 7 - Wildcard Detection & Filtering:** Detect wildcard DNS and remove false positives.
- **Phase 8 - Live Host & HTTP Probing:** Check which subdomains serve HTTP/HTTPS and capture metadata.
- **Phase 9 - Subdomain Takeover Checks:** Identify dangling CNAMEs and unclaimed third-party services.
- **Phase 10 - Validation & Inventory:** Deduplicate, validate scope compliance, and document findings.

---

## 6. Passive Subdomain Enumeration (Deep Dive)

### 6.1 Certificate Transparency (CT) Logs
- Every publicly trusted TLS certificate is logged.
- CT logs reveal subdomains from SANs (Subject Alternative Names).
- Sources: `crt.sh`, certspotter, Censys, Facebook CT, Google CT.
- Useful for finding historical subdomains even if DNS no longer resolves.

```bash
# Query crt.sh for subdomains
curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u
```

### 6.2 Passive DNS Databases
- Historical DNS records collected by third parties.
- Sources: SecurityTrails, VirusTotal, PassiveTotal, DNSDumpster, ViewDNS.
- Reveals old A/NS/MX records and subdomains that may still be live.

### 6.3 Search Engine Indexes & Dorks
- `site:target.com -www` reveals indexed subdomains.
- `site:*.target.com` (where supported).
- Search engines may index login panels, admin pages, and error pages.

### 6.4 Public Code Repositories
- GitHub, GitLab, Bitbucket may contain subdomains in configs, docs, CI files, env files.
- Search for `target.com` in code, commit history, and issues.
- Tools: `trufflehog`, `gitleaks`, manual GitHub search.

### 6.5 Archives & Historical Data
- Wayback Machine and archive.today may contain old pages referencing subdomains.
- Historical JS bundles may contain old API endpoints and internal hostnames.

### 6.6 Third-Party Scanners
- Shodan, Censys, FOFA index hosts with hostnames containing the target domain.
- Search by `hostname:target.com` or SSL cert SANs.
- Useful for discovering exposed services and banners.

### 6.7 Passive Enumeration Tools Reference

```bash
# subfinder passive mode
subfinder -d target.com -all -silent -o subfinder.txt

# amass passive
amass enum -passive -d target.com -o amass_passive.txt

# assetfinder
assetfinder --subs-only target.com > assetfinder.txt

# Combine and deduplicate
cat subfinder.txt amass_passive.txt assetfinder.txt | sort -u > passive_all.txt
```

---

## 7. Active Subdomain Enumeration (Deep Dive)

### 7.1 Brute-Force with Wordlists
- Send DNS queries for candidate subdomains from wordlists.
- Curated wordlists: SecLists subdomains, assetnote wordlists, custom lists from target naming patterns.
- Common prefixes: `dev`, `staging`, `api`, `admin`, `test`, `beta`, `internal`, `vpn`, `mail`, `cdn`, `static`, `portal`, `auth`, `sso`.

### 7.2 Fast DNS Resolution
- Use `dnsx`, `massdns`, `shuffledns` for high-speed resolution.
- Resolve A/AAAA/CNAME and filter NXDOMAIN.
- Respect rate limits to avoid overwhelming DNS servers.

### 7.3 Zone Transfer (AXFR/IXFR)
- If authoritative nameserver misconfigured, `AXFR` can dump the entire zone.
- Test on all NS records: `dig axfr @ns1.target.com target.com`.
- Rare but high-impact when found.

### 7.4 Wildcard Detection & Filtering
- Resolve random nonexistent subdomain first.
- If it resolves, wildcard is present; compare baseline IP and filter results.
- Tools like `dnsx` and `shuffledns` support wildcard filtering.

### 7.5 Recursive Enumeration
- Feed discovered subdomains back into the enumeration loop.
- Example: discovering `dev.target.com` may lead to `api.dev.target.com`.
- Tools: `amass` supports recursive enumeration; custom scripts can loop.

### 7.6 Active Enumeration Commands Reference

```bash
# Brute-force with ffuf
ffuf -u https://FUZZ.target.com -w subdomains.txt -mc 200,301,302,401,403 -t 50 -o ffuf_subs.txt

# Fast DNS resolution
dnsx -l candidates.txt -a -resp -o resolved.txt

# Wildcard detection
dig random12345.target.com

# Zone transfer attempt
dig axfr @ns1.target.com target.com
```

---

## 8. Permutation & Alteration Techniques

### 8.1 Why Permutations Matter
- Organizations use non-standard naming: `dev-api`, `api-dev`, `staging2`, `test-admin`.
- Static wordlists miss these patterns; permutations catch them.

### 8.2 Permutation Techniques
- Add prefixes/suffixes: `dev-`, `-dev`, `staging`, `test`, `internal`, `v2`.
- Replace separators: `api-dev` vs `api.dev` vs `api_dev`.
- Number variations: `dev1`, `dev2`, `staging01`.
- Combine known subdomains with common words.

### 8.3 Tools for Permutations
- `altdns`, `dnsgen`, `gotator` generate permutations from known subdomains.
- Pipe output into `dnsx` or `massdns` for resolution.

### 8.4 Permutation Commands Reference

```bash
# Generate permutations with dnsgen
dnsgen known_subs.txt > permutations.txt

# Resolve permutations
dnsx -l permutations.txt -a -resp -o resolved_perms.txt
```

---

## 9. Wildcard DNS & False Positive Handling

### 9.1 Wildcard Detection
- Resolve multiple random nonexistent subdomains.
- If they resolve to the same IP, wildcard is present.
- Record baseline IP(s) and filter any result resolving to those IPs unless confirmed.

### 9.2 Soft-404s in HTTP Probing
- Some servers return `200 OK` for nonexistent subdomains/paths.
- Compare response length, title, and content against baseline.
- Tools like `httpx` support filtering by response similarity.

### 9.3 CDN Shared IPs
- Multiple domains may share CDN IPs; do not assume ownership based on IP alone.
- Validate via DNS records, TLS certs, and content.

### 9.4 Stale Records
- Historical records may no longer be active.
- Verify with multiple resolvers and timestamps; cross-validate passive vs active.

---

## 10. Live Host & HTTP Probing

Once subdomains resolve, probe them to identify live web services.

### 10.1 HTTP/HTTPS Probing
- Use `httpx` to check status codes, titles, TLS info, and technology headers.
- Filter out dead hosts and wildcard responses.
- Capture screenshots for quick triage (`gowitness`, `aquatone`).

### 10.2 Port & Service Discovery
- Use `nmap` only on authorized IPs; avoid aggressive scans.
- Check common web ports (80, 443, 8080, 8443, 8000, 3000, 5000).

### 10.3 TLS Certificate Inspection
- Inspect SANs, issuer, expiry, and protocol versions.
- SANs often reveal additional hostnames not found in DNS enumeration.

### 10.4 Probing Commands Reference

```bash
# Probe resolved subdomains
httpx -l resolved.txt -status-code -title -tech-detect -tls-grab -o httpx_out.txt

# Screenshotting
gowitness file -f httpx_out.txt

# TLS inspection
openssl s_client -connect sub.target.com:443 -servername sub.target.com </dev/null 2>/dev/null | openssl x509 -noout -text
```

---

## 11. Subdomain Takeover Detection

### 11.1 What is Subdomain Takeover?
- A subdomain has a CNAME pointing to a third-party service (e.g., Heroku, GitHub Pages, Azure, S3) that is no longer claimed.
- Attacker registers the unclaimed service and serves content under the victim domain.

### 11.2 Detection Workflow
- Resolve CNAME chain for each subdomain.
- Check if CNAME target returns NXDOMAIN or a service-specific unclaimed error page.
- Fingerprint error pages (e.g., "NoSuchBucket", "There isn't a GitHub Pages site here").
- Tools: `subjack`, `nuclei` takeover templates, `dnsx` + custom checks.

### 11.3 Takeover Commands Reference

```bash
# Check CNAME records
dnsx -l subs.txt -cname -resp

# Run subjack
subjack -w subs.txt -t 100 -timeout 30 -ssl -c /path/to/fingerprints.json -v

# Nuclei takeover templates
nuclei -l subs.txt -t http/takeovers/ -o takeovers.txt
```

---

## 12. Automation & Tooling Reference

| Category | Tools |
| :--- | :--- |
| Passive enumeration | `subfinder`, `amass`, `assetfinder`, `findomain` |
| Active brute-force | `ffuf`, `gobuster`, `shuffledns`, `massdns`, `dnsx` |
| Permutations | `altdns`, `dnsgen`, `gotator` |
| CT logs / OSINT | `crt.sh`, `SecurityTrails`, `VirusTotal`, `Shodan`, `Censys` |
| HTTP probing | `httpx`, `curl`, `whatweb` |
| Screenshotting | `gowitness`, `aquatone` |
| Takeover detection | `subjack`, `nuclei`, `dnsx` |
| Secret scanning | `trufflehog`, `gitleaks` |
| Note-taking | Obsidian, Notion, Markdown tables, spreadsheets |

### Tool Usage Breakdown

- **`subfinder` / `amass` / `assetfinder`:** Passive and active subdomain enumeration; combine multiple sources for coverage.
- **`dnsx`:** Fast DNS resolution and wildcard filtering.
- **`altdns` / `dnsgen`:** Generate subdomain permutations.
- **`ffuf` / `gobuster`:** Brute-force subdomains or paths within rate limits.
- **`httpx`:** Probe live hosts, grab titles, status codes, TLS info, tech headers.
- **`whatweb` / `Wappalyzer`:** Technology fingerprinting from HTTP responses.
- **`crt.sh` / `SecurityTrails` / `Shodan` / `Censys`:** Passive/semi-passive intelligence sources.
- **`subjack` / `nuclei`:** Subdomain takeover detection.
- **`trufflehog` / `gitleaks`:** Secret scanning in repositories and filesystems.
- **`gowitness` / `aquatone`:** Visual screenshotting for quick triage.

---

## 13. Organizing Findings & Asset Inventory

### 13.1 Subdomain Inventory Fields
- Subdomain / FQDN
- IP address(es)
- CNAME chain
- Ports and services
- HTTP status / title
- Technology stack
- Scope status (in-scope / out-of-scope / unknown)
- Source of discovery (tool/source)
- Confidence level (confirmed / likely / unverified)
- Notes (takeover candidate, admin panel, staging, etc.)

### 13.2 Subdomain Inventory Template

| Subdomain | IP | CNAME | HTTP Status | Tech Stack | Scope | Source | Confidence | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `api.target.com` | `1.2.3.4` | — | 200 | Nginx, Node.js | In-scope | `subfinder` | Confirmed | Login API |
| `dev.target.com` | `5.6.7.8` | `dev.herokuapp.com` | 404 | Heroku | Unknown | CT logs | Likely | Takeover candidate? |
| `old.target.com` | `9.9.9.9` | `old.s3.amazonaws.com` | 403 | S3 | Out-of-scope | Wayback | Stale | Do not test |

### 13.3 Documentation Practices
- **Single source of truth:** Use a spreadsheet, Markdown table, or note tool (Obsidian/Notion).
- **Reproducibility:** Record exact tool commands, timestamps, and raw outputs.
- **Deduplication:** Normalize hostnames (lowercase, strip trailing dots) and merge results.
- **Prioritization:** Tag assets by type (login, API, admin, staging) and risk relevance.
- **Unknowns tracking:** Maintain a list of gaps and follow-up actions for next phase.

### 13.4 Data Hygiene & Ethics
- Do not store sensitive personal data or credentials accidentally discovered.
- Redact secrets in reports and notes.
- Follow responsible disclosure and program rules for any sensitive findings.
- Encrypt or securely delete enumeration data after engagement if required by policy.

---

## 14. Common Pitfalls & False Positives

- Treating wildcard DNS responses as real subdomains.
- Assuming all discovered subdomains are in scope.
- Relying on a single data source without cross-validation.
- Ignoring historical data (old subdomains, old IPs) that may still be live.
- Failing to record the source and timestamp of each finding.
- Accidentally running intrusive scans on out-of-scope assets.
- Not filtering soft-404s during HTTP probing.
- Missing permutation-based subdomains due to static wordlists.
- Storing sensitive data found during enumeration without safeguards.

---

## 15. Subdomain Enumeration Checklist (For Web Pentesters)

- [ ] Scope document prepared and reviewed.
- [ ] In-scope and out-of-scope subdomains explicitly listed.
- [ ] Root domain and brand variations identified.
- [ ] Passive enumeration completed (CT logs, passive DNS, OSINT, archives).
- [ ] Active brute-force completed within rate limits.
- [ ] Permutations and alterations tested.
- [ ] Recursive enumeration performed.
- [ ] Wildcard DNS detected and filtered.
- [ ] Zone transfer tested on authoritative nameservers.
- [ ] DNS record types enumerated (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SOA`, `SRV`, `CAA`).
- [ ] Dangling CNAMEs and takeover candidates identified.
- [ ] Live hosts and web ports probed within scope.
- [ ] TLS certificates inspected (SANs, issuer, expiry).
- [ ] Technology fingerprints recorded (headers, cookies, JS, favicon).
- [ ] CDN/WAF detected and origin exposure checked (non-intrusively).
- [ ] Robots.txt, sitemap.xml, security.txt reviewed.
- [ ] Results deduplicated, validated, and scope-checked.
- [ ] Subdomain inventory documented with source and confidence.
- [ ] Next-phase plan and handoff notes prepared.

---

## 16. Subdomain Enumeration-to-Testing Handoff

Good subdomain enumeration directly feeds the next phase of testing:

- **Authentication endpoints:** Credential testing, session analysis, MFA bypass checks.
- **API endpoints:** BOLA/IDOR, mass assignment, rate limit testing.
- **Admin panels / staging hosts:** Access control, default credentials, exposed debug features.
- **Technology stack:** Targeted CVE research and configuration review.
- **Takeover candidates:** Verify and report dangling CNAMEs safely.
- **Cloud/CDN exposure:** Cache poisoning, origin bypass, storage misconfig checks.

### Handoff Breakdown

- **Hypothesis-driven testing:** Each discovered subdomain should map to a test hypothesis (e.g., "staging API lacks auth").
- **Prioritization matrix:** Rank assets by exposure, sensitivity, and technology risk.
- **Documentation continuity:** Pass the subdomain inventory and notes to the exploitation phase to avoid duplicate work.
- **Scope re-check:** Before active testing, re-verify that each subdomain is still in scope.

---

## 17. Final Note

Subdomain enumeration is not about collecting the largest list—it is about building an accurate, in-scope, well-documented map of the target's subdomain attack surface so that subsequent testing is precise, lawful, and effective.
