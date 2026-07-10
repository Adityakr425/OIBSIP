# Task 4 – Full Network Security Assessment

## 1. Project Overview

This task represents the final phase of the **Oasis Infobyte Cyber Security Internship**. It consolidates the results of the previous assessments into a comprehensive security assessment of the authorized laboratory environment.

The assessment combines evidence gathered using:

- **Nmap** – Network Reconnaissance
- **Nikto** – Web Vulnerability Assessment
- **Wireshark** – Network Traffic Analysis

---

## 2. Objectives

- Consolidate findings from previous tasks.
- Evaluate the overall security posture.
- Prioritize identified risks.
- Recommend practical remediation measures.
- Produce professional security documentation.

---

## 3. Folder Structure

```text
CyberSecurity-Task4-Full-Network-Security-Assessment/
│
├── assets/
├── README.md
├── executive_summary.md
├── findings_register.md
└── network_security_assessment_report.md
```

---

## 4. Assessment Methodology

| Phase | Tool | Purpose |
|---|---|---|
| Reconnaissance | Nmap | Discover hosts, services and operating systems |
| Vulnerability Assessment | Nikto | Identify web vulnerabilities and insecure configurations |
| Traffic Analysis | Wireshark | Validate observed network activity |

---

## 5. Assessment Workflow

<p align="center">
<img src="assets/nmap/Metasploit_Basic-Scan.png" width="900">
</p>

The assessment began with network reconnaissance to identify active hosts, open ports and exposed services.

<p align="center">
<img src="assets/nikkto/04_nikto_scan_summary.png" width="900">
</p>

The discovered web services were then assessed using Nikto to identify insecure configurations and exposed resources.

<p align="center">
<img src="assets/wireshark/10_protocol_hierarchy.png" width="900">
</p>

Finally, Wireshark was used to inspect captured traffic and validate communication between systems during the assessment.

---

## 6. Key Findings

| Area | Summary |
|---|---|
| Network Exposure | Open ports and services identified |
| Web Security | Outdated Apache/PHP, missing security headers |
| Configuration Issues | Directory indexing, TRACE, phpinfo(), phpMyAdmin exposure |
| Traffic Analysis | Expected ICMP, HTTP, DNS, TLS, SSH and Nmap activity observed |

---

## 7. Deliverables

- Network Security Assessment Report
- Executive Summary
- Findings Register
- Supporting screenshots
- Scan reports
- Packet capture evidence

---

## 8. Skills Demonstrated

- Network Reconnaissance
- Service Enumeration
- Web Vulnerability Assessment
- Packet Analysis
- Risk Assessment
- Technical Reporting
- Security Documentation
- Remediation Planning

---

## 9. Tools Used

- Nmap
- Nikto
- Wireshark

---

## 10. Disclaimer

All activities documented in this project were conducted exclusively within an authorized laboratory environment for educational purposes. The findings are based solely on evidence collected during the internship exercises.
