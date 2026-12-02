# Lab 02b: Internet Exposure Reconnaissance with Shodan

**Category:** OSINT / Reconnaissance · **Difficulty:** Beginner · **Date:** January 2025

## 1. Objective
Use Shodan to understand what internet-connected devices reveal about themselves, and what an attacker (or a defender auditing their own exposure) can learn without sending a single packet to the target.

## 2. Environment
- Tool: Shodan web interface (account: free)
- Method: **passive only.** Shodan returns data it has already collected, so the target is never contacted by me.
- No devices were accessed, logged into or interacted with.

## 3. Background
Traditional search engines index web pages. **Shodan** continuously scans the internet and indexes the *banners* that devices return: open ports, service names and versions, TLS certificates, hostnames, location, organisation and ISP. From the version information it can also list CVEs the device might be affected by.

This is why it matters for security:
- Attackers use it to find vulnerable or misconfigured systems at scale.
- Defenders use it to see their organisation's attack surface from the outside.
- Findings are *implied* from banner versions. The device may not actually be vulnerable.

## 4. Methodology

### 4.1 Searching
Searched Shodan using filters to narrow results by device type and location.

| Filter | Purpose |
|---|---|
| `[ip camera]` | Cameras hosted over Internet |
| `[http.html:Apache]` | HTTP services with “Apache” in the HTML body |
| `country:"IT" city:"Rome"` | restrict by place |
| `port:443`  | restrict by open port |
| `vuln:CVE-2014-0160`  | Devices vulnerable to Heartbleed |

> Fill in the exact queries you used. Common building blocks are `port:`, `country:`, `city:`, `org:`, `product:`, `os:` and `vuln:`.

### 4.2 Reading a host page
For each result, I reviewed:
1. **General information:** hostname, domain, country/city, organisation, ISP, ASN
2. **Open ports and service banners:** for example, a web interface on ports 80/443 identifying itself as a webcam service
3. **Vulnerabilities section:** CVEs matched to the software versions (for example, several OpenSSH CVEs from 2023 and 2024)
4. **Raw banner data:** SSH algorithms, SMTP greeting, TLS certificate details

### 4.3 Categories of exposure observed

| Category | What the banner showed | Why it is risky |
|---|---|---|
| Internet-facing camera systems | Web interface identifying itself as a webcam service on ports 80/443 | Often default or no authentication; live feeds exposed |
| Consumer IoT device (doorbell) | Outdated software with CVEs listed (e.g. OpenSSH issues) | Known vulnerabilities in internet-exposed devices |
| Cloud server in a default configuration | Standard services on port 443 with default settings | Default configs reveal software and help attackers target known flaws |

*(Specific IP addresses, organisations and screenshots have been deliberately left out.)*

## 5. Findings

| Finding | Risk | Notes |
|---|---|---|
| Devices exposed directly to the internet with web admin interfaces | High | No VPN or access control in front of the device |
| Service banners reveal exact software versions | Medium | Lets attackers map version to CVE without scanning |
| Outdated OpenSSH versions with multiple published CVEs | Medium-High | Shodan flags these from banners; exploitability needs verification |
| Default configuration on a cloud-hosted server | Medium | Hardening not applied |

## 6. Mitigation / Detection
- Do not expose management interfaces or cameras directly to the internet. Put them behind a VPN or firewall.
- Change default credentials and disable unused services.
- Patch regularly, and minimise version information in banners where possible.
- **Defender workflow:** search Shodan for your own organisation (`org:"Name"`, `ssl:"domain.com"`, `net:x.x.x.x/24`) on a schedule to catch accidental exposure. Shodan Monitor can alert on changes.

## 7. Ethics and Scope
Shodan only reports what is publicly visible, but opening a discovered device's login page or live feed goes beyond passive research and may break computer-misuse laws in some countries. This write-up records the technique and the class of risk only. It does not publish IPs, locations, feeds or organisation names of third-party devices, and I do not access devices I don't own.

## 8. Challenges & What I Learned
- Shodan shows how much an attacker can learn without ever touching a target.
- CVE lists in Shodan are *inferred from versions*, so they need verification before being treated as confirmed vulnerabilities.
- The most useful defensive habit from this lab is checking my own exposure first.
- Using more sophisticated queries like country:US, product:Apache, ssl.version:tlsv1.3 to narrow search for more specific results.


## 9. References
- Shodan: https://www.shodan.io
- Shodan search filters: https://www.shodan.io/search/filters
- NVD CVE database: https://nvd.nist.gov