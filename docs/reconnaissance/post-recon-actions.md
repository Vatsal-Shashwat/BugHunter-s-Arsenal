# Post-Recon Actions: Visual, Content, Parameter & JS Recon

Once the core reconnaissance is complete (assets, subdomains, live hosts, services, and technologies are identified), the next phase is to extract actionable attack surface. This document covers visual recon, content discovery, parameter hunting, and JavaScript analysis.

---

## 1. Visual Recon (Screenshots)

Visual recon helps quickly identify login panels, default installations, exposed dashboards, and anomalies across all live hosts.

### Recommended Tools
- **Gowitness** (Fast, headless Chrome-based)
- **Aquatone** (Classic, good for bulk screenshots)
- **EyeWitness** (Great for reporting and categorization)

### Workflow & Commands

    # Using Gowitness
    gowitness scan file -f live_hosts.txt --screenshot-path ./screenshots/

    # Using Aquatone
    cat live_hosts.txt | aquatone -out ./aquatone_output/

    # Using EyeWitness
    eyewitness --web -f live_hosts.txt -d ./eyewitness_report/

### What to Look For
- Default error pages (leaking server info, stack traces)
- Exposed admin panels / login pages
- Directory listing enabled
- Development/staging environments
- Unusual HTTP response codes (401, 403, 500)

---

## 2. Content & Directory Discovery

Fuzzing for hidden directories, backup files, config files, and unlinked endpoints.

### Recommended Tools
- **ffuf** (Fastest, highly customizable)
- **Gobuster** (Reliable, simple)
- **Dirsearch** (Feature-rich, good defaults)
- **Feroxbuster** (Recursive, fast)

### Workflow & Commands

    # ffuf - Directory fuzzing
    ffuf -u https://target.com/FUZZ -w /path/to/wordlist.txt -mc 200,204,301,302,307,401,403 -o ffuf_dir.json

    # Gobuster
    gobuster dir -u https://target.com -w /path/to/wordlist.txt -t 50 -o gobuster.txt

    # Dirsearch
    dirsearch -u https://target.com -e php,html,js,json,txt,bak -o dirsearch.txt

    # Feroxbuster (recursive)
    feroxbuster -u https://target.com -w /path/to/wordlist.txt -r -o ferox.txt

### Key Targets
- Common backup extensions: `.bak`, `.old`, `.zip`, `.tar.gz`, `.sql`
- Config files: `.env`, `config.php`, `web.config`, `robots.txt`, `sitemap.xml`
- Admin paths: `/admin`, `/backup`, `/dev`, `/staging`, `/api`
- Version control: `/.git/`, `/.svn/`, `/.hg/`

---

## 3. Parameter Discovery

Hidden parameters often expose IDORs, SSRF, XSS, and open redirects. Extracting them is critical before vulnerability hunting.

### Recommended Tools
- **Arjun** (Fast, supports GET/POST/JSON)
- **ParamSpider** (Mines parameters from web archives)
- **x8** (Rust-based, supports wordlists and reflection checks)

### Workflow & Commands

    # Arjun - GET parameters
    arjun -u "https://target.com/page" -m GET -o arjun_get.txt

    # Arjun - POST/JSON parameters
    arjun -u "https://target.com/api/endpoint" -m POST -o arjun_post.txt

    # ParamSpider - from web archives
    python3 paramspider.py --domain target.com --output params.txt

    # x8
    x8 -u "https://target.com/page" -w /path/to/params_wordlist.txt -o x8_output.txt

### Common Parameter Names to Test
- `id`, `user`, `uid`, `account`, `file`, `path`, `url`, `redirect`, `next`, `callback`, `token`, `key`, `debug`, `test`

---

## 4. JavaScript Recon

JS files frequently contain hardcoded API keys, hidden endpoints, internal paths, and sensitive logic.

### Recommended Tools
- **subjs** (Extract JS URLs from live hosts)
- **getJS** (Extract JS links from HTML)
- **LinkFinder** (Find endpoints inside JS)
- **SecretFinder** (Find secrets/API keys in JS)

### Workflow & Commands

    # Extract JS URLs
    cat live_hosts.txt | subjs > js_urls.txt

    # Find endpoints in JS
    python3 linkfinder.py -i js_urls.txt -o linkfinder_results.html

    # Find secrets/API keys
    python3 SecretFinder.py -i js_urls.txt -o secretfinder_results.html

### What to Extract
- API endpoints (`/api/v1/...`, `/graphql`)
- Hardcoded tokens / AWS keys / Firebase configs
- Internal hostnames or IPs
- Feature flags, debug routes
- Source maps (`.map` files)

---

## 5. Automation & Chaining

Chain the above steps into a single workflow to avoid manual repetition.

    # Example flow
    # 1. Live hosts -> Screenshots
    gowitness scan file -f live_hosts.txt --screenshot-path ./screenshots/

    # 2. Live hosts -> JS extraction
    cat live_hosts.txt | subjs > js_urls.txt

    # 3. JS URLs -> Endpoints
    python3 linkfinder.py -i js_urls.txt -o linkfinder_results.html

    # 4. Live hosts -> Directory fuzzing
    while read host; do
      ffuf -u "$host/FUZZ" -w /path/to/wordlist.txt -mc 200,301,302,403 -o "ffuf_$(echo $host | md5sum | cut -d' ' -f1).json"
    done < live_hosts.txt

---

## 6. OPSEC & Scope Reminders

- Always respect the program's **scope** and **rate limits**.
- Use **random delays** and **custom user-agents** to avoid WAF blocks.
- Avoid aggressive fuzzing on production during peak hours.
- Log all findings with timestamps and tool outputs for reproducibility.
- Do not attack third-party services linked from the target unless explicitly in scope.

---

## Checklist

- [ ] Screenshots captured for all live hosts
- [ ] Directories/files fuzzed on key hosts
- [ ] Backup and config files checked
- [ ] Parameters discovered on main endpoints
- [ ] JS files extracted and analyzed
- [ ] Secrets/endpoints from JS documented
- [ ] Findings correlated with technology fingerprinting
- [ ] Scope and rate limits respected
