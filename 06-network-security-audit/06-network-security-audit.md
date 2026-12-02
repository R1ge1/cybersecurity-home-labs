# Lab 06: Network Security Audit

**Category:** Network Security Audit / Penetration Testing · **Difficulty:** Intermediate · **Date:** March 2025

## 1. Objective
Conduct a comprehensive network security audit of a target environment: gather information, assess vulnerabilities, audit security controls (firewall/IDS/IPS), validate findings through penetration testing, and produce an audit report with prioritized remediation.

## 2. Environment
- Attacker: Kali Linux [2024.2], Nmap 7.94SVN, Metasploit Framework, Nessus Essentials
- Target: Metasploitable 2 VM (`10.0.2.4`), <DVWA / web app used for SQL injection>
- Security devices: firewall (iptables)
- Network: Isolated NAT network

## 3. Background
A network security audit is a structured review of a network's exposure and controls. This lab follows the typical phases: information gathering, vulnerability assessment, review of security devices, penetration testing to confirm which weaknesses are actually exploitable, and hardening recommendations. Automated scanners report potential issues, and penetration testing shows which ones an attacker can really use.

## 4. Methodology

### 4.1 Information Gathering
I identified live hosts and the services on the target to define the scope.

```bash
sudo nmap -sn -PR 10.0.2.0/24
```

Result: live hosts found, target identified, key services observed.>

![information gathering](screenshots/01-information-gathering.png)
![information gathering2](screenshots/02-nmapresult.png)

### 4.2 Vulnerability Assessment (nmap, Nessus)
I ran a vulnerability scan with nmap against `10.0.2.4`.
```bash
nmap --script vuln 10.0.2.4
```

Result: Nmap found the following findings. Points of interests were:
- The FTP service (vsftpd 2.3.4) was flagged as VULNERABLE to CVE-2011-2523. The NSE script actively triggered the backdoor and successfully executed a command as root, returning uid=0(root) gid=0(root).
- Port 21 (FTP): vsftpd 2.3.4 (Anonymous login allowed)
- Port 22 (SSH): OpenSSH 4.7p1
- Port 23 (Telnet): Linux telnetd (Cleartext protocol)
- Port 80/8180 (HTTP): Apache httpd 2.2.8 / Apache Tomcat/Coyote JSP engine 1.1
- Port 3306 (MySQL): MySQL 5.0.51a
- SSL version 2 and 3 protocol detection (CVSS v3.0 base score: 9.8)

![nmap](screenshots/03-nmap-scan-results.png)

Additionally i also ran Nessus against `10.0.2.4`.

Result: Nessus found 10 critical, 10 High , 22 Medium and 9 Low vulnerabilities.

![nessus scan](screenshots/04-nessus-scan.png)
![nessus scan](screenshots/05-nessus-scan-results.png)

### 4.3 Security Devices Audit (iptables on Linux)
I tested whether the firewall and IDS/IPS controls behaved as intended.

```bash
sudo iptables -L -v -n
```

Result: The output revealed a severe misconfiguration. The default policy for the INPUT, FORWARD, and OUTPUT chains was set to ACCEPT, with no rules defined. This means the host firewall is completely disabled and allows all traffic.

![iptables](screenshots/06-firewall-ids-audit.png)

### 4.4 Penetration Testing
Using the information from earlier Nmap scans to enumerate open ports, service versions, and the OS i proceed with the pentesting.

**SQL injection.** Using SQLMAP on DVWA login/search form for SQL injection:

Result: found 7 available databases:
-dvwa
-information_schema
-metasploit
-mysql
-owasp10
-tikiwiki
-tikiwiki195
![sqlmap](screenshots/07-sqlmap-result.png)

Further, on the sql field using crafter queries, i gain access to data stored in the database.
```sql	
1' or '1'='1
' UNION SELECT NULL, password FROM users#
```

Result: The first payload returned all records in the table, which showed the input was not sanitized. The UNION query returned usernames and password hashes.

![sqli](screenshots/08-sql-injection.png)
![sqli2](screenshots/09-sql-injection-union.png)

**Metasploit exploitation.** I used Metasploit framework to exploit vsftpd_234_backdoor found by Nmap and Nessus .

```text
use exploit/unix/ftp/vsftpd_234_backdoor>
set RHOSTS 10.0.2.4
set PAYLOAD cmd/unix/interact
exploit
```

Result: session obtained and confirmed files available on the os at user level.

![metasploit](screenshots/10-metasploit-exploit.png)

**SSH testing.** I tested the SSH service.

Result: credentials found and gained access to super user.

![ssh](screenshots/11-ssh-exploit.png)
![sshresult](screenshots/12-ssh-exploit-result.png)

## 5. Findings
| Finding | Risk | Evidence |
|---|---|---|
| vsftpd_234_backdoor | Critical | Screenshots 02, 06 |
| VNC server using a weak password (CVSS v2.0: 10.0) | Critical | Screenshot 02 |
| Bind shell backdoor (CVSS v3.0: 9.8) | Critical | Screenshot 02 |
| SSL 2.0/3.0 enabled (CVSS v3.0: 9.8) | Critical | Screenshot 02 |
| SQL injection allows data extraction | High | Screenshot 05 |

## 6. Mitigation / Detection

**Recommendations**
- **Patch management:** Regularly update software and firmware. Reinstall backdoored software from a trusted source and verify checksums.
- **Credentials:** Enforce strong password policies, enable 2FA where supported, and remove default or weak passwords such as the VNC one.
- **Firewall:** Block unnecessary ports and insecure protocols. Restrict SSH access to trusted hosts.
- **Disable unnecessary services** to reduce the attack surface.
- **Network segmentation:** Isolate critical systems to limit lateral movement after a breach.
- **Application security:** Use parameterized queries to prevent SQL injection.
- **IDS/IPS tuning:** Fine-tune rules to catch exploitation attempts and reduce false positives.
- **Protocols:** Disable SSL 2.0/3.0 and use TLS 1.2 or higher.

**Best practices**
- Enforce least privilege access.
- Run security assessments and penetration tests regularly.
- Encrypt data in transit.
- Keep detailed logs for auditing and forensics.

## 7. Challenges & What I Learned
- Getting the Metasploit module to connect and run.
- A scanner's finding is only a potential risk. Confirming it with Metasploit and SQL injection showed which risks were actually exploitable.
- A single issue can lead to a full compromise, so layered controls (patching, firewall, segmentation, IDS/IPS) matter more than any one fix.

## 8. References
- Nessus Documentation: https://docs.tenable.com/nessus/
- Nmap Documentation: https://nmap.org/book/man.html
- Metasploit Documentation: https://docs.rapid7.com/metasploit/
- Metasploitable 2 Documentation: https://docs.rapid7.com/metasploit/metasploitable-2/
- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection

---
*Performed in an isolated lab against VMs I own, for educational purposes only.*