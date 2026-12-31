# Reconnaissance Tools

Tools and utilities used to understand an application's publicly visible attack surface during authorized security assessments.

The goal is not to collect as much data as possible. It is to collect relevant information, verify observations, and keep the assessment organized.

## Tool Categories

### 1. DNS and Domain Information

Used to understand domain configuration and identify publicly available DNS records.

**Examples:**
- `dig`
- `nslookup`
- `whois`

**Record:**
- Domain and record type
- Resolved values
- Nameservers
- Interesting configuration details

### 2. Subdomain Discovery

Helps identify known or publicly discoverable subdomains associated with an in-scope domain.

**Examples:**
- Subfinder
- Amass

**Record:**
- Discovered subdomains
- Source of discovery
- Whether the asset is within scope
- Verification status

### 3. HTTP Service Identification

Used to understand whether a web service is responding and what basic information it exposes.

**Examples:**
- HTTPX
- cURL

**Record:**
- URL and response status
- Page title
- Redirect behavior
- Relevant response headers

### 4. Technology Identification

Helps identify technologies used by a web application.

**Examples:**
- WhatWeb
- Wappalyzer

**Record:**
- Web server
- Frameworks
- CMS
- Client-side libraries
- Other visible technologies

## Working Guidelines

1. Read the program scope before collecting information.
2. Use passive sources where practical.
3. Verify interesting observations before recording them.
4. Avoid unnecessary requests or disruptive activity.
5. Keep notes organized and remove sensitive information from shared evidence.
6. Do not treat tool output as proof of a vulnerability.

## Related Documentation

- [Recon Methodology](../../docs/reconnaissance/recon-methodology.md)
- [Asset Discovery](../../docs/reconnaissance/asset-discovery.md)
- [Subdomain Enumeration](../../docs/reconnaissance/subdomain-enumeration.md)
- [Live Host Discovery](../../docs/reconnaissance/live-host-discovery.md)
- [Technology Fingerprinting](../../docs/reconnaissance/technology-fingerprinting.md)

## Authorization

Only assess assets that you own or have explicit permission to test. Follow the program's scope, rate limits, and disclosure rules.
