# SOC & Threat Hunting Portfolio

Hands-on Security Operations Center (SOC) investigations and security architecture studies focused on network traffic analysis, PCAP inspection, log correlation, intrusion detection, firewall mitigation, PKI verification, and Identity & Access Management (IAM).

---

## 📂 Featured Investigations & Architecture Studies

| # | Investigation / Study | Focus Area | Tools & Frameworks | Deliverable |
| :- | :--- | :--- | :--- | :--- |
| 01 | [Extract an Executable from a PCAP](./01-extract-executable-from-pcap/README.md) | Network Forensics & HTTP Object Extraction | Wireshark, Linux CLI (`file`, `sha256sum`) | [Write-up](./01-extract-executable-from-pcap/README.md) · [Lab PDF](./01-extract-executable-from-pcap/Extract_an_Executable_from_a_PCAP_EN.pdf.pdf) |
| 02 | [Searching & Filtering Logs with Regex](./02-log-analysis-regular-expressions/README.md) | Log Analysis & Pattern Hunting | Linux CLI (`less`), Regular Expressions | [Write-up](./02-log-analysis-regular-expressions/README.md) · [Lab PDF](./02-log-analysis-regular-expressions/27.2.9_Regex_Log_Analysis_Lab.pdf) |
| 03 | [Snort IDS Rules & Firewall Mitigation](./03-snort-ids-and-firewall-rules/README.md) | Intrusion Detection & Incident Containment | Snort, `iptables`, `tcpdump`, Mininet | [Write-up](./03-snort-ids-and-firewall-rules/README.md) · [Lab PDF](./03-snort-ids-and-firewall-rules/26.1.7_Snort_and_Firewall_Rules_Lab.pdf) |
| 04 | [Certificate Authority Stores & MITM Detection](./04-certificate-authority-stores-https/README.md) | PKI Verification & TLS Interception Analysis | OpenSSL (`s_client`, `x509`), Chrome CA Store | [Write-up](./04-certificate-authority-stores-https/README.md) · [Lab PDF](./04-certificate-authority-stores-https/21.4.7_Certificate_Authority_Stores_Lab.pdf) |
| 05 | [Defense in Depth & Access Controls](./05-defense-in-depth-and-access-controls/README.md) | Layered Security Architecture & IAM | NIST SP 800-53 / 800-207, CISA ZTMM, RBAC/MFA | [Write-up](./05-defense-in-depth-and-access-controls/README.md) · [Presentation PDF](./05-defense-in-depth-and-access-controls/Defense_in_Depth_and_Access_Controls.pdf) |

---

## 🛠️ Core Competencies & Toolset

- **Network Security Monitoring & Defense:** Snort IDS alert triage, `iptables` firewall rule creation, `tcpdump` packet capture, Mininet network simulation.
- **Packet & Protocol Analysis:** Wireshark, TCP/HTTP stream reconstruction, HTTP object extraction.
- **Cryptography & PKI Verification:** OpenSSL certificate chain inspection, SHA-1/SHA-256 fingerprint validation, Root CA store auditing, HTTPS MITM analysis.
- **Log Analysis & Threat Hunting:** Regular Expressions (Regex), CLI log triage (`less`, `grep`), event pattern correlation.
- **Security Architecture & IAM:** Defense-in-Depth design, Access Control models (DAC, MAC, RBAC, ABAC), Least Privilege, MFA, Zero Trust principles (NIST SP 800-207 / CISA ZTMM).
- **Host & Malware Triage:** File signature verification, cryptographic hashing (MD5/SHA-256), static artifact inspection.

---

## ⚠️ Disclaimer

All packet captures, logs, certificates, and architectural case studies in this repository originate from controlled educational environments (such as Cisco CyberOps and academic cybersecurity coursework) for defensive security training.
