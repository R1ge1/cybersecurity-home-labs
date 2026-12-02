# Cybersecurity Home Labs

Hands-on security labs built and documented during my B.Tech in Computer Science (Cyber Security). Each lab covers a real workflow: recon, vulnerability assessment, exploitation, traffic analysis and remediation. All work was done in isolated virtual environments I own.

---

## ! Disclaimer !

All labs were performed against intentionally vulnerable machines (Metasploitable 2, DVWA, a Windows 7 VM) or sites that explicitly permit testing (e.g. scanme.nmap.org) inside an isolated lab network. Nothing here should be used against systems you do not own or have written permission to test. Credentials, personal data and identifying information have been removed or redacted.

---

## Lab Environment

| Component | Details |
|---|---|
| Attacker machine | Kali Linux (2024.2) |
| Targets | Metasploitable 2, DVWA, Windows 7 VM, Kioptrix |
| Hypervisor | Oracle VirtualBox|
| Network | Isolated NAT network [198.168.100.0/24]

```mermaid
flowchart LR
    WAN((Internet / WAN)) -.->|Isolated NAT| NAT[VirtualBox NAT Network<br/>198.168.100.0/24]

    subgraph Lab["Isolated Lab Environment (VirtualBox)"]
        direction LR
        Attacker["<b>Attacker</b><br/>Kali Linux 2024.2<br/>198.168.100.12 (DHCP)"] <--> NAT

        NAT <--> T1["Metasploitable 2<br/>192.168.100.4<br/><i>(hosts DVWA)</i>"]
        NAT <--> T2["<b>Target 3</b><br/>Windows 7 VM<br/>192.168.29.170"]
        NAT <--> T3["<b>Target 4</b><br/>Kioptrix<br/>198.168.100.14"]

        T1 ~~~ T2 ~~~ T3 ~~~ T4
    end

    style Attacker fill:#4a1c1c,stroke:#ff5555,color:#fff
    style T1 fill:#1c3a4a,stroke:#55ccff,color:#fff
    style T2 fill:#1c3a4a,stroke:#55ccff,color:#fff
    style T3 fill:#1c3a4a,stroke:#55ccff,color:#fff
```
---
Note: the lab was initially misconfigured with a 198.168.x.x range (a typo for RFC 1918 192.168.x.x); addresses shown are corrected.
each lab used its own isolated VirtualBox network, so exact addressing varies per lab
## Lab Index

| # | Lab | Focus | Tools |
|---|---|---|---|
| 01 | [Pentest Environment Setup](01-pentest-environment-setup/) | Lab build, host discovery | Kali, Metasploitable 2, Nmap, netdiscover, arp-scan |
| 02 | [Recon & Footprinting](02-recon-and-footprinting/) | OSINT, passive/active recon | Recon-ng, Sn1per, Sublist3r, Shodan, dig, Wafw00f, Google Dorking (technique only) |
| 03 | [Vulnerability Scanning](03-vulnerability-scanning/) | Scan, triage, remediate | Nessus, Nmap NSE, Nuclei, Linux Exploit Suggester |
| 04 | [Web App Attacks: SQLi & XSS](04-web-app-sqli-xss/) | OWASP Top 10 on DVWA | DVWA, Burp Suite, sqlmap, John the Ripper |
| 05 | [EternalBlue (MS17-010)](05-eternalblue-ms17-010/) | Exploit, post-exploit, hash cracking | Nmap, Metasploit, Meterpreter, Hashcat, John |
| 06 | [Network Security Audit](06-network-security-audit/) | Audit report with CVSS ratings | Nessus, Nmap, Metasploit |
| 07 | [TLS Decryption & Malware Traffic Analysis](07-tls-decryption-malware-analysis/) | Network forensics / IR | Wireshark, VirusTotal |
| 08 | [Automated Scanning](08-automated-scanning/) | Bash + cron automation | Nmap, Nikto, OpenVAS |
| 09 | [Packet Analysis with Wireshark](10-packet-analysis/) | Protocols, DNS, HTTP, filters | Wireshark, nslookup |

**Also completed:** Cisco Packet Tracer routing, Firefox hardening, key-pair generation, homomorphic encryption (Paillier), cloud storage security. Brief notes in [`other-labs/`](other-labs/).

---

## Skills Demonstrated

- **Offensive:** reconnaissance, service enumeration, SQL injection, XSS, Metasploit exploitation, password cracking
- **Defensive:** vulnerability management, firewall rules, hardening, remediation planning
- **Blue team / DFIR:** packet analysis, TLS decryption, malware traffic tracing, IOC identification
- **Automation:** Bash scripting, cron scheduling

## Related Projects

- **Carvex**: automated file-carving tool for disk images (Python) · [link](https://github.com/R1ge1/Carvex)
- **Secure Password Manager**: client-side encryption · [link](https://github.com/R1ge1/Password-Manager)

## Certifications

CompTIA Security+ (in progress, expected 12-2026) · Cisco Introduction to Cybersecurity · Cisco Networking Basics · Belkasoft Windows Forensics

---

## Repository Structure

```
cybersecurity-home-labs/
├── README.md
├── docs/                     
├── 01-pentest-environment-setup/
├── 02-recon-and-footprinting/
├── 03-vulnerability-scanning/
├── 04-web-app-sqli-xss/
├── 05-eternalblue-ms17-010/
├── 06-network-security-audit/
├── 07-tls-decryption-malware-analysis/
├── 08-automated-scanning/
├── 09-packet-analysis/
└── other-labs/

    (each lab folder: README.md, screenshots/)
```
