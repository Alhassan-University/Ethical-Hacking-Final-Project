# Ethical Hacking — Comprehensive Security Assessment (CSY 3 103)

> **GUtech — German University of Technology in Oman | Winter 2025**  
> Lecturer: Dr. Raja Waseem Anwar

---

## 👥 Team

| Name | Student ID |
|------|-----------|
| Adam Al Anboori | 22-0462 |
| Alhassan Al Muharbi | 22-0414 |
| Fatma Al Shizawi | 22-0255 |
| Mohamed Al Mawali | 22-0758 |
| Mubarak Al Ruzaiqi | 21-0481 |
| Qusay Al Shaqsi | 22-0721 |
| Zainab Al Hajri | 22-0596 |

---

## 📌 Project Overview

This project is a **comprehensive ethical security assessment** of a real-world target (`okstate.edu` — Oklahoma State University) conducted as part of the CSY 3 103 Ethical Hacking course. All activities were performed **passively or with minimal intrusion**, from outside the target's internal network, strictly within the approved scope and rules of engagement.

The assessment follows the standard ethical hacking methodology across four major tasks:

1. Footprinting & OSINT
2. Network Scanning
3. Enumeration
4. Vulnerability Assessment

---

## Disclaimer: 

This project was conducted solely for educational purposes as part of an academic course, and all activities were limited to passive reconnaissance and non-intrusive scanning techniques — no harmful tools, exploits, or unauthorized actions were used against the target at any point.

## 🎯 Target

**Domain:** `okstate.edu` (Oklahoma State University)  

---

## 🗂️ Tasks Summary

### Task 1 — Footprinting & OSINT

Passive information gathering using open-source intelligence (OSINT) techniques:

- **Google Advanced Search** — discovered exposed PDFs, images, and indexed pages
- **Ping Command** — confirmed host reachability (IP: `209.41.65.232`)
- **theHarvester** — collected 25+ public emails and subdomains (e.g., `admissions@okstate.edu`)
- **Whois / DomainTools** — revealed domain owner, name servers (`EXNS1/EXNS2.OKSTATE.EDU`, `TERRA.OSRHE.EDU`), creation date (1986), and expiry
- **Shodan.io** — identified 38 exposed assets, top ports (443, 80), Apache/Nginx services, Ubuntu OS
- **FTP Search Engines** — found 274+ publicly accessible files
- **ProPublica / IntelligenceX** — financial data (Foundation assets ~$1.57B) and leaked data indicators
- **DNSDumpster** — 3800+ subdomains discovered; infrastructure map generated
- **Netcraft** — confirmed Linux OS across multiple subdomains hosted via Cloudflare and Amazon

---

### Task 2 — Network Scanning

> ⚠️ All scanning was performed externally using non-intrusive techniques only.

- **Traceroute** (Windows & Linux) — 14 hops to target; firewall detected blocking ICMP after hop 6
- **Nmap Host Discovery** — confirmed `go.okstate.edu` online at `104.20.1.17` (43ms latency)
- **MegaPing Port Scanner** — 21 open TCP ports discovered including 25, 80, 110, 143, 443, 587, 993, 995, 8080
- **Unicornscan** — TTL=64 detected on port 25 (SMTP), indicating Linux/BSD OS
- **Banner Grabbing** (cURL + netcat) — Cloudflare CDN confirmed; security headers identified
- **Nmap SSL/TLS Enumeration** — TLSv1.2 only; RSA cipher suites present; certificate valid until 2026

**Identified Network Vulnerabilities:**

| # | Vulnerability | Risk | Details |
|---|---------------|------|---------|
| 1 | Missing HSTS Header | Medium | SSL stripping possible |
| 2 | No TLS 1.3 Support | Medium | Only TLSv1.2 supported |
| 3 | Legacy RSA Key Exchange | Medium | Reduces Perfect Forward Secrecy |

---

### Task 3 — Enumeration

> ⚠️ All enumeration performed externally (no internal network access).

- **NetBIOS (nbtstat / NetBIOS Enumerator)** — "Host not found"; NetBIOS not accessible externally (expected)
- **LDAP (enum4linux)** — Server does not allow anonymous session; workgroup/domain not found
- **DNS Enumeration (dnsenum)** — Revealed name servers, MX records (Microsoft 365/Outlook), subdomains via brute force; zone transfers refused on all nameservers
- **Routing Tables** — SSH connection refused (port 22 closed)
- **SNMP** — No response; SNMP disabled or blocked
- **FQDN** — `209.41.65.232` resolves to `209-41-65-232.c7dc.com`

**DNS Findings:**
- Mail routed through **Microsoft Outlook / Office 365** (`okstate-edu.mail.protection.outlook.com`)
- 10 Class C network ranges discovered: `139.78.80-201.0/24`, `209.41.65.0/24`
- Numerous internal hostnames revealed via reverse DNS

---

### Task 4 — Vulnerability Assessment

- **Nmap `--script vuln`** — Identified **CVE-2007-6750** (Slowloris DoS) as "LIKELY VULNERABLE" on port 80
- **TCP Scan** — Open ports: 80 (F5 BIG-IP HTTP proxy), 443 (HTTPS/SSL)
- **UDP Scan** — Ports 53, 67, 68, 123, 161 open/filtered
- **HTTP Header Inspection (cURL)** — `Server: BigIP` header exposed (information disclosure); `X-Frame-Options: DENY`
- **OS Detection (Nmap)** — No exact match; guesses include Linux 2.4/3.x/4.4 or Windows XP/7/2012 (Cloudflare obscures true OS)

**Key Vulnerability:**

| CVE | Description | Severity | Impact |
|-----|------------|----------|--------|
| CVE-2007-6750 | Slowloris DoS — Apache HTTP Server 1.x/2.x | 5.0 Medium (CVSSv2) | Denial of Service (remote) |

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Nmap / Zenmap | Host discovery, port scanning, OS detection, vuln scripts |
| theHarvester | Email and subdomain harvesting |
| Shodan.io | IoT/exposed asset search |
| DNSDumpster | Subdomain and DNS mapping |
| Netcraft | Passive OS and hosting fingerprinting |
| MegaPing | TCP/UDP port scanning |
| Unicornscan | OS fingerprinting via TTL |
| cURL / netcat | Banner grabbing, header inspection |
| enum4linux | LDAP enumeration |
| dnsenum | DNS enumeration and zone transfer attempts |
| Wireshark / DomainTools | Whois and passive analysis |
| Microsoft Visio | Network diagram creation |
| ProPublica / IntelligenceX | Deep/dark web intelligence |

---

## ⚖️ Ethics & Legal Disclaimer

This project was conducted **strictly for academic purposes** as part of the GUtech CSY 3103 course. All activities were:

- Performed from **outside** the target's internal network
- Limited to **passive or minimally-intrusive** techniques
- Conducted within the **approved project scope and Rules of Engagement**
- No unauthorized access, exploitation, credential usage, or data modification was performed

> This repository is intended for **educational reference only**. Do not replicate these techniques against any system without explicit written authorization.

---

## 📄 License

This project report is submitted as an academic deliverable for GUtech. All rights reserved by the team members.
