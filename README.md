# nmap-advanced-recon-
# 🔍 Advanced Network Reconnaissance & Full Port Analysis using Nmap

## 📌 Overview

This project demonstrates a complete network reconnaissance workflow using Nmap. The objective is to simulate a real-world penetration testing scenario by performing full port scanning, service enumeration, OS detection, and vulnerability analysis.

Unlike basic scans, this project focuses on **deep analysis and interpretation of scan results** to identify potential attack surfaces.

---

## 🎯 Objectives

* Perform full port scanning (1–65535)
* Identify hidden and non-standard services
* Detect service versions and configurations
* Perform OS fingerprinting
* Use NSE scripts for advanced enumeration
* Analyze potential vulnerabilities
* Evaluate the overall attack surface

---

## 🛠️ Tools Used

* Nmap
* Linux (Kali Linux / Terminal)

---

## ⚙️ Methodology

### 1. Initial Reconnaissance (Fast Scan)

```bash id="2y4r4c"
nmap -T4 scanme.nmap.org
```

* Quick scan to identify commonly exposed ports
* Provides a general overview of the target

---

### 2. Full Port Scan

```bash id="g8jmbn"
sudo nmap -p- scanme.nmap.org
```

* Scans all 65535 ports
* Identifies hidden or non-standard services
* Critical step for full visibility

---

### 3. Detailed Service & OS Analysis

```bash id="xb2t5h"
sudo nmap -sS -sV -O -sC -p- scanme.nmap.org
```

* SYN stealth scan (`-sS`)
* Service and version detection (`-sV`)
* OS fingerprinting (`-O`)
* NSE default scripts (`-sC`)
* Full port coverage (`-p-`)

---

### 4. Vulnerability Assessment

```bash id="t6t7v3"
nmap --script=vuln scanme.nmap.org
```

* Checks for known vulnerabilities
* Provides additional security insights

---

## 📊 Key Findings

* Multiple open ports detected including SSH and HTTP
* Hidden/non-standard ports identified via full scan
* Apache web server detected with older version
* SSH service exposed with potentially outdated version
* Filtered ports indicate presence of firewall or access control
* NSE scripts provided additional service-level information

---

## 🔍 Security Analysis

The target system exposes multiple services that can be considered potential entry points.
The use of outdated service versions (e.g., Apache, OpenSSH) suggests possible vulnerability exposure.

The presence of filtered ports indicates that firewall or packet filtering mechanisms are in place, which provides partial protection.

Overall, the system demonstrates a **moderate attack surface**:

* Public-facing services (SSH, HTTP)
* Version-based vulnerability potential
* Partial network-level defenses

---

## 🎯 Attack Surface Summary

* SSH → Remote access vector
* HTTP → Web application attack surface
* Service versions → Potential exploit opportunities
* Filtered ports → Defensive mechanisms present

---

## 🧠 Key Learnings

* Full port scanning is essential for complete visibility
* Default scans may miss critical services
* Service versions are key for vulnerability research
* OS detection supports attack planning
* NSE scripts enhance reconnaissance depth
* Interpretation of results is more important than running commands

---

## 📈 Skills Demonstrated

* Network Scanning
* Full Port Enumeration
* Service Enumeration
* OS Fingerprinting
* Vulnerability Analysis
* Attack Surface Assessment

---

## ⚠️ Disclaimer

This project was conducted in a controlled and authorized environment for educational purposes only. No unauthorized systems were targeted.
