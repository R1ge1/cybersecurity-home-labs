# Lab 02: Footprinting Basics (Passive and Active Reconnaissance)

**Category:** Reconnaissance / OSINT · **Difficulty:** Beginner · **Date:** January 2025

## 1. Objective
Learn how an attacker maps a target's external footprint before attacking it: first with passive lookups (WHOIS, DNS records, hosting data), then with active, tool-based enumeration from Kali (Nikto, dnsenum, dnsrecon, theHarvester). The goal is to see what a target reveals about itself, and which of those details are weaknesses.

## 2. Environment
- Attacker: Kali Linux [2024.2]
- Targets: sites that are intentionally open to security testing: **webscantest.com** (a deliberately vulnerable practice site) and **scanme.nmap.org** (provided by the Nmap project for scan practice)
- Tools: DomainTools WHOIS, Cloudflare DNS lookup, Nikto 2.5.0, dnsenum 1.3.1, dnsrecon, theHarvester 4.6.0

## 3. Background
**Footprinting** is building a map of a target's network and systems before an attack.
- **Passive:** uses public sources (WHOIS, DNS, search engines) and never touches the target.
- **Active:** interacts directly with the target (scanning, brute-forcing subdomains, probing web servers), so it can show up in the target's logs.

What an attacker can learn: IP addresses, hosting provider, registrar, name and mail servers, subdomains, web server versions, and security misconfigurations.

## 4. Methodology

### 4.1 Passive footprinting: webscantest.com
Looked up DNS records and WHOIS information from public lookup services.

| Item | Result |
|---|---|
| IP address | 69.164.223.208 |
| Hosting | Linode (Akamai Connected Cloud, AS63949), Cedar Knolls, New Jersey, USA |
| Registrar | GoDaddy |
| Domain created | 15 June 2009 |
| Name servers | ns37.domaincontrol.com, ns38.domaincontrol.com |
| Mail servers | smtp.secureserver.net, mailstore1.secureserver.net |

![DNS records](screenshots/01-webscantest-dns-records.png)
![WHOIS](screenshots/02-webscantest-whois.png)
![NS, MX and SOA records](screenshots/03-webscantest-ns-mx-soa.png)

### 4.2 Active footprinting: webscantest.com
**Web server scan with Nikto**
```bash
nikto -e 1 -h webscantest.com
```
`-e 1` enables random URI encoding as an evasion technique. Nikto identified Apache/2.4.7 (Ubuntu) and several missing security headers.

![Nikto](screenshots/04-nikto-webscantest.png)

**DNS enumeration with dnsenum**
```bash
sudo dnsenum webscantest.com
```
Found wildcard DNS (every subdomain resolves to the same IP), the name and mail servers, and a `dev.webscantest.com` CNAME pointing to `w2.webscantest.com`. Zone transfer attempts against both name servers were refused.

![dnsenum 1](screenshots/05-dnsenum-webscantest-1.png)
![dnsenum 2](screenshots/06-dnsenum-webscantest-2.png)

**DNS enumeration with dnsrecon**
```bash
sudo dnsrecon -d webscantest.com
```
Confirmed wildcard resolution, reported that DNSSEC is not configured, and found that both name servers have recursion enabled. It also enumerated 12 SRV records for mail autodiscovery.

![dnsrecon](screenshots/07-dnsrecon-webscantest.png)

### 4.3 Active footprinting: scanme.nmap.org
Repeated the approach on the Nmap project's own test host.
```bash
sudo nikto -e 1 -h Scanme.Nmap.org
dnsenum Scanme.Nmap.org
theHarvester -d Scanme.Nmap.org -l 500 -b dnsdumpster
```
- Nikto: target 45.33.32.156, Apache/2.4.7 (Ubuntu), missing anti-clickjacking and content-type headers, and Apache flagged as outdated.
- dnsenum resolved the host but the name server query failed.
- theHarvester returned no IPs, emails or hosts and threw an exception, so this source gave nothing useful.

![Nikto scanme](screenshots/08-nikto-scanme.png)
![dnsenum scanme](screenshots/09-dnsenum-scanme.png)
![theHarvester](screenshots/10-theharvester-scanme.png)

## 5. Findings

| Finding | Target | Risk | Evidence |
|---|---|---|---|
| X-Frame-Options header missing (clickjacking risk) | webscantest.com, scanme.nmap.org | Low-Medium | Screenshots 04, 08 |
| X-Content-Type-Options header missing (MIME sniffing) | webscantest.com, scanme.nmap.org | Low | Screenshots 04, 08 |
| Cookie `NB_SRVID` set without the HttpOnly flag | webscantest.com | Low-Medium | Screenshot 04 |
| Outdated Apache 2.4.7 | both | Medium | Screenshots 04, 08 |
| Recursion enabled on authoritative name servers | webscantest.com | Medium (DNS amplification abuse) | Screenshot 07 |
| DNSSEC not configured | webscantest.com | Low-Medium | Screenshot 07 |
| Wildcard DNS (hides real subdomains, complicates enumeration) | webscantest.com | Informational | Screenshots 05, 07 |
| Zone transfer (AXFR) refused | webscantest.com | Good: correctly restricted | Screenshot 06 |

## 6. Mitigation / Detection
- Add `X-Frame-Options` (or CSP `frame-ancestors`) and `X-Content-Type-Options: nosniff`; set `HttpOnly` and `Secure` on cookies.
- Upgrade Apache to a supported release.
- Disable recursion on authoritative DNS servers and consider enabling DNSSEC.
- Limit what WHOIS exposes (privacy protection) and avoid revealing internal hostnames in public DNS.
- **Detection:** bursts of requests with unusual encodings, subdomain brute-force patterns in DNS logs, and Nikto's recognisable user agent and request signatures in web server logs.

## 7. Challenges & What I Learned
- Passive recon gives a lot with zero risk of being detected; active scans add detail but leave traces.
- theHarvester produced nothing for scanme.nmap.org and crashed on one source, which shows that OSINT tools depend on third-party sources and API availability. Cross-checking with a second tool is good practice.
- Wildcard DNS can mislead brute-force enumeration, because every guess resolves.

## 8. References
- Nikto: https://github.com/sullo/nikto
- dnsenum: https://github.com/fwaeytens/dnsenum
- dnsrecon: https://github.com/darkoperator/dnsrecon
- theHarvester: https://github.com/laramies/theHarvester
- Nmap's scanme host: https://nmap.org/book/man-legal.html

---
*Only sites that permit security testing were scanned. Performed for educational purposes.*