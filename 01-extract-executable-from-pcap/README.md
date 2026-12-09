# SOC Network Forensics: Extract an Executable from a PCAP

**Cisco CyberOps – Hands-on Lab | 27.2.10**  
**Focus:** Network Traffic Analysis · Digital Forensics · Linux · Wireshark

[![Platform](https://img.shields.io/badge/Platform-Linux-black?logo=linux)](https://www.linux.org/)
[![Tool](https://img.shields.io/badge/Tool-Wireshark-blue?logo=wireshark)](https://www.wireshark.org/)
[![Focus](https://img.shields.io/badge/Focus-Network%20Forensics-purple)](https://github.com/ElmerCIBS)

---

## Lab Documentation

This repository contains the documentation and technical evidence for a network forensics exercise based on the Cisco CyberOps 27.2.10 lab.

The exercise focuses on analyzing network traffic, identifying HTTP file transfers, reconstructing TCP communications, and extracting an executable from a PCAP capture using Wireshark in a Linux environment.

**Full Lab Documentation (PDF):**

[View / Download – Extract an Executable from a PCAP](./Extract_an_Executable_from_a_PCAP_EN.pdf.pdf)
---

## Overview

This lab demonstrates how to inspect a packet capture (PCAP), identify an HTTP file-download request, reconstruct the TCP conversation, and recover an executable transferred over the network.

The investigation was performed in a **Linux-based CyberOps analysis virtual machine** using **Wireshark** and Linux file-management and hashing utilities. The main capture used was `nimda.download.pcap`.

> **Safety:** Treat recovered executables as untrusted evidence. Do not run unknown files on a personal or production machine. Any dynamic analysis must take place in a properly isolated sandbox.

---

## Objectives

- Inspect a network traffic capture.
- Identify TCP connection establishment and HTTP requests.
- Reconstruct the client/server conversation with Wireshark.
- Extract a transferred executable from the PCAP.
- Verify the recovered file and document relevant indicators.

---

## Lab Environment and Tools

| Component | Purpose |
| :--- | :--- |
| CyberOps analysis VM | Linux-based analysis environment |
| Linux terminal | File management and verification |
| Wireshark | Network traffic inspection |
| PCAP file | `nimda.download.pcap` |
| Recovered file | `W32.Nimda.Amm.exe` |

---

## Procedure

### 1. Locate the Packet Captures

Open a terminal in the Linux analysis VM and navigate to the directory containing the lab captures:

```bash
cd /home/analyst/lab.support.files/pcaps
ls -lh
```

Confirm that `nimda.download.pcap` is present in the working directory before opening it in Wireshark.

### 2. Inspect TCP Handshake & HTTP GET Request

Launch Wireshark (`wireshark nimda.download.pcap &`) and review the packet sequence:

- **Packets 1–3:** Standard TCP three-way handshake (`SYN`, `SYN-ACK`, `ACK`) establishing the session between client (`209.165.200.235`) and server (`209.165.202.133`).
- **Packet 4:** Clear-text HTTP `GET` request initiating the download of `W32.Nimda.Amm.exe`.

### 3. Reconstruct the TCP Stream

Select the initial TCP `SYN` packet (or the HTTP `GET` packet), right-click, and navigate to **Follow > TCP Stream**:

- Reassembles the full client-server HTTP conversation, showing request headers, server response (`200 OK`), and the raw binary payload.
- Inspecting readable ASCII strings embedded inside the binary stream (such as the `MZ` DOS header and Windows command-interpreter strings) confirms the payload is a Windows PE executable (`cmd.exe` renamed as `W32.Nimda.Amm.exe` for safe lab training).

### 4. Extract the Executable via HTTP Object Export

1. Close the **Follow TCP Stream** window to return to the main packet list.
2. Navigate to **File > Export Objects > HTTP...**.
3. Select `W32.Nimda.Amm.exe` from the HTTP object list and click **Save** to export the binary to `/home/analyst`.

### 5. Verify the Extracted File & Generate Hashes

Return to the Linux terminal to confirm the file type and compute cryptographic hashes for threat-intelligence lookup and chain-of-custody documentation:

```bash
cd /home/analyst
ls -lh W32.Nimda.Amm.exe
file W32.Nimda.Amm.exe
sha256sum W32.Nimda.Amm.exe
```

---

## Key Findings & Forensic Indicators

| Indicator / Artifact | Value / Observation |
| :--- | :--- |
| **Source IP (Client)** | `209.165.200.235` |
| **Destination IP (Server)** | `209.165.202.133` |
| **Application Protocol** | HTTP (`GET` over TCP) |
| **Extracted Artifact** | `W32.Nimda.Amm.exe` (Windows PE32 executable; benign `cmd.exe` sample used for lab safety) |
| **Recommended Next Step** | Submit the SHA-256 hash to threat-intelligence platforms (e.g., VirusTotal) and detonate only inside an isolated malware analysis sandbox |

---

## Skills Demonstrated

- **Packet-Level Forensics:** Identifying TCP session setup and clear-text HTTP file transfers inside PCAP captures.
- **Stream Reconstruction:** Using Wireshark's **Follow TCP Stream** and string inspection to identify executable file signatures (`MZ` header) and embedded metadata.
- **Artifact Extraction & Integrity:** Recovering transferred binaries via **Export Objects > HTTP** and verifying file type and SHA-256 hashes in Linux.

---

**Author:** Elmer C.  
**GitHub:** [ElmerCIBS](https://github.com/ElmerCIBS)
