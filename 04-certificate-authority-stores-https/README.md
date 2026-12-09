# SOC Cryptography & TLS Inspection: Certificate Authority (CA) Stores & MITM Detection

**Cisco CyberOps – Hands-on Lab | 21.4.7**  
**Focus:** Public Key Infrastructure (PKI) · Certificate Verification · OpenSSL · HTTPS MITM Detection

[![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20Chrome-black?logo=linux)](https://www.linux.org/)
[![Tool](https://img.shields.io/badge/Tool-OpenSSL-blue?logo=openssl)](https://www.openssl.org/)
[![Focus](https://img.shields.io/badge/Focus-PKI%20%26%20TLS%20Security-purple)](https://github.com/ElmerCIBS)

---

## Lab Documentation

This section contains the documentation, technical verification commands, and reflection answers for a cryptography and TLS trust lab based on the Cisco CyberOps **21.4.7** curriculum[cite: 31, 36, 37, 39].

The lab covers inspecting trusted Root Certificate Authorities (CAs) in web browsers, understanding how HTTPS proxy interception / Man-in-the-Middle (MITM) attacks operate, and using `openssl` to retrieve server certificates and validate SHA-1 fingerprints[cite: 32, 33, 34, 35, 36, 37, 38].

**Full Lab Presentation / Documentation (PDF):**

[View / Download – Certificate Authority Stores Lab (21.4.7)](./21.4.7_Certificate_Authority_Stores_Lab.pdf)

---

## Overview & PKI Trust Concepts

HTTPS relies on **Certificate Authorities (CAs)** to validate server identities and issue digitally signed X.509 certificates[cite: 32, 37]:

- **Root CA:** Top-level trusted authority pre-installed in operating systems and web browsers[cite: 32].
- **Intermediate CA:** Subordinate authority signed by a Root CA that issues end-entity server certificates[cite: 32].
- **Digital Certificate:** Binds a domain name to a public key and organization identity to establish encrypted TLS/HTTPS connections[cite: 32].

### How HTTPS Interception / MITM Works

In a **Man-in-the-Middle (MITM)** or enterprise SSL-inspection proxy scenario, an intermediary intercepts the client's HTTPS session, presents a certificate signed by a CA installed in the client's local trust store, and establishes a separate encrypted tunnel to the destination server—allowing traffic decryption and inspection[cite: 34, 35].

## Objectives

- Inspect trusted Root Certificate Authorities inside the browser's certificate store[cite: 33].
- Understand the mechanics of HTTPS proxy interception and MITM attacks[cite: 34, 35].
- Retrieve a remote server's TLS certificate from the command line using `openssl s_client`[cite: 36].
- Compute and compare SHA-1 certificate fingerprints (`openssl x509`) to detect potential TLS interception[cite: 37, 38].

## Lab Environment and Tools

| Component | Details / Purpose |
|---|---|
| CyberOps Workstation VM / Host Browser | Inspecting trusted Root CA stores (`chrome://settings/certificates`)[cite: 33] |
| OpenSSL (`openssl s_client`) | Establishing TLS handshakes and extracting remote X.509 PEM certificates[cite: 36] |
| OpenSSL (`openssl x509`) | Parsing certificate metadata and computing SHA-1 cryptographic fingerprints[cite: 37] |
| Stream Editor (`sed`) | Extracting clean `BEGIN CERTIFICATE` / `END CERTIFICATE` blocks[cite: 36] |

---

## Hands-on Procedure

### 1. Inspect Trusted Root CAs in Chrome

Navigate to the browser's certificate manager to review pre-trusted Certificate Authorities:

```text
Chrome → Settings → Privacy and security → Security → Manage certificates → Authorities
```

*(Direct URL: `chrome://settings/certificates`)*[cite: 33]

### 2. Fetch the Remote TLS Certificate via OpenSSL

Connect to `cisco.com` over port `443` (HTTPS) and extract the server's X.509 certificate into a local `.pem` file[cite: 36]:

```bash
echo -n | openssl s_client -connect cisco.com:443 | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > ./cisco.pem
```

Inspecting the certificate chain (`openssl s_client -connect <domain>:443 -crlf`) displays the full validation hierarchy (`depth=0` end-entity certificate, `depth=1` Intermediate CA, and `depth=2` Root CA) along with validity dates (`NotBefore` / `NotAfter`) and signature algorithms (`RSA-SHA256`)[cite: 36].

### 3. Calculate the Certificate SHA-1 Fingerprint

Compute the cryptographic fingerprint of the saved certificate[cite: 37]:

```bash
openssl x509 -noout -in cisco.pem -fingerprint -sha1
```

**Observed Output:**

```text
SHA1 Fingerprint=64:19:CA:40:E2:1B:3F:92:29:21:A9:CE:60:7D:C9:0C:39:B5:71:3E
```

### 4. Compare Fingerprints to Detect MITM Interception

Compare the locally retrieved fingerprint against an out-of-band reference value[cite: 38]:

| Comparison Result | Security Interpretation |
|---|---|
| **Fingerprints Match** | The certificate chain reaches the client unmodified; no HTTPS proxy interception is detected[cite: 38]. |
| **Fingerprints Differ** | A different certificate was presented—indicating either a legitimate certificate renewal or an active HTTPS proxy / MITM intermediary requiring investigation[cite: 38]. |

---

## Lab Reflection Questions & Answers

| Question | Summary Answer |
|---|---|
| **What are certificate fingerprints?** | Unique cryptographic hash digests generated from a certificate's contents to identify and verify its integrity[cite: 37, 39]. |
| **Why are fingerprints important?** | They allow analysts to verify certificate authenticity and detect unauthorized substitution or MITM tampering[cite: 37, 39]. |
| **Who calculates fingerprints?** | They are computed deterministically using standard cryptographic hash algorithms (such as SHA-1 or SHA-256) by the CA, browser, or analyst tools like OpenSSL[cite: 37, 39]. |
| **Which algorithm did OpenSSL use, and why?** | `SHA-1`, chosen to match the reference fingerprint table format provided in the lab exercise[cite: 37, 39]. |
| **What does a fingerprint mismatch indicate?** | The client received a different certificate than expected, which warrants verifying whether a corporate SSL proxy, certificate rotation, or MITM attack is occurring[cite: 38, 39]. |
| **Is fingerprint comparison 100% foolproof?** | No—legitimate certificates expire and rotate frequently, and an attacker who compromises the local CA store could issue trusted certificates if out-of-band verification is not updated[cite: 35, 39]. |
| **What does an HTTPS proxy require to intercept traffic?** | Network traffic must route through the proxy, and the proxy's signing CA certificate must be installed and trusted in the client's CA store[cite: 35, 39]. |

---

## Key Takeaways

1. **Trust Store Integrity:** Web security depends directly on the integrity of the OS and browser Root CA stores; an unauthorized Root CA installed on an endpoint enables transparent HTTPS interception[cite: 34, 35].
2. **CLI Certificate Auditing:** `openssl s_client` and `openssl x509` give SOC analysts rapid visibility into certificate chains, issuers, expiration dates, and fingerprints without relying solely on a GUI browser[cite: 36, 37].
3. **Enterprise Visibility vs. Risk:** While corporate HTTPS inspection proxies help detect threats inside encrypted traffic, unauthorized or misconfigured proxies introduce severe privacy and security risks[cite: 35, 40].

---

## Disclaimer

This repository documents an educational Cisco CyberOps lab (`21.4.7`) conducted for defensive security monitoring and PKI verification training[cite: 31, 40].

---

**Author:** Elmer C.  
**GitHub:** [ElmerCIBS](https://github.com/ElmerCIBS)
