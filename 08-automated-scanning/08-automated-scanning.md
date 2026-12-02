# Lab 08: Automated Network Scanning

**Category:** Reconnaissance · **Difficulty:** Beginner-Intermediate · **Date:** January 2025

## 1. Objective

Perform a comprehensive network discovery and security audit against a target environment using Nmap. The goal was to identify live hosts, enumerate open ports and services, detect operating system fingerprints, and identify critical vulnerabilities (specifically outdated services) that could be exploited by an attacker.

## 2. Environment

- Attacker: Kali Linux [2024.2], Nmap 7.94SVN

- Target: Metasploitable 2 VM

- Network: Isolated NAT network 

- Tools: Nmap (Host Discovery, Port Scanning, OS/Service Detection, NSE Scripting)

## 3. Background

When networks are not properly audited, legacy or misconfigured systems can expose critical vulnerabilities. Nmap (network Mapper) is an open-source network scanning tool used to discover and scan ports and IP Addresses on a network. It serves multiple purposes including host discovery, service enumeration, operating system detection, and vulnerability assessment. By identifying open ports and outdated service versions, an auditor can determine the attack surface and prioritize remediation.

## 4. Methodology

### 4.1 Host Discovery (Target Identification)

To establish the attack surface, I first performed a ping sweep across the isolated `/24` subnet to identify live hosts without conducting a full port scan.

```bash
nmap -sn 198.168.100.0/24

```
Result: Identified 5 active hosts. The target was confirmed to be 198.168.100.4 (Metasploitable 2).

![nmap](screenshots/01-nmap-ping-sweep.png)

### 4.2 Port Scanning & Service Enumeration

Next, I conducted an aggressive scan (-A flag) to scan all 65,535 TCP ports, detect service versions (-sV), run default NSE scripts, and attempt OS detection (-O).

```bash
nmap -sV -O 198.168.100.4
```
Result: The scan revealed 30 open TCP ports. The target OS was fingerprinted as Linux 2.6.9 - 2.6.33. Critical findings included:

- Port 21 (FTP): vsftpd 2.3.4 (Anonymous login allowed)

- Port 22 (SSH): OpenSSH 4.7p1

- Port 23 (Telnet): Linux telnetd (Cleartext protocol)

- Port 80/8180 (HTTP): Apache httpd 2.2.8 / Apache Tomcat/Coyote JSP engine 1.1

- Port 3306 (MySQL): MySQL 5.0.51a

![nmap os](screenshots/02-nmap-service-os-detection.png)

### 4.3 Vulnerability Detection (NSE Scripts)

To automate the vulnerability assessment phase, I utilized the Nmap Scripting Engine (NSE) vuln category against the target.

```bash
sudo nmap --script vuln 198.168.100.4
```
Result: The script successfully identified a highly critical backdoor.

- The FTP service (vsftpd 2.3.4) was flagged as VULNERABLE to CVE-2011-2523. The NSE script actively triggered the backdoor and successfully executed a command as root, returning uid=0(root) gid=0(root).

Note: -A and --script vuln are noisy and intrusive, which is why they're appropriate only in an authorized lab.
![nmap vuln](screenshots/04-nmap-vuln-scan.png)

## 5. Findings

| Finding | Risk | Evidence |

|---|---|---|

| vsFTPd 2.3.4 Backdoor (CVE-2011-2523) | Critical | Screenshot 04 |

| Cleartext protocols exposed (Telnet on port 23, FTP on port 21) | High | Screenshot 02 |

| Outdated and unsupported services (Apache 2.2.8, MySQL 5.0, OpenSSH 4.7p1) | High | Screenshot 02 |

| Anonymous FTP login is permitted | Medium | Screenshot 02 |


## 6. Mitigation / Detection

- Patching/Upgrading: The most critical mitigation is to upgrade outdated software. vsftpd 2.3.4 should be immediately reinstalled from the official repo and verify checksums or signatures, Apache, MySQL, and OpenSSH must also be updated in similar pattern.

- Disable Legacy Protocols: Telnet and unencrypted FTP should be disabled entirely. SSH and SFTP/FTPS should be enforced instead.

- Access Control: Disable anonymous FTP logins. Implement strict firewall rules to block unused ports from the internal/external network.

- Detection: Monitoring network traffic for plaintext credentials (via IDS/IPS) can catch Telnet/FTP usage. EDR solutions should be configured to alert on unexpected child processes spawning from service daemons like vsftpd spawning a shell).
-Detection for Backdoor: An IDS rule or firewall alert on connections to 6200.

## 7. Challenges & What I Learned

- -p- catches services on non-standard ports, such as the bindshell on 1524, which a default scan misses.

- Nmap's NSE vuln scripts are incredibly powerful. Seeing the tool automatically exploit the FTP backdoor and return a root shell highlighted the severity of leaving legacy systems exposed, even in an isolated environment.

- Correlating open ports with the protocol theory (from Lab 01) helps build a mental model of the target. For example, seeing port 23 open immediately flags a lack of end-to-end encryption.


## 8. References

- Nmap Documentation: https://nmap.org/book/man.html

- CVE-2011-2523 (vsftpd Backdoor): https://nvd.nist.gov/vuln/detail/CVE-2011-2523

- Metasploitable 2 Documentation: https://docs.rapid7.com/metasploit/metasploitable-2/

---

*Performed in an isolated lab against a VM I own, for educational purposes only.*







