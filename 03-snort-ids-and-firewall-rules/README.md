# SOC Network Security Monitoring: Snort IDS Rules & Firewall Mitigation

**Cisco CyberOps – Hands-on Lab | 26.1.7**  
**Focus:** Intrusion Detection (Snort) · Firewall Filtering (`iptables`) · Packet Capture (`tcpdump`) · Incident Containment

[![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20Mininet-black?logo=linux)](https://www.linux.org/)
[![IDS](https://img.shields.io/badge/IDS-Snort-red)](https://www.snort.org/)
[![Firewall](https://img.shields.io/badge/Firewall-iptables-blue?logo=gnu-bash)](https://www.netfilter.org/)

---

## Lab Documentation

This section contains the technical documentation and implementation results for a Network Security Monitoring (NSM) exercise based on the Cisco CyberOps **26.1.7** lab[cite: 29].

The lab demonstrates an end-to-end SOC detection-to-containment workflow: simulating malicious network traffic in Mininet, detecting the intrusion via Snort IDS alerts, capturing forensic packet evidence with `tcpdump`, and blocking the malicious server using `iptables` firewall rules[cite: 29, 30, 31, 32, 33, 34].

**Full Lab Presentation / Documentation (PDF):**

[View / Download – Snort Rules & Firewalls Lab (26.1.7)](./26.1.7_Snort_and_Firewall_Rules_Lab.pdf)

---

## Overview & Simulated Topology

The lab uses a virtualized enterprise network built in **Mininet** inside the **CyberOps Workstation** VM[cite: 30]. The topology segments internal users, internal servers, and a DMZ behind a central gateway (`R1`) acting as Router, Firewall, and Snort IDS sensor, connected through an ISP router (`R4`) to external hosts[cite: 30]:

| Node / Interface | Network / IP | Role in Topology |
|---|---|---|
| `R1` | `192.168.0.1` / `192.168.1.1` / `209.165.200.225` / `209.165.201.11` | Enterprise Router, `iptables` Firewall & Snort IDS[cite: 30] |
| `H1` – `H4` | `192.168.0.11` – `.14` (`192.168.0.0/24`) | Internal Users[cite: 30] |
| `H5` – `H6` | `209.165.200.235` – `.236` (`209.165.200.224/27`) | DMZ Servers[cite: 30] |
| `H7` – `H8` | `192.168.1.17` – `.18` (`192.168.1.0/24`) | Internal Servers[cite: 30] |
| `R4` | `209.165.201.1` | ISP Router[cite: 30] |
| `H9` | `198.51.100.171` (`198.51.100.0/24`) | Simulated External Attacker[cite: 30] |
| `H10` | `209.165.202.133` (`209.165.202.128/27`) | External Web Server (hosting malware on TCP `6666`)[cite: 30, 31] |
| `H11` | `203.0.113.202` (`203.0.113.0/24`) | External Web Server[cite: 30] |

---

## Objectives

- Deploy and monitor a simulated enterprise network environment in Mininet[cite: 29, 30].
- Detect malicious HTTP file downloads using Snort IDS signatures and real-time alert logs[cite: 31].
- Capture full packet-level evidence (`PCAP`) of suspicious traffic with `tcpdump`[cite: 32].
- Implement and validate a stateful `iptables` firewall rule on `R1` to block communication with the malicious C2/malware host[cite: 33].

---

## Investigation & Mitigation Procedure

### 1. Intrusion Detection with Snort IDS

After launching the Mininet topology, starting Snort on `R1`, and running the simulated malicious web server on `H10`, Snort's alert log was monitored in real time on `R1`[cite: 31]:

```bash
tail -f /var/log/snort/alert
```

From DMZ host `H5` (`209.165.200.235`), a simulated malware download was triggered against `H10` (`209.165.202.133`) over TCP port `6666`[cite: 31]:

```bash
wget 209.165.202.133:6666/W32.Nimda.Amm.exe
```

Snort inspected the payload transiting `R1` and immediately generated a high-priority alert (`SID 1000003`)[cite: 31]:

```text
04/28-17:00:04.092153 [**] [1:1000003:0] Malicious Server Hit! [**] [Priority: 0] {TCP} 209.165.200.235:34484 -> 209.165.202.133:6666
```

### 2. Forensic Packet Capture with `tcpdump`

To preserve network evidence of the communication for deeper inspection, `tcpdump` was started on interface `H5-eth0` before repeating the download[cite: 32]:

```bash
tcpdump -i H5-eth0 -w nimda.download.pcap &
```

**Captured Indicators of Compromise (IoCs):**
- **Source IP:** `209.165.200.235` (`H5`)[cite: 31, 32]
- **Destination IP:** `209.165.202.133` (`H10`)[cite: 31, 32]
- **Destination Port / Protocol:** `TCP 6666`[cite: 31, 32]
- **Triggered Signature:** `Malicious Server Hit!` (`[1:1000003:0]`)[cite: 31, 32]
- **Artifact Saved:** `nimda.download.pcap` (`316 packets captured`, `371,784 bytes`)[cite: 32]

### 3. Containment & Blocking via `iptables` Firewall

Following alert triage, a firewall rule was inserted at the top of the `FORWARD` chain on `R1` to drop all TCP traffic destined for `209.165.202.133` on port `6666`[cite: 33]:

```bash
sudo iptables -I FORWARD -p tcp -d 209.165.202.133 --dport 6666 -j DROP
```

**Rule Breakdown:**
- `-I FORWARD`: Inserts the rule at the top of the `FORWARD` chain to filter traffic routed through `R1`[cite: 33].
- `-p tcp`: Matches TCP packets[cite: 33].
- `-d 209.165.202.133 --dport 6666`: Targets the malicious server IP and port[cite: 33].
- `-j DROP`: Silently discards matching packets[cite: 33].

The active ruleset was verified with:

```bash
sudo iptables -L FORWARD -v -n
```

### 4. Mitigation Validation

Re-attempting the connection from `H5` confirmed that the firewall rule successfully blocked traffic to the malicious host[cite: 33]:

```bash
wget [http://209.165.202.133:6666/](http://209.165.202.133:6666/)
```

```text
Connecting to 209.165.202.133:6666... failed: Connection timed out.
```

---

## Key Takeaways

1. **Layered Defense (IDS + Firewall):** Snort provides deep packet inspection and signature-based alerting (`Detect`), while `iptables` enforces perimeter access control (`Prevent/Contain`)[cite: 34].
2. **Evidence Preservation:** Capturing raw traffic with `tcpdump` into a `.pcap` file ensures technical evidence is preserved before altering network controls or isolating hosts[cite: 32, 34].
3. **Closed-Loop Validation:** Every containment rule applied during incident response must be tested (`wget` timeout verification) to confirm that unauthorized communication channels are fully closed[cite: 33].

---

## Disclaimer

This repository documents an educational Cisco CyberOps lab (`26.1.7`) performed in an isolated virtual environment for defensive security monitoring and incident-response training[cite: 29, 30, 34].

---

**Author:** Elmer C.  
**GitHub:** [ElmerCIBS](https://github.com/ElmerCIBS)
