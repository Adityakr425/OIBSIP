# Executive Summary

**Project:** Oasis Infobyte Cyber Security Internship – Task 10  
**Document:** Executive Summary  
**Prepared By:** Aditya Kumar

---

## Overview

This document provides a high-level summary of the Full Network Security Assessment performed as part of the Oasis Infobyte Cyber Security Internship. The assessment combined the results of three completed security activities:

- Network Reconnaissance (Nmap)
- Web Vulnerability Assessment (Nikto)
- Network Traffic Analysis (Wireshark)

The assessment was conducted within an authorized laboratory environment using a deliberately vulnerable web application for educational purposes.

---

## Assessment Objectives

- Identify exposed network services.
- Assess the web server for common security weaknesses.
- Analyze captured network traffic to understand communication patterns.
- Consolidate technical findings into a single security assessment.
- Recommend practical remediation measures.

---

## Key Findings

| Category | Summary |
|---|---|
| Network Exposure | Open services and ports were successfully identified using Nmap. |
| Software Versions | Outdated Apache and PHP versions were detected. |
| Web Configuration | Missing HTTP security headers and HTTP TRACE were identified. |
| Information Disclosure | Directory listing, phpinfo(), and phpMyAdmin exposure were observed. |
| Network Traffic | Wireshark confirmed expected protocol activity including ICMP, DNS, HTTP, TLS, SSH, and TCP handshakes, along with evidence of Nmap SYN scanning. |

---

## Overall Risk Assessment

| Severity | Summary |
|---|---|
| High | Outdated Apache and PHP versions |
| Medium | Missing security headers, HTTP TRACE enabled, phpMyAdmin exposure, directory listing |
| Low | Public phpinfo() page |
| Informational | Open services and observed reconnaissance traffic |

Overall, the environment presents a **moderate security risk** due to outdated software and insecure web server configuration. These findings are consistent with an intentionally vulnerable laboratory system.

---

## Business Impact

If similar issues were present in a production environment, they could increase the likelihood of:

- Unauthorized information disclosure
- Exploitation of known software vulnerabilities
- Exposure of administrative interfaces
- Increased attack surface for external attackers

No evidence of active compromise was identified during this assessment.

---

## Priority Recommendations

1. Upgrade Apache and PHP to supported versions.
2. Disable unnecessary services and review exposed ports.
3. Disable HTTP TRACE unless explicitly required.
4. Restrict access to phpMyAdmin.
5. Disable directory listing.
6. Remove or secure phpinfo() pages.
7. Implement recommended HTTP security headers.
8. Continue routine vulnerability scanning and network monitoring.

---

## Overall Security Posture

The assessment demonstrates that combining reconnaissance, vulnerability scanning, and packet analysis provides a comprehensive understanding of system security. Addressing the identified findings would significantly strengthen the security posture and reduce unnecessary exposure.

---

## Conclusion

The assessment objectives were successfully achieved using Nmap, Nikto, and Wireshark within the authorized lab environment. The collected evidence supports the identified findings and provides a practical foundation for remediation planning. This executive summary complements the detailed Network Security Assessment Report and serves as a concise overview for technical reviewers and project evaluators.
