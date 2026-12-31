# Reconnaissance Checklist

*Bug Hunter's Arsenal | Web Security Module*

Recon isn't about blindly collecting as many assets as possible. It's about actually understanding the target's attack surface, spotting meaningful exposure, and setting yourself up for controlled security testing.

> **Important:** Discovery does not equal vulnerability. An exposed service, endpoint, parameter, or technology is just a lead—not an automatic security issue.

---

## 1. Scope & Rules of Engagement

### 1.1 Program Documentation
- [ ] Read the complete bug bounty program policy.
- [ ] Note the program owner and authorized testing boundaries.
- [ ] Record when the program policy was last updated.
- [ ] List all explicitly in-scope assets.
- [ ] List all explicitly out-of-scope assets.
- [ ] Check wildcard scope definitions.
- [ ] Confirm whether subdomains are included automatically.
- [ ] Note permitted testing methods.
- [ ] Note prohibited testing methods.
- [ ] Check automated scanning restrictions.
- [ ] Check request-rate and concurrency limits.
- [ ] Check authentication requirements.
- [ ] Confirm whether multiple test accounts are allowed.
- [ ] Understand third-party service restrictions.
- [ ] Check data-access and privacy requirements.
- [ ] Review vulnerability submission requirements.
- [ ] Check duplicate-report and known-issue policies.

### 1.2 Scope Documentation
- [ ] Create an in-scope asset inventory.
- [ ] Create an out-of-scope asset inventory.
- [ ] Record allowed domains and IP ranges.
- [ ] Record allowed mobile applications and API endpoints.
- [ ] Record permitted environments (production, staging, development).
- [ ] Note special restrictions for sensitive endpoints.
- [ ] Keep a list of approved testing accounts.
- [ ] Save a local copy of the program policy for reference.

### 1.3 Stop Conditions
- [ ] Stop if testing causes unexpected service disruption.
- [ ] Stop if sensitive personal information is encountered.
- [ ] Stop if an asset's ownership or authorization is unclear.
- [ ] Stop if testing reaches a third-party environment.
- [ ] Stop if a testing restriction is hit.
- [ ] Report unexpected exposure through the proper program channel.

---

## 2. Passive Reconnaissance

Passive recon means collecting publicly available information without intentionally sending testing requests to the target. Keep in mind that some third-party platforms may still log your searches.

### 2.1 Domain Intelligence
- [ ] WHOIS information.
- [ ] Registrar details.
- [ ] Domain creation and expiry dates.
- [ ] Historical WHOIS records.
- [ ] Domain ownership changes.
- [ ] Nameserver information.
- [ ] Registrar and DNS provider identification.
- [ ] Related domains and brand domains.
- [ ] Publicly documented domain relationships.

**Useful resources:** ICANN Lookup, SecurityTrails, ViewDNS, DNSDumpster

### 2.2 Passive DNS & Subdomain Discovery
- [ ] Certificate Transparency logs.
- [ ] Historical DNS records.
- [ ] Passive DNS databases.
- [ ] Public subdomain datasets.
- [ ] Publicly indexed hostnames.
- [ ] Historical subdomain records.
- [ ] Flag potentially retired hostnames.
- [ ] Note naming conventions.
- [ ] Spot development and staging hostname references.

**Tools:** crt.sh, Amass (passive mode), Subfinder, VirusTotal, Censys, Shodan

### 2.3 Search Engine Intelligence
- [ ] Search indexed target domains.
- [ ] Look for publicly indexed login portals.
- [ ] Find documentation pages.
- [ ] Find public API documentation.
- [ ] Look for exposed directory listings.
- [ ] Spot publicly indexed config references.
- [ ] Find old or abandoned website references.
- [ ] Look for public backup-file references.
- [ ] Find publicly accessible technical documents.

**Search operators:**
- `site:example.com`
- `site:example.com filetype:pdf`
- `site:example.com inurl:api`
- `site:example.com intitle:documentation`

*Do not access or use exposed credentials or private information discovered through search results.*

### 2.4 Public Code Intelligence
- [ ] Search official GitHub repositories.
- [ ] Search official GitLab repositories.
- [ ] Note publicly documented API endpoints.
- [ ] Look for references to internal hostnames.
- [ ] Spot technology and framework hints.
- [ ] Check public configuration examples.
- [ ] Review historical repository changes.
- [ ] Flag accidentally published sensitive information without attempting to use it.
- [ ] Check whether repositories belong to the actual organization.

**Resources:** GitHub Search, GitLab Search, Public repository history

### 2.5 Historical Web Intelligence
- [ ] Review historical website snapshots.
- [ ] Find old application paths.
- [ ] Find removed public pages.
- [ ] Pull historical API documentation.
- [ ] Check old JavaScript references.
- [ ] Spot deprecated application versions.
- [ ] Compare historical and current application structure.
- [ ] Note publicly documented technology changes.

**Resources:** Wayback Machine, URLScan.io, Common Crawl

### 2.6 Organization & Technology Intelligence
- [ ] Publicly documented technology stack.
- [ ] Frontend frameworks.
- [ ] Backend frameworks.
- [ ] CDN providers.
- [ ] Cloud providers.
- [ ] Authentication providers.
- [ ] Publicly documented integrations.
- [ ] Public job descriptions for technology hints.
- [ ] Engineering blogs.
- [ ] Public technical documentation.

---

## 3. Active Reconnaissance

Direct interaction must stay strictly within authorized scope and respect the program's request-volume limits.

### 3.1 DNS Enumeration
- [ ] Resolve authorized domain records.
- [ ] A records.
- [ ] AAAA records.
- [ ] CNAME records.
- [ ] MX records.
- [ ] NS records.
- [ ] TXT records.
- [ ] CAA records.
- [ ] DNSSEC status.
- [ ] Inconsistent DNS records.
- [ ] Stale DNS references.
- [ ] Zone-transfer exposure (only when explicitly permitted).

**Tools:** dig, dnsx, nslookup, host

### 3.2 Subdomain Validation
- [ ] Validate discovered hostnames.
- [ ] Remove duplicates.
- [ ] Resolving vs non-resolving hostnames.
- [ ] Redirecting hostnames.
- [ ] HTTP and HTTPS availability.
- [ ] Spot staging and development environments.
- [ ] Flag potentially abandoned hostnames.
- [ ] Verify asset ownership before further testing.

**Tools:** httpx, dnsx, Subfinder

### 3.3 Web Technology Fingerprinting
- [ ] Web server technology.
- [ ] Frontend frameworks.
- [ ] Backend technologies (where publicly observable).
- [ ] CMS platforms.
- [ ] CDN and reverse proxy.
- [ ] Application frameworks.
- [ ] Publicly exposed version information.
- [ ] Security-related response headers.
- [ ] Record fingerprints with confidence levels.

**Tools:** Wappalyzer, WhatWeb, httpx

### 3.4 HTTP & HTTPS Inspection
- [ ] HTTP response headers.
- [ ] HTTPS availability.
- [ ] HTTP-to-HTTPS redirection.
- [ ] TLS certificate validity.
- [ ] Certificate expiration.
- [ ] Subject Alternative Names.
- [ ] TLS configuration.
- [ ] HSTS implementation.
- [ ] CSP headers.
- [ ] Cookie security attributes.
- [ ] Inconsistent security configurations.

**Tools:** curl, OpenSSL, testssl.sh (where permitted)

### 3.5 Public Web Resources
- [ ] `robots.txt`
- [ ] `sitemap.xml`
- [ ] `security.txt`
- [ ] `humans.txt`
- [ ] Public documentation directories.
- [ ] Publicly accessible changelogs.
- [ ] Public status pages.
- [ ] Publicly accessible API specifications.

### 3.6 Directory & Endpoint Discovery
- [ ] Publicly accessible application paths.
- [ ] Documented endpoints.
- [ ] Public static resources.
- [ ] Application-specific directories.
- [ ] Publicly accessible administrative interfaces.
- [ ] Old application routes.
- [ ] Publicly documented upload functionality.
- [ ] Record response status and redirect behaviour.
- [ ] Respect automation restrictions and rate limits.

**Tools:** ffuf, Gobuster, feroxbuster (only where permitted), Katana

### 3.7 Parameter Discovery
- [ ] URL query parameters.
- [ ] Form parameters.
- [ ] Documented API parameters.
- [ ] JSON request fields.
- [ ] Pagination parameters.
- [ ] Filtering and sorting parameters.
- [ ] File-related parameters.
- [ ] Parameters used in redirects.
- [ ] Deduplicate parameter names.
- [ ] Maintain an endpoint-to-parameter mapping.

**Tools:** Arjun, ParamSpider, Burp Suite

---

## 4. Application & API Attack Surface Mapping

### 4.1 Application Mapping
- [ ] Application entry points.
- [ ] Login and registration functionality.
- [ ] Password recovery functionality.
- [ ] Account management functionality.
- [ ] User profile functionality.
- [ ] Search functionality.
- [ ] Upload and download functionality.
- [ ] Payment-related interfaces.
- [ ] Administrative interfaces.
- [ ] User-to-user interaction features.
- [ ] Multi-tenant functionality.
- [ ] Role-based functionality.

### 4.2 API Discovery
- [ ] REST API endpoints.
- [ ] GraphQL endpoints.
- [ ] WebSocket endpoints.
- [ ] API versioning.
- [ ] Publicly documented API specifications.
- [ ] Swagger/OpenAPI documentation.
- [ ] Public Postman collections.
- [ ] Authentication requirements.
- [ ] API response formats.
- [ ] Pagination and filtering behaviour.
- [ ] Deprecated API versions.
- [ ] Map endpoints to their respective applications.

### 4.3 Authentication Surface
- [ ] Authentication methods.
- [ ] OAuth/OIDC integrations.
- [ ] SSO integrations.
- [ ] MFA availability.
- [ ] Session-management mechanisms.
- [ ] Password-reset workflows.
- [ ] Account recovery workflows.
- [ ] Logout functionality.
- [ ] Authentication-related API endpoints.
- [ ] Document authentication boundaries.

### 4.4 Access Control Mapping
- [ ] User roles.
- [ ] Administrator roles.
- [ ] Tenant boundaries.
- [ ] Publicly accessible resources.
- [ ] User-owned resources.
- [ ] Role-specific functionality.
- [ ] Test functionality with authorized accounts.
- [ ] Record expected access restrictions.

---

## 5. JavaScript & Frontend Intelligence

### 5.1 JavaScript Discovery
- [ ] Publicly referenced JavaScript files.
- [ ] External JavaScript dependencies.
- [ ] Application bundles.
- [ ] Source maps.
- [ ] Publicly documented API references.
- [ ] Frontend route definitions.
- [ ] Environment references.
- [ ] Hardcoded non-sensitive configuration.
- [ ] Deprecated dependencies.
- [ ] Publicly disclosed library versions.

### 5.2 Frontend Analysis
- [ ] Client-side routing.
- [ ] Frontend API communication.
- [ ] Authentication-related frontend logic.
- [ ] Feature flags.
- [ ] Publicly visible environment settings.
- [ ] Application configuration files.
- [ ] Exposed internal URL references.
- [ ] Publicly accessible source maps.

**Tools:** LinkFinder, JSleak, Katana, Browser Developer Tools

*Never use discovered credentials or tokens. Document the potential exposure and follow the program's reporting policy.*

---

## 6. Cloud & Infrastructure Intelligence

### 6.1 Cloud Provider Identification
- [ ] Publicly observable cloud providers.
- [ ] Cloud-hosted application components.
- [ ] CDN infrastructure.
- [ ] Object-storage references.
- [ ] Publicly documented cloud integrations.
- [ ] Cloud-related DNS records.
- [ ] Map cloud-hosted assets to authorized ownership.

### 6.2 Storage Exposure Review
- [ ] Documented storage endpoints.
- [ ] Publicly accessible storage configuration info.
- [ ] References to S3, Azure Blob, and GCS.
- [ ] Verify whether discovered storage belongs to the program.
- [ ] Note potential access-control misconfiguration.
- [ ] Avoid accessing private objects or modifying storage contents.

### 6.3 Infrastructure Mapping
- [ ] Known reverse proxies.
- [ ] CDN services.
- [ ] Publicly exposed service banners.
- [ ] Infrastructure dependencies.
- [ ] Publicly documented service relationships.
- [ ] IPv4 and IPv6 coverage.
- [ ] Potential shared hosting infrastructure.
- [ ] Avoid treating shared IP ownership as proof of scope.

---

## 7. Email & Domain Security Intelligence

### 7.1 Email Security Records
- [ ] SPF records.
- [ ] DMARC records.
- [ ] DKIM configuration (where publicly documented).
- [ ] Mail providers.
- [ ] MX records.
- [ ] Subdomain email configurations.
- [ ] Inconsistencies in email authentication policies.

### 7.2 Domain Security
- [ ] CAA records.
- [ ] DNSSEC configuration.
- [ ] Certificate issuance information.
- [ ] Potentially abandoned DNS references.
- [ ] Suspicious domain configuration patterns.

---

## 8. Mobile Application Reconnaissance

*Only perform this section when the mobile application is explicitly included in scope.*

### 8.1 Application Intelligence
- [ ] Official Android application.
- [ ] Official iOS application.
- [ ] Application version.
- [ ] Package or bundle identifier.
- [ ] Publicly documented API dependencies.
- [ ] Authentication integrations.
- [ ] Third-party SDKs.
- [ ] Deep-link configurations.

### 8.2 Static Analysis
- [ ] Application manifest.
- [ ] Permissions.
- [ ] Exported components.
- [ ] Network security configuration.
- [ ] Hardcoded non-sensitive configuration.
- [ ] Embedded endpoint references.
- [ ] Dependency versions.
- [ ] Potentially insecure configurations.

**Tools:** JADX, MobSF, APKTool

---

## 9. Asset Organization & Attack Surface Inventory

### 9.1 Asset Normalization
- [ ] Normalize hostname formats.
- [ ] Remove duplicates.
- [ ] Separate domains and subdomains.
- [ ] Separate IP addresses and hostnames.
- [ ] Categorize web applications and APIs.
- [ ] Categorize production and non-production environments.
- [ ] Record asset ownership confidence.
- [ ] Record scope status.
- [ ] Maintain historical discovery dates.

### 9.2 Asset Classification

Classify each discovered asset:
- [ ] Main website.
- [ ] Authentication portal.
- [ ] API endpoint.
- [ ] Administrative interface.
- [ ] Development environment.
- [ ] Staging environment.
- [ ] Documentation portal.
- [ ] Static asset host.
- [ ] Cloud-hosted application.
- [ ] Mobile application backend.
- [ ] Third-party dependency.
- [ ] Unknown / requires verification.

### 9.3 Asset Metadata

For every validated asset, record:
- [ ] Hostname.
- [ ] IP address (if relevant).
- [ ] HTTP/HTTPS availability.
- [ ] HTTP status.
- [ ] Technology stack.
- [ ] CDN or hosting provider.
- [ ] Application category.
- [ ] Authentication requirement.
- [ ] Scope status.
- [ ] Discovery source.
- [ ] Last verified date.
- [ ] Additional observations.

### 9.4 Visual Reconnaissance
- [ ] Capture authorized application screenshots.
- [ ] Group visually similar applications.
- [ ] Identify duplicate application interfaces.
- [ ] Identify different login portals.
- [ ] Identify development and staging interfaces.
- [ ] Maintain screenshots with timestamps.

**Tools:** Gowitness, Aquatone, EyeWitness

---

## 10. Reconnaissance Findings & Prioritization

### 10.1 Interesting Observations
- [ ] Unexpected publicly accessible resources.
- [ ] Inconsistent security headers.
- [ ] Deprecated application components.
- [ ] Publicly exposed documentation.
- [ ] Unusual application behaviour.
- [ ] Potentially abandoned assets.
- [ ] Unexpected authentication boundaries.
- [ ] Inconsistent access-control configuration.
- [ ] Potentially sensitive configuration exposure.
- [ ] Historical and current application differences.

### 10.2 Prioritization

Classify observations by:
- [ ] Scope confidence.
- [ ] Asset ownership confidence.
- [ ] Exposure level.
- [ ] Potential security impact.
- [ ] Authentication requirements.
- [ ] Business functionality.
- [ ] Reproducibility.
- [ ] Testing restrictions.

*Remember: An interesting observation is not a confirmed vulnerability.*

---

## 11. Evidence Collection & Documentation

### 11.1 Evidence Management
- [ ] Save raw reconnaissance outputs.
- [ ] Save normalized asset lists.
- [ ] Save relevant screenshots.
- [ ] Record discovery timestamps.
- [ ] Record the source of each observation.
- [ ] Maintain original unmodified outputs.
- [ ] Keep testing notes.
- [ ] Remove unnecessary sensitive information from reports.
- [ ] Protect test-account information.
- [ ] Avoid storing exposed personal information unnecessarily.

### 11.2 Finding Documentation

For every potential security issue:
- [ ] Finding title.
- [ ] Affected asset.
- [ ] Affected endpoint.
- [ ] Discovery date.
- [ ] Relevant application context.
- [ ] Expected behaviour.
- [ ] Observed behaviour.
- [ ] Reproducible evidence.
- [ ] Potential impact.
- [ ] Scope confirmation.
- [ ] Testing limitations.
- [ ] Suggested remediation.

---

## 12. Reconnaissance Completion Review

Before moving to vulnerability testing:
- [ ] All discovered assets have been normalized.
- [ ] All assets have been checked against program scope.
- [ ] Unverified ownership is clearly marked.
- [ ] Duplicate assets have been removed.
- [ ] Technologies have been documented.
- [ ] Important application entry points have been mapped.
- [ ] API endpoints have been organized.
- [ ] Authentication boundaries have been documented.
- [ ] Interesting observations have been prioritized.
- [ ] Raw outputs and evidence have been saved.
- [ ] Testing restrictions have been reviewed again.
- [ ] No unauthorized third-party assets are included.
- [ ] No unresolved testing activity remains.

---

## 13. Safety & Professional Testing Principles

- [ ] Never test assets outside authorized scope.
- [ ] Never assume a wildcard authorizes third-party infrastructure.
- [ ] Never perform DoS or destructive testing.
- [ ] Never access, download, or disclose unnecessary private information.
- [ ] Never use discovered credentials.
- [ ] Never modify production data without explicit authorization.
- [ ] Never bypass program restrictions.
- [ ] Never perform intrusive automated testing without permission.
- [ ] Respect request-volume restrictions.
- [ ] Stop testing when unexpected impact occurs.
- [ ] Report findings responsibly.
- [ ] Preserve evidence without exposing sensitive information.

---

## Reconnaissance Final Output

A completed reconnaissance phase should produce:

| Deliverable | Status |
|-------------|--------|
| Scope inventory | [ ] |
| Validated asset inventory | [ ] |
| Subdomain list | [ ] |
| Technology fingerprint report | [ ] |
| API endpoint inventory | [ ] |
| Application mapping | [ ] |
| Authentication surface map | [ ] |
| Cloud infrastructure notes | [ ] |
| JavaScript intelligence notes | [ ] |
| Screenshots and evidence | [ ] |
| Prioritized observations | [ ] |
| Reconnaissance summary | [ ] |

---

## Final Principle

Reconnaissance is complete when you understand the authorized attack surface well enough to make informed testing decisions — not when your tool stops finding new results.
