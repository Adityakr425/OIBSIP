# Network Security Assessment Report

**Project:** Oasis Infobyte Cyber Security Internship – Task 10  
**Assessment Type:** Full Network Security Assessment  
**Prepared By:** Aditya Kumar  
**Role:** Cyber Security Intern

---

# Document Information

| Item | Details |
|---|---|
| Version | 1.0 |
| Status | Final |
| Assessment Type | Internal Lab Assessment |
| Tools Used | Nmap, Nikto, Wireshark |

---

# Table of Contents

1. Executive Summary
2. Scope
3. Objectives
4. Lab Environment
5. Assessment Methodology
6. Reconnaissance Phase
7. Vulnerability Assessment Phase
8. Network Traffic Analysis
9. Combined Findings
10. Findings Register
11. Risk Matrix
12. Remediation Roadmap
13. Overall Security Posture
14. Lessons Learned
15. Conclusion
16. References

---

# Executive Summary

This assessment combines the results of three security activities performed during the internship: network reconnaissance using Nmap, web vulnerability assessment using Nikto, and network traffic analysis using Wireshark. The objective was to identify exposed services, validate common web security weaknesses, and observe network behavior in a controlled laboratory environment.

The assessment identified multiple areas that should be improved, including outdated software components, insecure HTTP configuration, information disclosure, and unnecessary exposure of administrative resources. Packet analysis also demonstrated normal protocol behavior alongside evidence of active network reconnaissance.

---

# Scope

The assessment covered:

| Area | Tool |
|---|---|
| Network Discovery | Nmap |
| Web Server Assessment | Nikto |
| Packet Inspection | Wireshark |

The work was performed only against the authorized laboratory environment.

---

# Objectives

- Identify reachable hosts and exposed services.
- Enumerate web server security weaknesses.
- Analyze network traffic generated during testing.
- Consolidate findings into a single assessment report.
- Recommend practical remediation actions.

---

# Lab Environment

| Component | Description |
|---|---|
| Target | DVWA Test Environment |
| Operating Environment | Isolated Lab |
| Reconnaissance | Nmap |
| Vulnerability Scanner | Nikto |
| Packet Analyzer | Wireshark |

---

# Assessment Methodology

1. Network reconnaissance using Nmap.
2. Web vulnerability assessment using Nikto.
3. Traffic capture and protocol analysis using Wireshark.
4. Correlation of results into a unified security assessment.

---

# Reconnaissance Phase (Nmap)

The reconnaissance phase identified active network services and open ports. Service and operating system detection provided an overview of the target's exposed attack surface.

Key observations:

- Open ports detected.
- Service version detection performed.
- Operating system fingerprinting completed.

These results established the baseline for subsequent testing.

---

# Vulnerability Assessment Phase (Nikto)

Nikto identified several web security weaknesses.

Observed issues included:

| Finding | Impact |
|---|---|
| Missing Security Headers | Reduced browser-side protection |
| Outdated Apache Version | Increased exposure to known vulnerabilities |
| Outdated PHP Version | Increased attack surface |
| HTTP TRACE Enabled | Potential information disclosure |
| phpMyAdmin Exposure | Administrative interface exposure |
| Directory Listing Enabled | Information disclosure |
| phpinfo() Accessible | Environment disclosure |

---

# Network Traffic Analysis (Wireshark)

Captured traffic included multiple protocols commonly observed during the assessment.

| Protocol | Observation |
|---|---|
| ICMP | Connectivity verification |
| DNS | Name resolution traffic |
| HTTP | Web application communication |
| TLS | Encrypted sessions |
| SSH | Secure remote management traffic |
| TCP | Three-way handshakes and session establishment |

Additional analysis included:

- Protocol Hierarchy
- Conversations
- Endpoints
- Flow Graph
- Follow TCP Stream
- Identification of Nmap SYN scan activity

---

# Combined Findings

Network reconnaissance confirmed exposed services that were subsequently assessed for web vulnerabilities. Packet captures validated expected communication patterns and showed reconnaissance activity generated during testing.

No evidence beyond the documented laboratory observations was included in this report.

---

# Findings Register

| ID | Finding | Severity | Evidence |
|---|---|---|---|
| F-01 | Missing Security Headers | Medium | Nikto |
| F-02 | Outdated Apache | High | Nikto |
| F-03 | Outdated PHP | High | Nikto |
| F-04 | HTTP TRACE Enabled | Medium | Nikto |
| F-05 | phpMyAdmin Exposed | Medium | Nikto |
| F-06 | Directory Listing Enabled | Medium | Nikto |
| F-07 | phpinfo() Accessible | Low | Nikto |
| F-08 | Open Network Services | Informational | Nmap |
| F-09 | Reconnaissance Traffic Observed | Informational | Wireshark |

---

# Risk Matrix

| Severity | Findings |
|---|---|
| High | Outdated Apache, Outdated PHP |
| Medium | Missing Security Headers, HTTP TRACE, phpMyAdmin Exposure, Directory Listing |
| Low | phpinfo() Exposure |
| Informational | Open Services, Network Reconnaissance Activity |

---

# Remediation Roadmap

| Priority | Recommendation |
|---|---|
| High | Update Apache and PHP to supported versions. |
| High | Disable unnecessary services and verify exposed ports. |
| Medium | Disable HTTP TRACE if not required. |
| Medium | Restrict access to phpMyAdmin. |
| Medium | Disable directory listing. |
| Medium | Implement recommended HTTP security headers. |
| Low | Remove or restrict phpinfo() pages in production environments. |
| Ongoing | Perform routine vulnerability scanning and traffic monitoring. |

---

# Overall Security Posture

The environment successfully demonstrated common security weaknesses for educational purposes. The identified issues are consistent with an intentionally vulnerable laboratory system. Applying the recommended mitigations would significantly reduce the exposed attack surface and improve overall security.

---

# Lessons Learned

- Reconnaissance provides essential visibility into exposed services.
- Vulnerability scanners efficiently identify common configuration weaknesses.
- Packet analysis complements scanner output by validating network behavior.
- Combining multiple assessment techniques produces a more complete understanding of system security.

---

# Conclusion

This assessment consolidated the results of network scanning, vulnerability assessment, and packet analysis into a single security report. The findings demonstrate how multiple security assessment techniques complement one another and support informed remediation planning. The engagement met its objectives within the authorized laboratory environment.

---

# References

- Nmap Documentation
- Nikto Documentation
- Wireshark Documentation
- OWASP Testing Guide
- OWASP Top 10
