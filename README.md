# SOC-Threat-Hunting
Hands-on SOC investigation focused on network traffic analysis, PCAP inspection, TCP stream reconstruction, HTTP object extraction, and basic malware analysis using Linux and Wireshark.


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

[View / Download – Extract an Executable from a PCAP](docs/Extract_an_Executable_from_a_PCAP_EN.pdf)

---

## Overview

This lab demonstrates how to inspect a packet capture (PCAP), identify an HTTP file-download request, reconstruct the TCP conversation, and recover an executable transferred over the network.

The investigation was performed in a **Linux-based CyberOps analysis virtual machine** using **Wireshark** and Linux file-management and hashing utilities. The main capture used was `nimda.download.pcap`.

> **Safety:** Treat recovered executables as untrusted evidence. Do not run unknown files on a personal or production machine. Any dynamic analysis must take place in a properly isolated sandbox.

## Objectives

- Inspect a network traffic capture.
- Identify TCP connection establishment and HTTP requests.
- Reconstruct the client/server conversation with Wireshark.
- Extract a transferred executable from the PCAP.
- Verify the recovered file and document relevant indicators.

## Lab Environment and Tools

| Component | Purpose |
|---|---|
| CyberOps analysis VM | Linux-based analysis environment |
| Linux terminal | File management and verification |
| Wireshark | Network traffic inspection |
| PCAP file | `nimda.download.pcap` |
| Recovered file | `W32.Nimda.Amm.exe` |

## Procedure

### 1. Locate the Packet Captures

Open a terminal in the Linux analysis VM and navigate to the directory containing the lab captures:

```bash
cd /home/analyst/lab.support.files/pcaps
ls -lh
```

Review the available PCAP files and select `nimda.download.pcap` for this investigation.

**Purpose:** Confirm the capture is available before opening it in the packet analyzer.

### 2. Open the PCAP in Wireshark

Launch Wireshark from the terminal:

```bash
wireshark nimda.download.pcap &
```

The `&` runs the graphical application in the background so the terminal remains available.

Wireshark provides packet-level details, including timestamps, source and destination addresses, transport and application protocols, packet lengths, and protocol-specific fields.

### 3. Identify the HTTP GET Request

Inspect the packet list and examine the fourth packet in the capture.

The lab identifies the first three packets as the TCP connection-establishment exchange and the fourth packet as an HTTP GET request.

| Field | Observed Value |
|---|---|
| Packet | 4 |
| Protocol | HTTP |
| Method | GET |
| Source | `209.165.200.235` |
| Destination | `209.165.202.133` |
| Requested file | `W32.Nimda.Amm.exe` |

**Finding:** The capture contains an HTTP request for an executable file. This provides a clear lead for reconstructing the associated TCP conversation.

### 4. Reconstruct the TCP Stream

In Wireshark:

1. Select the relevant TCP packet.
2. Right-click the packet.
3. Choose **Follow → TCP Stream**.

Wireshark reassembles the data exchanged in the selected TCP conversation. This makes it possible to inspect the application-layer request and response as a continuous stream rather than as separate packets.

### 5. Inspect the Reconstructed Data

The reconstructed stream contains:

- Readable HTTP request and response headers.
- Binary content transferred by the server.
- The `MZ` signature associated with Windows executable files.
- References consistent with the Portable Executable (PE) format.

The response shown in the lab includes `HTTP/1.1 200 OK` and a content type of `application/octet-stream`.

**Interpretation:** The non-readable characters in the stream are expected when binary file content is displayed as text. They represent transferred bytes, not necessarily corruption or random noise.

### 6. Export the Executable from HTTP Objects

Use Wireshark's HTTP object export feature:

1. Select the HTTP GET packet.
2. Open **File → Export Objects → HTTP**.
3. Find `W32.Nimda.Amm.exe` in the object list.
4. Select the file and choose **Save As**.
5. Save it to:

```text
/home/analyst/Documents
```

**Result:** The executable is recovered from the HTTP data contained in the PCAP. Exporting the object does not execute it.

### 7. Verify the Recovered File and Calculate Its Hash

Navigate to the destination directory and calculate the SHA-256 hash:

```bash
cd /home/analyst/Documents
sha256sum W32.Nimda.Amm.exe
```

The lab records this SHA-256 value:

```text
db06c3534964e3fc79d2763144ba53742d7fa250ca336f4a0fe724b75aaff386
```

A cryptographic hash provides a stable identifier for the exact file examined. It can be used to compare samples and search threat-intelligence services.

### 8. Review the Static Analysis Observations

The source lab reports the following observations:

| Attribute | Reported Result |
|---|---|
| Recovered filename | `W32.Nimda.Amm.exe` |
| Static identification | `Cmd.Exe` (as reported by VirusTotal) |
| File format | PE32+ (Windows x86-64) |
| Libraries | `KERNEL32.dll`, `NTDLL.dll`, `msvcrt.dll` |
| Sections | `.text`, `.rdata`, `.data`, `.rsrc`, `.reloc` |
| VirusTotal detections | `0/68` at the time shown in the lab |
| SHA-256 | `db06c3534964e3fc79d2763144ba53742d7fa250ca336f4a0fe724b75aaff386` |

**Important interpretation:** The filename, the reported `Cmd.Exe` identification, and the PE metadata are separate pieces of evidence. The `0/68` result is a point-in-time scan result, not proof that the file is harmless. A definitive assessment would require additional validation, provenance checks, and—if appropriate—controlled behavioral analysis in an isolated sandbox.

---

## Key Findings

1. An HTTP GET request for `W32.Nimda.Amm.exe` was identified in the capture.
2. The associated TCP stream exposed the HTTP response and binary file content.
3. The executable was exported from Wireshark's HTTP objects.
4. The recovered file's SHA-256 was calculated in Linux.
5. Static-analysis observations were documented without treating a zero-detection result as proof of safety.

## Conclusion

This exercise demonstrates how network traffic analysis can support digital forensics and incident response. By moving from packet inspection to TCP stream reconstruction and HTTP object extraction, an analyst can recover a file transferred over the network and preserve it for further examination.

The Linux environment was an essential part of the workflow: it provided access to the PCAP files, allowed Wireshark to be launched from the terminal, and supplied the `sha256sum` utility to calculate a verifiable file hash.

The main lesson is that **recovery is not the same as verdict**. Extracting a file and identifying its format are only early steps in an investigation. File names, static metadata, and antivirus scan results must be interpreted together, and none should be treated as conclusive in isolation. Further validation and safe, isolated analysis are necessary before classifying a recovered executable as benign or malicious.

## Skills Demonstrated

- Network traffic analysis
- PCAP investigation
- TCP stream reconstruction
- HTTP protocol inspection
- File extraction from packet captures
- Linux command-line navigation and file verification
- SHA-256 hashing
- Basic Windows PE file identification
- Evidence documentation and cautious interpretation


```

## Disclaimer

This repository documents an educational Cisco CyberOps lab. The recovered executable is discussed as forensic evidence only. Do not execute unknown files outside a controlled, isolated malware-analysis environment.

---

**Author:** Elmer C.  
**GitHub:** [ElmerCIBS](https://github.com/ElmerCIBS)
