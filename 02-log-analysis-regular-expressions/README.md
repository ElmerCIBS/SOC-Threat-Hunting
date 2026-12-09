# SOC Log Analysis: Searching & Filtering Logs with Regular Expressions (Regex)

**Cisco CyberOps – Hands-on Lab | 27.2.9**  
**Focus:** Log Analysis · Threat Hunting · Regular Expressions · Linux CLI

[![Platform](https://img.shields.io/badge/Platform-Linux-black?logo=linux)](https://www.linux.org/)
[![Tool](https://img.shields.io/badge/Tool-Linux%20CLI%20%2F%20less-blue?logo=gnu-bash)](https://www.gnu.org/software/bash/)
[![Focus](https://img.shields.io/badge/Focus-Log%20Analysis%20%26%20Regex-purple)](https://github.com/ElmerCIBS)

---

## Lab Documentation

This section contains the documentation and practical exercises for a SOC log-analysis lab based on the Cisco CyberOps **27.2.9** curriculum.

The exercise focuses on understanding regular expression (Regex) metacharacters, interpreting search patterns, and filtering security-relevant events inside web server access logs using Linux command-line tools.

**Full Lab Presentation / Documentation (PDF):**

[View / Download – Regular Expressions Lab (27.2.9)](./27.2.9_Regex_Log_Analysis_Lab.pdf)

---

## Overview

Security Operations Center (SOC) analysts routinely inspect massive volumes of system, firewall, and web server logs where manual line-by-line review is impractical. **Regular Expressions (Regex)** provide a structured pattern-matching syntax to rapidly isolate IP addresses, timestamps, HTTP methods, domains, and anomalous behavior.

In this lab, regex patterns were analyzed theoretically and validated directly against a sample Apache/Logstash access log (`logstash-tutorial.log`) inside the **CyberOps Workstation** Linux environment.

## Objectives

- Understand the role of Regular Expressions in cybersecurity log analysis and threat hunting.
- Identify and apply core regex metacharacters, anchors, character classes, and quantifiers.
- Interpret compound regex patterns piece by piece before executing queries.
- Filter and navigate real log entries in a Linux terminal using `less` with regex search expressions.

## Lab Environment and Tools

| Component | Details / Purpose |
|---|---|
| CyberOps Workstation VM | Linux-based SOC analysis environment |
| Linux Terminal (`bash`) | Command-line navigation and log inspection |
| Pager Utility (`less`) | Interactive log viewing and regex pattern searching (`/pattern`) |
| Target Log File | `logstash-tutorial.log` (located in `~/lab.support.files/`) |

---

## Regex Reference & Pattern Interpretation

### 1. Core Metacharacters

| Regex Token | Function |
|---|---|
| `^` | Anchors match to the start of a line |
| `$` | Anchors match to the end of a line |
| `.` | Matches any single character (wildcard) |
| `\.` | Matches a literal period/dot (escaped metacharacter) |
| `*` | Matches zero or more repetitions of the preceding element |
| `[ ]` | Defines a character class (matches any single character inside the brackets) |
| `\d` | Matches any single digit (`0–9`) |
| `\D` | Matches any non-digit character |
| `{m}` | Matches exactly `m` consecutive repetitions |
| `{n,m}` | Matches between `n` and `m` repetitions |
| `abc\|123` | Alternation operator; matches either `abc` or `123` |

### 2. Pattern Breakdown

| Regex Pattern | Matched Log Data / Behavior |
|---|---|
| `^83` | Lines beginning with `83` (e.g., source IP addresses starting with octet `83.`) |
| `[A-Z]{2,4}` | Sequences of 2 to 4 consecutive uppercase letters (e.g., HTTP methods like `GET` or `POST`, or month/timezone codes) |
| `2015` | Literal string `2015` (year field in log timestamps) |
| `05:22:2[0-9]` | Timestamps falling within the 10-second window from `05:22:20` through `05:22:29` |
| `\.com` | Literal `.com` domain suffix |
| `complete\|GET` | Entries containing either the string `complete` or the HTTP method `GET` |
| `0{4}` | Four consecutive zeros (`0000`, such as the `+0000` UTC timezone offset) |

---

## Hands-on Procedure

### 1. Access the Lab Directory & Open the Log File

Log in to the CyberOps Workstation VM (`analyst`), open a terminal, navigate to the lab support directory, and open the target log file with `less`:

```bash
cd lab.support.files/
less logstash-tutorial.log
```

### 2. Execute Regex Searches Inside `less`

Inside the `less` pager, type `/` followed by the regular expression to highlight and jump to matching entries:

```text
/^83
/[A-Z]{2,4}
/2015
/05:22:2[0-9]
/\.com
/complete|GET
/0{4}
```

**Navigation Controls in `less`:**
- `n` — Jump to the next pattern match.
- `N` — Jump to the previous pattern match.
- `q` — Exit `less` and return to the shell prompt.

### 3. Sample Matched Log Entry

Running patterns such as `/^83`, `/\.com`, or `/complete|GET` highlights structured web access events like:

```text
83.149.9.216 - - [04/Jan/2015:05:13:42 +0000] "GET /presentations/logstash-monitorama-2013/images/kibana-dashboard3.png HTTP/1.1" 200 171717 "[http://semicomplete.com/presentations/logstash-monitorama-2013/](http://semicomplete.com/presentations/logstash-monitorama-2013/)" "Mozilla/5.0 ..."
```

---

## Key Takeaways

1. **Precision Filtering:** Anchors (`^`, `$`), character ranges (`[0-9]`, `[A-Z]`), and quantifiers (`{2,4}`) eliminate false-positive text matches when querying large log datasets.
2. **Escaping Literals:** Characters such as `.` act as wildcards unless escaped (`\.`), which is critical when searching for IP addresses, file extensions, or domain names.
3. **SOC Workflow Integration:** Mastering regex syntax directly transfers to SIEM query languages (Elastic/Kibana, Splunk), IDS/IPS rule writing (Snort/Suricata), and CLI log triage (`grep -E`, `awk`, `sed`).

---

## Disclaimer

This repository documents an educational Cisco CyberOps lab (`27.2.9`) performed in a controlled virtual environment for defensive security and log-analysis training.

---

**Author:** Elmer C.  
**GitHub:** [ElmerCIBS](https://github.com/ElmerCIBS)
