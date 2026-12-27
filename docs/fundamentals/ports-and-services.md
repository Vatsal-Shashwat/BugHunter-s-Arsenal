# Ports and Services: Beginner to Advanced (For Cybersecurity Engineers & Web Pentesters)

> **Note:** Yeh document Ports and Services ko beginner level se lekar advanced cybersecurity aur web pentesting level tak cover karta hai. Har concept, TCP/UDP mechanics, port ranges, service banners, scanning methodologies, Nmap mastery, web-specific ports, firewall/WAF evasion, false-positive handling, aur documentation isi Markdown file ke andar explain kiya gaya hai.

---

## 1. What are Ports and Services? (Beginner)

In computer networking, a **port** is a logical communication endpoint that identifies a specific process or service running on a host.

A **service** is a program or daemon listening on a port to provide functionality (e.g., web server on port 80, SSH on port 22, DNS on port 53).

**Analogy:** An IP address is like a building's street address; a port number is like an apartment number. A service is the person living in that apartment answering the door.

**Why it matters in Cybersecurity & Pentesting:**
- Every open port is a potential entry point.
- Services expose banners, versions, and misconfigurations.
- Identifying running services reveals the attack surface and guides vulnerability testing.
- Exposed management/database ports (e.g., 3306, 5432, 6379, 22) often lead to high-impact findings.
- Port scanning is a core phase of reconnaissance and network assessment.

**Hinglish:** Port ek darwaza hai aur service us darwaze ke peeche chalne wala program. Open port matlab host pe koi service sun rahi hai—jise pentester test kar sakta hai.

---

## 2. How Ports Work (Transport Layer Mechanics)

### 2.1 TCP (Transmission Control Protocol)
- Connection-oriented, reliable, ordered.
- Uses 3-way handshake: `SYN → SYN-ACK → ACK`.
- Connection termination: `FIN`, `RST`.
- Used by HTTP/1.1, HTTP/2, SSH, SMTP, FTP, databases.

**TCP Flags (for pentesters):**
- `SYN`: Initiate connection.
- `ACK`: Acknowledge.
- `FIN`: Graceful close.
- `RST`: Reset/abort connection.
- `PSH`: Push data immediately.
- `URG`: Urgent data.

**Scanning relevance:**
- `SYN` scan (`-sS`): Half-open, stealthier.
- `Connect` scan (`-sT`): Full TCP handshake, logged by application.
- `FIN`/`XMAS`/`NULL` scans: Evasion techniques on some firewalls.

### 2.2 UDP (User Datagram Protocol)
- Connectionless, unreliable, faster.
- No handshake; no guarantee of delivery.
- Used by DNS (53), SNMP (161), DHCP (67/68), NTP (123), QUIC/HTTP3 (443/udp).

**Scanning relevance:**
- UDP scans are slow and noisy; rely on ICMP "port unreachable" or lack of response.
- Common open UDP services: DNS, SNMP, NTP, TFTP, IKE.

### 2.3 Port States (Nmap Terminology)
- **open:** Service is listening and accepting connections.
- **closed:** No service listening, but host is reachable (RST response).
- **filtered:** Firewall dropping probes; no response or ICMP admin prohibited.
- **unfiltered:** Reachable but state unknown (ACK scan).
- **open|filtered:** Ambiguous (common in UDP scans).

### 2.4 Connection Lifecycle (for Service Interaction)
1. Client sends SYN to target port.
2. Server responds SYN-ACK if open.
3. Client sends ACK; connection established.
4. Application data exchanged (banner, HTTP request, etc.).
5. Connection closed gracefully or reset.

**Pentester Note:** Understanding flags and states helps interpret scan output and craft evasion techniques.

---

## 3. Port Number Ranges & Categories

### 3.1 Well-Known Ports (0–1023)
- Assigned by IANA to common protocols.
- Usually require root privileges to bind.

**Examples:**
- 20/21: FTP (data/control)
- 22: SSH
- 23: Telnet (insecure)
- 25: SMTP
- 53: DNS
- 67/68: DHCP
- 69: TFTP
- 80: HTTP
- 110: POP3
- 123: NTP
- 143: IMAP
- 161: SNMP
- 389: LDAP
- 443: HTTPS
- 445: SMB
- 465/587: SMTPS/Submission
- 514: Syslog
- 636: LDAPS
- 993/995: IMAPS/POP3S

### 3.2 Registered Ports (1024–49151)
- Assigned to user processes and common applications.

**Examples:**
- 1433: MSSQL
- 1521: Oracle
- 2049: NFS
- 2375/2376: Docker API (HTTP/HTTPS)
- 3000: Node.js / Grafana / dev servers
- 3306: MySQL
- 3389: RDP
- 4444: Metasploit default listener (often abused)
- 5000: Flask / Docker registry / dev servers
- 5432: PostgreSQL
- 5601: Kibana
- 6379: Redis
- 8080: HTTP alternate / Tomcat / proxies
- 8443: HTTPS alternate
- 9000: PHP-FPM / Portainer / SonarQube
- 9090: Prometheus / Cockpit
- 9200/9300: Elasticsearch
- 11211: Memcached
- 27017: MongoDB

### 3.3 Dynamic / Ephemeral Ports (49152–65535)
- Temporary ports used by clients for outbound connections.
- Not typically scanned as service ports, but useful for understanding connection behavior.

---

## 4. Critical Ports & Services for Web Pentesters

### 4.1 Web Ports
- **80/tcp:** HTTP
- **443/tcp:** HTTPS
- **8080, 8443:** Alternate HTTP/HTTPS (proxies, Tomcat, Jenkins, admin panels)
- **8000, 3000, 5000, 9000:** Dev servers, APIs, dashboards
- **443/udp:** HTTP/3 (QUIC)

### 4.2 Management & Remote Access
- **22/tcp:** SSH (brute-force, key misuse, weak configs)
- **23/tcp:** Telnet (plaintext credentials—high risk if open)
- **3389/tcp:** RDP (brute-force, BlueKeep-style vulns)
- **5985/5986/tcp:** WinRM
- **5900/tcp:** VNC (often weak/no auth)

### 4.3 Databases & Data Stores
- **3306/tcp:** MySQL
- **5432/tcp:** PostgreSQL
- **1433/tcp:** MSSQL
- **1521/tcp:** Oracle
- **6379/tcp:** Redis (often unauthenticated)
- **27017/tcp:** MongoDB (often unauthenticated)
- **9200/tcp:** Elasticsearch (often unauthenticated)
- **11211/tcp/udp:** Memcached (amplification, data exposure)

**Pentester Note:** Exposed database ports on the internet are high-severity findings. Test for default/weak credentials and unauthenticated access only within scope.

### 4.4 File & Directory Services
- **445/tcp:** SMB (EternalBlue, share enumeration)
- **139/tcp:** NetBIOS
- **2049/tcp:** NFS (misconfigured exports)
- **21/tcp:** FTP (anonymous login, plaintext)

### 4.5 Mail Services
- **25/tcp:** SMTP (open relay, user enumeration)
- **110/995:** POP3/POP3S
- **143/993:** IMAP/IMAPS
- **465/587:** SMTPS/Submission

### 4.6 DNS & Infrastructure
- **53/tcp/udp:** DNS (zone transfer, recursion)
- **123/udp:** NTP (amplification, time spoofing)
- **161/udp:** SNMP (default community strings)
- **389/636:** LDAP/LDAPS (anonymous bind, injection)
- **88/tcp:** Kerberos

### 4.7 Container & Orchestration
- **2375/tcp:** Docker API (unauthenticated = RCE)
- **2376/tcp:** Docker API over TLS
- **6443/tcp:** Kubernetes API server
- **10250/tcp:** Kubelet API
- **2379/2380/tcp:** etcd (cluster data exposure)

### 4.8 Cloud & Proxy Ports
- **3128, 8080, 8888:** HTTP proxies
- **1080:** SOCKS proxy
- **8443:** Alternate HTTPS
- **5000/5001:** Docker registry / Synology DSM

---

## 5. Service Identification & Banner Grabbing

### 5.1 Why Identify Services?
- Open port alone is not enough; need to know the service, version, and configuration.
- Version info maps to CVEs and known misconfigurations.

### 5.2 Banner Grabbing Techniques
- **Active:** Connect to service and read banner (e.g., `nc`, `telnet`, `curl -I`).
- **Passive:** Inspect responses from normal requests (HTTP headers, TLS certs).
- **Service probes:** Nmap `-sV` uses probes to identify service/version.

### 5.3 Banner Grabbing Examples

```bash
# HTTP headers
curl -sI http://target.com

# Raw banner grab with netcat
nc -nv target.com 22
nc -nv target.com 25

# TLS certificate info
openssl s_client -connect target.com:443 -servername target.com </dev/null 2>/dev/null | openssl x509 -noout -text

# Nmap service/version detection (authorized only)
nmap -sV -p 22,80,443 target.com
```

### 5.4 Version Mapping to Vulnerabilities
- Compare banners/versions with CVE databases (NVD, Exploit-DB).
- Check default credentials and known misconfigurations for identified services.

---

## 6. Port Scanning Methodology (Beginner to Advanced)

### 6.1 Scan Types (Nmap)

| Scan Type | Flag | Description | Use Case |
| :--- | :--- | :--- | :--- |
| TCP SYN (half-open) | `-sS` | Stealthier; no full handshake | Default for authorized scans |
| TCP Connect | `-sT` | Full handshake; logged by app | When raw sockets unavailable |
| UDP | `-sU` | Slow; relies on ICMP/unreachable | DNS, SNMP, NTP, TFTP |
| FIN | `-sF` | Evasion; FIN flag only | Legacy firewalls |
| XMAS | `-sX` | Evasion; FIN+PSH+URG | Legacy firewalls |
| NULL | `-sN` | Evasion; no flags | Legacy firewalls |
| ACK | `-sA` | Firewall mapping | Determine filtered/unfiltered |
| Ping scan | `-sn` | Host discovery only | Identify live hosts |

### 6.2 Timing Templates (`-T0` to `-T5`)
- `-T0` (Paranoid): Very slow, IDS evasion.
- `-T1` (Sneaky): Slow.
- `-T2` (Polite): Less bandwidth.
- `-T3` (Normal): Default.
- `-T4` (Aggressive): Faster; common for authorized labs.
- `-T5` (Insane): Very fast; may miss ports or trigger IDS.

**Pentester Note:** Use `-T2`/`-T3` for production/authorized targets; `-T4` in labs.

### 6.3 Port Selection Strategies
- Start with top 100/1000 ports.
- Then full 65535 scan if in scope and rate limits allow.
- Use `--top-ports 100`, `-p-`, `-p 1-1000`, `-p 80,443,8080`.

### 6.4 Host Discovery
- `-sn` ping scan (ICMP, ARP, TCP SYN/ACK depending on privilege).
- `-Pn` skip host discovery (treat all as up) when ICMP blocked.
- ARP scan for local networks.

### 6.5 Service/Version Detection
- `-sV` probes services to identify version.
- `--version-intensity 0–9` controls probe aggressiveness.
- Combine with `-sC` (default scripts) for safe checks.

### 6.6 OS Detection
- `-O` attempts OS fingerprinting.
- Requires privileges; noisy; only if authorized.

### 6.7 Nmap Commands Reference

```bash
# Quick top ports scan
nmap -sS --top-ports 100 target.com

# Full TCP scan with service detection
nmap -sS -sV -p- target.com -oA full_tcp

# UDP top ports
nmap -sU --top-ports 50 target.com -oA udp_top

# Host discovery only
nmap -sn 10.0.0.0/24

# Skip ping, scan specific ports
nmap -Pn -p 80,443,8080,8443 target.com

# Service detection + default scripts
nmap -sV -sC -p 80,443,22 target.com
```

---

## 7. Advanced Scanning Techniques

### 7.1 Firewall & IDS Evasion
- Fragment packets: `-f`, `--mtu`.
- Decoys: `-D RND:10`.
- Spoof source port: `--source-port 53`.
- Randomize host order: `--randomize-hosts`.
- Slow timing: `-T1`/`-T2`.
- Use `--data-length` to alter packet size.

**Note:** Evasion is only for authorized assessments; never use to bypass unauthorized controls.

### 7.2 Idle Scan (`-sI`)
- Uses a zombie host to scan target without revealing scanner IP.
- Requires a suitable idle host with predictable IP ID.

### 7.3 FTP Bounce Scan (`-b`)
- Legacy FTP server abuse to scan other hosts.
- Rare; mostly historical.

### 7.4 Service Version Intensity & Probes
- Adjust `--version-intensity` to balance speed/accuracy.
- Use `--script` for targeted NSE scripts (e.g., `http-title`, `ssl-enum-ciphers`).

### 7.5 NSE (Nmap Scripting Engine)
- Safe scripts for banners, titles, TLS, DNS, SMB, etc.
- Categories: `default`, `safe`, `discovery`, `auth`, `vuln`.
- Use `vuln` scripts only with explicit authorization.

**NSE Commands Reference:**

```bash
# Default safe scripts
nmap -sV -sC target.com

# Specific NSE scripts
nmap --script http-title,http-headers -p 80,443 target.com
nmap --script ssl-enum-ciphers -p 443 target.com
nmap --script smb-enum-shares -p 445 target.com

# Vuln category (authorized only)
nmap --script vuln -p 80,443 target.com
```

### 7.6 Masscan & Zmap
- High-speed scanners for large ranges; noisy.
- Use only when scope and rate limits allow.
- Combine with Nmap for service detection on discovered ports.

**Masscan Commands Reference:**

```bash
masscan -p80,443 10.0.0.0/24 --rate=1000
```

---

## 8. Web-Specific Port & Service Testing

### 8.1 HTTP/HTTPS on Non-Standard Ports
- Check 8080, 8443, 8000, 3000, 5000, 9000 for alternate web apps.
- Look for admin panels, dev servers, proxies, dashboards.

### 8.2 Reverse Proxy & Load Balancer Ports
- 80/443 often terminate at proxy; backend ports may be exposed internally.
- Test `X-Forwarded-For`, `Host` header behavior.

### 8.3 Database Port Exposure
- Exposed 3306/5432/6379/27017/9200 are high severity.
- Test for default/weak credentials and unauthenticated access only within scope.

### 8.4 Management Interfaces
- 2375 (Docker API), 6443 (K8s API), 10250 (Kubelet), 9000 (Portainer), 9090 (Prometheus/Cockpit).
- Often lack auth or expose sensitive data.

### 8.5 WebSocket & gRPC Ports
- WebSockets often on 80/443 but may be on alternate ports.
- gRPC typically on 443/50051; HTTP/2-based.

---

## 9. Service Enumeration Deep Dive

### 9.1 SSH (22/tcp)
- Banner grab: `nc target.com 22`.
- Check supported auth methods, version, weak configs.

### 9.2 HTTP/HTTPS (80/443)
- Headers, titles, TLS info, robots.txt, sitemap.xml.
- `whatweb`, `httpx`, `curl`.

### 9.3 SMB (445/tcp)
- Share enumeration, null sessions, SMB version.
- NSE: `smb-enum-shares`, `smb-os-discovery`.

### 9.4 DNS (53/tcp/udp)
- Zone transfer (`AXFR`), recursion check, version.bind.

### 9.5 SMTP (25/465/587)
- Banner, VRFY/EXPN, open relay checks (authorized only).

### 9.6 SNMP (161/udp)
- Default community strings (`public`, `private`), system info enumeration.

### 9.7 Redis (6379/tcp)
- Unauthenticated access, `INFO`, `CONFIG GET`, key enumeration.

### 9.8 Elasticsearch (9200/tcp)
- Unauthenticated indices, cluster info, data exposure.

### 9.9 Docker API (2375/tcp)
- Unauthenticated API = container creation / RCE (authorized testing only).

---

## 10. False Positives & Result Validation

### 10.1 Open|Filtered States
- UDP scans often return `open|filtered`; confirm with service-specific probes.

### 10.2 Firewall Behavior
- Filtered ports may drop probes silently; absence of response is not proof of closed.

### 10.3 Rate-Limiting & IDS
- Aggressive scans may trigger IDS or rate limits, causing missed ports.
- Retry with different timing or source.

### 10.4 Banner Spoofing
- Some services return fake banners (honeypots, WAFs).
- Cross-validate with multiple probes and TLS certs.

### 10.5 Shared IPs / CDN
- Multiple services behind CDN/proxy; port scans may hit edge, not origin.

---

## 11. Organizing Findings & Service Inventory

### 11.1 Service Inventory Fields
- Hostname / IP
- Port / protocol
- Service name / version
- Banner / TLS info
- Technology stack
- Scope status
- Source of discovery
- Confidence level
- Notes (default creds, misconfig, potential CVE)

### 11.2 Service Inventory Template

| Host | IP | Port | Protocol | Service | Version/Banner | Scope | Confidence | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `target.com` | `1.2.3.4` | 443 | TCP | HTTPS | nginx 1.18 | In-scope | Confirmed | TLS 1.2, CSP missing |
| `db.target.com` | `5.6.7.8` | 3306 | TCP | MySQL | 5.7.30 | In-scope | Confirmed | Exposed DB port |
| `target.com` | `1.2.3.4` | 6379 | TCP | Redis | 6.0.9 | Unknown | Likely | Check auth (scope) |

### 11.3 Documentation Practices
- Record exact commands, timestamps, and raw outputs.
- Deduplicate results across scanners.
- Tag by severity/risk relevance.
- Maintain unknowns and follow-ups.

### 11.4 Data Hygiene & Ethics
- Do not store credentials or sensitive data accidentally discovered.
- Redact secrets in reports.
- Follow responsible disclosure and scope rules.
- Securely delete scan data after engagement if required.

---

## 12. Automation & Tooling Reference

| Category | Tools |
| :--- | :--- |
| Port scanning | `nmap`, `masscan`, `zmap` (authorized only) |
| Service detection | `nmap -sV`, `nc`, `openssl`, `curl` |
| Web probing | `httpx`, `whatweb`, `curl` |
| TLS inspection | `openssl s_client`, `testssl.sh`, `sslscan` |
| NSE scripts | `nmap --script` |
| Vulnerability scanning | `nuclei`, `nikto` (authorized only) |
| Banner grabbing | `nc`, `telnet`, `curl -I` |
| Note-taking | Obsidian, Notion, Markdown tables |

### Tool Usage Breakdown

- **`nmap`:** Core port scanner with service detection and NSE scripts.
- **`masscan` / `zmap`:** High-speed scans for large ranges (rate-limited, authorized only).
- **`nc` / `telnet`:** Manual banner grabbing and service interaction.
- **`openssl s_client` / `testssl.sh` / `sslscan`:** TLS certificate and cipher inspection.
- **`httpx` / `whatweb` / `curl`:** Web service probing and fingerprinting.
- **`nuclei` / `nikto`:** Template/known-issue scanning (authorized only).

---

## 13. Common Pitfalls & False Positives

- Treating `open|filtered` as definitively open.
- Assuming absence of response means closed port.
- Running aggressive scans on production without authorization.
- Ignoring rate limits and triggering IDS/DoS.
- Not validating service versions via multiple probes.
- Confusing CDN edge IPs with origin services.
- Storing credentials or sensitive data found during scanning.
- Not recording exact commands and timestamps for reproducibility.

---

## 14. Ports & Services Checklist (For Web Pentesters)

- [ ] Scope document reviewed; authorized IPs/ports confirmed.
- [ ] Host discovery completed (ping/ARP/TCP SYN).
- [ ] Top TCP ports scanned; full scan if in scope.
- [ ] Top UDP ports scanned if relevant.
- [ ] Service/version detection completed (`-sV`).
- [ ] Banner grabbing performed for key services.
- [ ] TLS certificates inspected for web ports.
- [ ] Web-specific ports checked (8080, 8443, 8000, 3000, 5000, 9000).
- [ ] Management/database ports checked within scope.
- [ ] Default credentials/misconfigs noted for identified services.
- [ ] NSE safe scripts run where appropriate.
- [ ] False positives validated (`open|filtered`, banner spoofing).
- [ ] Results deduplicated and organized into service inventory.
- [ ] Scope compliance confirmed for all findings.
- [ ] Next-phase plan and handoff notes prepared.

---

## 15. Ports & Services-to-Testing Handoff

Good port and service discovery directly feeds the next phase of testing:

- **Web services:** Endpoint discovery, auth testing, tech-specific CVEs.
- **Database services:** Default creds, unauthenticated access (within scope).
- **Management interfaces:** Auth bypass, exposed dashboards, default creds.
- **Mail services:** Open relay, user enumeration (authorized only).
- **Container/K8s APIs:** Unauthenticated access, misconfigurations.

### Handoff Breakdown

- **Hypothesis-driven testing:** Each service maps to a test hypothesis (e.g., "Redis on 6379 may be unauthenticated").
- **Prioritization matrix:** Rank by exposure, sensitivity, and known vulnerability likelihood.
- **Documentation continuity:** Pass service inventory to exploitation phase.
- **Scope re-check:** Re-verify each port/service is in scope before active testing.

---

## 16. Final Note

Ports and services are the doors and rooms of a target's infrastructure. Accurate discovery and verification—not blind scanning—is what makes subsequent testing precise, lawful, and effective.
