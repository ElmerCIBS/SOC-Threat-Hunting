---

### 3. `README.md` principal actualizado (`SOC-Threat-Hunting/README.md`)

Reemplaza el contenido del `README.md` de la raíz de tu repositorio para incluir esta segunda investigación en la tabla:

```markdown
# SOC & Threat Hunting Portfolio

Hands-on Security Operations Center (SOC) investigations focused on network traffic analysis, PCAP inspection, log correlation, threat hunting, and malware triage.

---

## 📂 Featured Investigations

| # | Investigation | Focus Area | Tools Used | Deliverable |
| :- | :--- | :--- | :--- | :--- |
| 01 | [Extract an Executable from a PCAP](./01-extract-executable-from-pcap/README.md) | Network Forensics & HTTP Object Extraction | Wireshark, Linux CLI (`file`, `sha256sum`) | [Write-up](./01-extract-executable-from-pcap/README.md) · [Lab PDF](./01-extract-executable-from-pcap/Extract_an_Executable_from_a_PCAP_EN.pdf.pdf) |
| 02 | [Searching & Filtering Logs with Regex](./02-log-analysis-regular-expressions/README.md) | Log Analysis & Pattern Hunting | Linux CLI (`less`), Regular Expressions | [Write-up](./02-log-analysis-regular-expressions/README.md) · [Lab PDF](./02-log-analysis-regular-expressions/27.2.9_Regex_Log_Analysis_Lab.pdf) |

---

## 🛠️ Core Competencies & Toolset

- **Network & Packet Analysis:** Wireshark, tcpdump, TCP/HTTP stream reconstruction, protocol analysis.
- **Log Analysis & Threat Hunting:** Regular Expressions (Regex), CLI log triage (`less`, `grep`), event pattern correlation.
- **Host & Malware Triage:** File signature verification, cryptographic hashing (MD5/SHA-256), static artifact inspection.
- **Environment:** Linux (CyberOps Workstation / Ubuntu), SIEM & log analysis workflows.

---

## ⚠️ Disclaimer

All packet captures, logs, artifacts, and samples analyzed in this repository originate from controlled lab environments (e.g., Cisco CyberOps) for educational and defensive research purposes.
