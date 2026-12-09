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
