# Free Cybersecurity Tools & Safe Practices Guide

A clean reference guide covering **9 free cybersecurity tools**, their official links, what they do, when/why to use them, and safe usage rules.

> **Important Rule:** Use these tools **only** on devices, networks, or systems you own or have **explicit written permission** to test. Unauthorized scanning or testing is illegal in most countries, even out of curiosity.

---

## All 9 Tools: Link, Function & Why Use

| # | Tool | Official Link | What It Does | Why Use It |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Nmap** | https://nmap.org | Scans networks to find live hosts, open ports, and running services | Check open ports and services on your own network or lab |
| 2 | **Wireshark** | https://www.wireshark.org | Captures and inspects network packets across ~4,000 protocols | Troubleshoot connections or spot unusual outbound traffic |
| 3 | **Burp Suite** | https://portswigger.net/burp | Intercepts browser-to-server HTTP/HTTPS traffic (free Community Edition) | Inspect web requests and test web apps for flaws in authorized labs |
| 4 | **Metasploit** | https://www.metasploit.com | Exploitation framework with ready-made vulnerability testing modules | Verify whether known flaws are exploitable in authorized test labs |
| 5 | **Kali Linux** | https://www.kali.org | Security Linux OS pre-loaded with hundreds of security tools | Run a dedicated security testing lab without manual tool setup |
| 6 | **Ghidra** | https://ghidra-sre.org | Disassembles and decompiles binaries into more readable code | Analyze suspicious programs or malware safely in an isolated lab |
| 7 | **CyberChef** | https://gchq.github.io/CyberChef | Browser/offline tool with 300+ data, encoding, and analysis operations | Decode strings, convert data formats, and analyze text/hashes |
| 8 | **VirusTotal** | https://www.virustotal.com | Scans files, hashes, and URLs across 70+ antivirus engines/blocklists | Check unknown files or suspicious links before opening them |
| 9 | **Have I Been Pwned** | https://haveibeenpwned.com | Checks if an email/account appeared in known data breaches | See if your email was exposed and update passwords/2FA right away |

---

## Detailed Notes

- [01 - Network & Web Tools](notes/01-network-and-web-tools.md)
- [02 - Exploitation, OS & Reverse Engineering](notes/02-exploitation-and-reverse-engineering.md)
- [03 - Quick Checks & Ethics](notes/03-quick-checks-and-ethics.md)

## Safe Starting Steps

1. Check your email on **Have I Been Pwned** and scan suspicious files or links on **VirusTotal**.
2. Install **Wireshark** and observe normal network traffic on your **own** computer.
3. Only test scanning, web interception, or exploitation on your own lab systems or with written authorization.

## License

This repository uses the [MIT License](LICENSE).
