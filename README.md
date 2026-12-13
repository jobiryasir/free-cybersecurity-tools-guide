<div align="center">

# 🛡️ Free Cybersecurity Tools & Defensive Field Guide

**A comprehensive, practitioner-grade reference covering 9 industry-standard free and open cybersecurity tools—their architecture, real-world use cases, safe lab commands, and ethical boundaries.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Focus: Defensive & Ethical Security](https://img.shields.io/badge/Focus-Defensive%20%26%20Ethical%20Security-success.svg)](#legal--ethical-boundaries)
[![Tools Covered: 9](https://img.shields.io/badge/Tools%20Covered-9%20Core%20Utilities-informational.svg)](#quick-comparison-matrix)
[![PRs Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](#contributing--license)

</div>

---

## 📑 Table of Contents

- [Overview & Philosophy](#-overview--philosophy)
- [Legal & Ethical Boundaries](#️-legal--ethical-boundaries)
- [Quick Comparison Matrix](#-quick-comparison-matrix)
- [1. Network & Web Application Analysis](#-1-network--web-application-analysis)
  - [Nmap](#11-nmap--network-discovery--port-auditing)
  - [Wireshark](#12-wireshark--deep-packet-inspection)
  - [Burp Suite](#13-burp-suite--web-traffic-interception)
- [2. Security OS, Exploitation & Reverse Engineering](#-2-security-os-exploitation--reverse-engineering)
  - [Metasploit Framework](#21-metasploit-framework--vulnerability-validation)
  - [Kali Linux](#22-kali-linux--dedicated-security-workstation)
  - [Ghidra](#23-ghidra--software-reverse-engineering)
  - [CyberChef](#24-cyberchef--data-decoding--cryptographic-utility)
- [3. Threat Intelligence & Exposure Verification](#-3-threat-intelligence--exposure-verification)
  - [VirusTotal](#31-virustotal--multi-engine-malware--url-analysis)
  - [Have I Been Pwned](#32-have-i-been-pwned--credential-breach-intelligence)
- [Safe Practice Roadmap & Home Lab Setup](#-safe-practice-roadmap--home-lab-setup)
- [Detailed Module Notes](#-detailed-module-notes)
- [Contributing & License](#-contributing--license)

---

## 🔍 Overview & Philosophy

Effective defense requires understanding how attackers map, probe, and analyze systems. Many of the most trusted tools used daily by SOC analysts, penetration testers, malware researchers, and incident responders are completely free or open-source. Open ecosystems allow thousands of global practitioners to audit source code, identify bugs rapidly, and democratize security education.

This repository serves as a structured field manual covering **what** each tool does under the hood, **why** practitioners rely on it, **how** to test it safely in isolated environments, and **where** to obtain official builds.

---

## ⚠️ Legal & Ethical Boundaries

> **CRITICAL NOTICE:** Use the active scanning, interception, and exploitation tools documented in this repository **strictly** on hardware, networks, and applications that **you personally own** or for which you hold **explicit, written authorization**.

- **Zero Unauthorized Probing:** Running port scans, intercepting traffic, or testing exploits against third-party systems without permission is illegal in most jurisdictions—even when done purely out of curiosity or without malicious intent.
- **Data Privacy Hygiene:** Never upload sensitive personal files, private keys, or confidential corporate documents to public threat-intelligence platforms.
- **Isolation First:** Always analyze unknown binaries or practice exploitation techniques inside disconnected or host-only virtual machines with clean snapshots.

---

## 📊 Quick Comparison Matrix

| # | Tool | Official Source | Category | License / Tier | Primary Operational Role |
| :- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Nmap** | https://nmap.org | Network Recon | Open-Source (NPSL) | Host discovery, port state detection, service/OS fingerprinting |
| 2 | **Wireshark** | https://www.wireshark.org | Packet Analysis | Open-Source (GPLv2) | Live packet capture and deep inspection across ~4,000 protocols |
| 3 | **Burp Suite** | https://portswigger.net/burp | Web Security | Free Community Edition | HTTP/HTTPS intercepting proxy and manual request manipulation |
| 4 | **Metasploit** | https://www.metasploit.com | Exploitation | Open-Source Core (BSD) | Modular vulnerability verification and post-exploitation lab testing |
| 5 | **Kali Linux** | https://www.kali.org | Security OS | Free / Open-Source | Debian-based distribution bundling 600+ pre-configured security tools |
| 6 | **Ghidra** | https://ghidra-sre.org | Reverse Eng. | Open-Source (Apache 2.0) | Binary disassembly and decompilation into human-readable pseudo-C |
| 7 | **CyberChef** | https://gchq.github.io/CyberChef | Data / Crypto | Open-Source (Apache 2.0) | Client-side browser/offline utility with 300+ encoding/parsing recipes |
| 8 | **VirusTotal** | https://www.virustotal.com | Threat Intel | Free Web / API Tier | File, hash, domain, and URL scanning across 70+ AV engines & blocklists |
| 9 | **Have I Been Pwned** | https://haveibeenpwned.com | Breach Intel | Free Web Service | Checking email/account exposure across 1,000+ breaches (~18B accounts) |

---

## 🌐 1. Network & Web Application Analysis

### 1.1 Nmap — *Network Discovery & Port Auditing*
- **Official Link:** https://nmap.org
- **Origin & Legacy:** First published in September 1997 in *Phrack* magazine by Gordon Lyon (**Fyodor**). Nearly three decades later, it remains the industry benchmark for network mapping and has appeared accurately on-screen in *The Matrix Reloaded*, *The Bourne Ultimatum*, and *Die Hard 4*.
- **How It Works:** Transmits crafted IP packets to target hosts and analyzes response timing, TCP flags, and protocol banners to identify live devices, open/closed/filtered ports, listening service versions, and underlying operating systems.
- **Why Practitioners Use It:**
  - Auditing self-hosted servers, routers, and cloud instances to close unintended open ports.
  - Verifying that firewall rulesets enforce expected ingress/egress filtering.
  - Inventorying active devices across authorized local subnets.
- **Safe Local Lab Examples:**
  ```bash
  # Inspect open ports and service versions on your own loopback interface
  nmap -sV 127.0.0.1

  # Perform a lightweight ping sweep on your own local home subnet
  nmap -sn 192.168.1.0/24
  ```

---

### 1.2 Wireshark — *Deep Packet Inspection*
- **Official Link:** https://www.wireshark.org
- **Origin & Legacy:** Initiated in 1998 as **Ethereal** by **Gerald Combs** and rebranded as Wireshark in 2006. Currently parses approximately 4,000 distinct network protocols.
- **How It Works:** Places a network interface into capture mode to record raw frames on the wire, reconstructing streams and dissecting protocol headers layer by layer (Ethernet → IP → TCP/UDP → DNS/HTTP/TLS).
- **Why Practitioners Use It:**
  - Diagnosing packet loss, DNS resolution delays, and TLS handshake failures.
  - Detecting anomalous outbound traffic, cleartext credential leaks, or suspicious beaconing behavior.
  - Studying exact protocol mechanics at the byte level.
- **High-Value Display Filters:**
  ```text
  dns                     # Isolate DNS queries and responses
  http.request            # View unencrypted HTTP GET/POST requests
  tcp.flags.syn == 1      # Track new TCP connection handshakes
  ip.addr == 192.168.1.1  # Filter traffic associated with a specific local host
  ```

---

### 1.3 Burp Suite — *Web Traffic Interception*
- **Official Link:** https://portswigger.net/burp
- **Origin & Legacy:** Developed by PortSwigger. The free **Community Edition** is the standard starting point for web security learners and is listed in CISA's catalog of free cybersecurity tools.
- **How It Works:** Operates as an intercepting HTTP/HTTPS proxy between your browser and a web server, allowing you to pause, inspect, edit, and replay individual requests and responses in real time.
- **Why Practitioners Use It:**
  - Observing hidden API calls, session cookies, authorization headers, and client-side validations.
  - Testing input handling, access control boundaries, and session security on authorized web apps or practice environments (e.g., PortSwigger Web Security Academy).
- **Essential Community Modules:**
  - **Proxy:** Intercepts and logs live browser traffic.
  - **Repeater:** Modifies and resends individual HTTP requests iteratively to observe server responses.
  - **Decoder:** Performs inline Base64, URL, HTML, and Hex encoding/decoding.

---

## ⚙️ 2. Security OS, Exploitation & Reverse Engineering

### 2.1 Metasploit Framework — *Vulnerability Validation*
- **Official Link:** https://www.metasploit.com
- **Origin & Legacy:** Created in 2003 by **H.D. Moore** and acquired by **Rapid7** in 2009; the core framework remains free and open-source.
- **How It Works:** Organizes verified exploit modules, payloads, encoders, and auxiliary scanners into a unified CLI framework (`msfconsole`) to test whether known vulnerabilities can be triggered reliably.
- **Why Practitioners Use It:**
  - Proving real-world exploitability during authorized penetration tests rather than relying solely on theoretical scanner output.
  - Validating that security patches remediate critical flaws inside staging environments.

---

### 2.2 Kali Linux — *Dedicated Security Workstation*
- **Official Link:** https://www.kali.org
- **Origin & Legacy:** Released in March 2013 by Offensive Security as the successor to **BackTrack Linux**.
- **How It Works:** A Debian-based Linux distribution pre-packaged with over 600 security, forensics, wireless, and reverse-engineering utilities—including Nmap, Wireshark, Burp Suite, and Metasploit out of the box.
- **Why Practitioners Use It:**
  - Eliminating dependency conflicts when spinning up an isolated security testing virtual machine.
  - Maintaining clean separation between daily personal computing and security lab environments.

---

### 2.3 Ghidra — *Software Reverse Engineering*
- **Official Link:** https://ghidra-sre.org
- **Origin & Legacy:** Developed by the U.S. **National Security Agency (NSA)** and released publicly at the RSA Conference in March 2019, followed shortly by its full open-source code release on GitHub for public transparency and peer review.
- **How It Works:** Disassembles compiled machine code into assembly listings and decompiles functions back into structured pseudo-C code, enabling analysts to reconstruct program logic without original source files.
- **Why Practitioners Use It:**
  - Performing static malware analysis inside isolated sandbox VMs to uncover hidden network indicators, persistence mechanisms, and payload behavior.
  - Auditing compiled binaries and solving reverse-engineering challenges.

---

### 2.4 CyberChef — *Data Decoding & Cryptographic Utility*
- **Official Link:** https://gchq.github.io/CyberChef
- **Origin & Legacy:** Built by an analyst at the UK intelligence agency **GCHQ** during innovation time and open-sourced in 2016. Widely known as the *"Cyber Swiss Army Knife."*
- **How It Works:** Executes entirely client-side inside your web browser (and can be downloaded for 100% offline use), letting you chain over 300 data transformation operations into repeatable "recipes."
- **Why Practitioners Use It:**
  - De-obfuscating multi-layered encodings (Base64, Hex, XOR, ROT13, URL encoding, Gzip) found in suspicious scripts or phishing lures.
  - Generating cryptographic hashes, extracting IOCs (IPs/URLs/domains) from raw logs, and converting timestamps safely without sending data to external servers.

---

## ⚡ 3. Threat Intelligence & Exposure Verification

### 3.1 VirusTotal — *Multi-Engine Malware & URL Analysis*
- **Official Link:** https://www.virustotal.com
- **Origin & Legacy:** Founded in 2004 in Málaga, Spain, and acquired by **Google** in 2012.
- **How It Works:** Evaluates submitted files, cryptographic hashes, domains, and URLs simultaneously across 70+ antivirus engines, URL blocklists, and behavioral sandbox heuristics.
- **Why Practitioners Use It:**
  - Rapidly triaging suspicious executables, archives, or links before opening them on your device.
  - Checking file reputation via SHA-256 hashes during incident triage.
- **Operational Privacy Tip:** Never upload confidential documents or private files to VirusTotal—uploaded samples are accessible to threat-intelligence subscribers. Instead, compute the file's **SHA-256 hash** locally and search only the hash:
  ```bash
  # Linux / macOS
  sha256sum suspicious_file.exe

  # Windows PowerShell
  Get-FileHash .\suspicious_file.exe -Algorithm SHA256
  ```

---

### 3.2 Have I Been Pwned — *Credential Breach Intelligence*
- **Official Link:** https://haveibeenpwned.com
- **Origin & Legacy:** Created and maintained by security researcher **Troy Hunt**. Indexes over 1,000 breached websites and nearly 18 billion exposed accounts.
- **How It Works:** Allows users to query whether an email address or password hash appears in known public data breaches.
- **Why Practitioners Use It:**
  - Identifying compromised accounts immediately so passwords can be rotated and Multi-Factor Authentication (MFA) enabled.
  - Monitoring personal or organizational domains for future breach disclosures.

---

## 🚀 Safe Practice Roadmap & Home Lab Setup

Follow this progressive sequence to build practical skills safely and legally:

1. **Immediate Personal Hygiene (Day 1):**
   - Audit your primary email addresses on **Have I Been Pwned** and rotate any exposed passwords using a password manager + MFA.
   - Screen unfamiliar downloads or suspicious links on **VirusTotal** before execution.
2. **Passive Local Observation (Week 1):**
   - Install **Wireshark** on your personal machine and inspect normal DNS and HTTPS traffic on your home network to learn baseline traffic patterns.
3. **Isolated Virtual Lab Construction (Week 2+):**
   - Install a hypervisor (VirtualBox or VMware Workstation Player).
   - Deploy **Kali Linux** alongside an intentionally vulnerable practice target (such as *OWASP Juice Shop* or *Metasploitable*) on a **Host-Only / Internal Virtual Network** so no test traffic ever leaves your physical machine.

---


## 🤝 Contributing & License

- **Contributions:** Suggestions for improving safe lab workflows, filter examples, or defensive checklists are welcome via Pull Requests or Issues.
- **License:** Distributed under the [MIT License](LICENSE).
