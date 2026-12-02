# Lab 09: Packet Analysis

**Category:** Network Analysis / Traffic Monitoring · **Difficulty:** Beginner · **Date:** Dec 2025

## 1. Objective
Use Wireshark to capture and analyze live network traffic: identify the protocols present, isolate traffic with capture and display filters, generate and identify ICMP (ping) traffic, measure HTTP request/response behavior, and distinguish HTTP from HTTPS traffic using coloring rules.

## 2. Environment
- Analyst machine: Windows host, Wireshark
- Network: host-only network 
- Tools: Wireshark, ping, a web browser

## 3. Background
Packet capture shows what is actually crossing a network, so it is a core skill for troubleshooting, incident response, and SOC work. Wireshark has two kinds of filters:

- **Capture filters** (BPF syntax) are applied before packets are recorded, so excluded traffic is never saved. Example: `tcp or udp`.
- **Display filters** are applied after capture and only hide packets from view. Example: `icmp`.

Ping uses ICMP echo request and echo reply messages. ICMP is separate from TCP and UDP, so a `tcp or udp` capture filter will never record it.

## 4. Methodology

### 4.1 Baseline Capture & Protocol Identification
I captured traffic on the active interface for at least 15 minutes with normal activity and an unfiltered packet list.

Result: The capture contained the following protocols in the Protocol column:

| Protocol | Purpose |
|---|---|
| TLSv1.3 | Encrypted communication |
| TCP | Reliable, ordered, error-checked delivery |
| HTTP | Transfer of web pages and content |
| ARP | Maps IP addresses to MAC addresses on the local network |
| ICMP | Diagnostics such as ping and traceroute |
| QUIC | Transport protocol used for HTTP/3 |
| DNS | Resolves domain names to IP addresses |
| DHCP | Assigns IP addresses automatically |
| OCSP | Checks the revocation status of digital certificates |
| SSDP | Discovers services and devices on the local network |

![protocol list](screenshots/01-unfiltered-protocol-list.png)

### 4.2 Filtering by Host
I filtered the capture to traffic involving my machine, then reversed the filter to see what was excluded.

```text
ip.addr == 198.168.100.12
!(ip.addr == 198.168.100.12)
```

Result: The filter matched 216 packets. The reversed filter returned 162 packets, which did not involve my IPv4 address. These were ARP, DHCP broadcasts and multicast. Filtering by IP alone misses non-IP traffic such as ARP.
![host filter](screenshots/02-ip-addr-filter.png)

### 4.3 HTTP Request/Response Analysis
I loaded a web page on `198.168.100.4` while capturing and examined the HTTP exchange.

```text
http
tcp.port == 80 || udp.port == 80
tcp.port == 443
```

Result: My browser sent 3 HTTP GET requests and received 3 200 OK replies. The time between the first GET and its OK reply was 7 ms . Not all captured packets were HTTP, since the capture also contained TCP handshakes, TLS, and background protocols. Source IP: `192.168.100.12`. Site IP: `192.168.100.4`.

![http](screenshots/03-http-get-and-ok.png)

### 4.4 Coloring Rules (HTTP red, HTTPS green)
I created coloring rules under `View > Coloring Rules` to color HTTP red and HTTPS green.

```text
http          -> red
tls           -> green
```

Result:  HTTP and HTTPS traffic were visually distinguishable in the packet list. The majority of the traffic was encrypted HTTPS, highlighting the shift away from cleartext protocols.

![coloring](screenshots/04-coloring-rules.png)

### 4.5 Generating and Identifying Ping Traffic
I pinged other systems on the lab network during a capture.

```bash
ping 192.168.62.71
```

I then isolated the ICMP traffic with a display filter:

```text
icmp
```

Result: The filter showed 6 echo requests from `192.168.62.71` and 6 echo replies from `192.168.62.116`.

![icmp](screenshots/05-icmp-display-filter.png)

### 4.6 Capturing Only TCP and UDP
I started a new capture with a capture filter that records only TCP and UDP packets (`Capture > Options > Capture filter`).

```text
tcp or udp
```

Result: The capture contained only TCP and UDP packets, and no ICMP packets appeared even while pinging. This confirmed that a capture filter excludes traffic permanently, while a display filter only hides it. 

![capture filter](screenshots/06-capture-filter-tcp-udp.png)

## 5. Findings
| Observation | Detail | Evidence |
|---|---|---|
| Protocols seen in baseline capture | TLSv1.3, TCP, HTTP, ARP, ICMP, QUIC, DNS, DHCP, OCSP, SSDP | Screenshot 01 |
| Host-filtered capture | 216 packets for `198.168.100.12` | Screenshot 02 |
| HTTP exchange | 3 GET requests, 3 `200 OK` replies | Screenshot 03 |
| Ping traffic identified | 6 echo requests and replies via `icmp` | Screenshot 05 |
| Capture filter `tcp or udp` excluded ICMP | No ICMP in the capture | Screenshot 06 |

## 6. Mitigation / Detection
- **Baseline normal traffic:** Knowing which protocols and hosts are normal for a network makes abnormal traffic stand out.
- **ICMP monitoring:** Many echo requests to many hosts is a common sign of a ping sweep (reconnaissance). IDS/IPS or SIEM rules can alert on it.
- **Cleartext protocols:** HTTP traffic is readable by anyone on the path. Use HTTPS, and monitor for unencrypted protocols on the network.
- **ICMP policy:** Limit inbound ICMP at the firewall while allowing the types needed for troubleshooting.
- **Capture hygiene:** Captures can contain sensitive data, so store and share them carefully.

## 7. Challenges & What I Learned
- Capture filters and display filters are different. Capturing only TCP and UDP means ICMP will never appear in that capture.
- Filtering by IP address alone misses traffic such as ARP, so a MAC filter or a capture filter gives a more complete picture of one machine.
- Choosing the correct interface was tricky because the machine had multiple virtual adapters (VirtualBox, VPN, etc.). I resolved this by monitoring traffic volume to identify the active one
- Coloring rules and filters turn thousands of packets into something readable, which is essential when triaging a capture.
- This lab highlights why analysts cannot rely solely on IP filters during an incident. Attackers often use non-IP protocols or local broadcasts to move laterally, which would be missed if we only filter by ip.addr

## 8. References
- Wireshark User Guide: https://www.wireshark.org/docs/wsug_html_chunked/
- Wireshark Capture Filters: https://wiki.wireshark.org/CaptureFilters
- Wireshark Display Filters: https://wiki.wireshark.org/DisplayFilters
- RFC 792 (ICMP): https://www.rfc-editor.org/rfc/rfc792

---
*Performed on a lab network I own and control, capturing my own traffic, for educational purposes only.*