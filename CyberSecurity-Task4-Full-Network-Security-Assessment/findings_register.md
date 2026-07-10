# Findings Register

**Project:** Oasis Infobyte Cyber Security Internship – Task 10  
**Document:** Findings Register

---

## Overview

This register consolidates the security findings identified during the network reconnaissance, web vulnerability assessment, and network traffic analysis performed in the authorized laboratory environment.

---

## Findings

| ID | Finding | Source | Severity | Potential Impact | Evidence | Recommendation | Status |
|---|---|---|---|---|---|---|---|
| F-01 | Missing HTTP Security Headers | Nikto | Medium | Reduced browser-side protection against common attacks | Nikto scan results | Configure recommended HTTP security headers. | Open |
| F-02 | Outdated Apache Version | Nikto | High | Increased exposure to publicly known vulnerabilities | Nikto scan results | Upgrade Apache to a supported version. | Open |
| F-03 | Outdated PHP Version | Nikto | High | Increased risk from known PHP vulnerabilities | Nikto scan results | Upgrade PHP to a supported release. | Open |
| F-04 | HTTP TRACE Enabled | Nikto | Medium | May contribute to information disclosure and request tracing attacks | Nikto scan results | Disable the HTTP TRACE method unless required. | Open |
| F-05 | phpMyAdmin Accessible | Nikto | Medium | Administrative interface exposed to unauthorized users | Nikto scan results | Restrict access using authentication and network controls. | Open |
| F-06 | Directory Listing Enabled | Nikto | Medium | Sensitive files and directory structure may be disclosed | Nikto scan results | Disable directory indexing on the web server. | Open |
| F-07 | phpinfo() Page Accessible | Nikto | Low | Reveals server configuration information | Nikto scan results | Remove or restrict phpinfo() in production environments. | Open |
| F-08 | Open Network Services Detected | Nmap | Informational | Confirms exposed services available for assessment | Nmap scan results | Review exposed services and close unnecessary ports. | Open |
| F-09 | Network Reconnaissance Traffic Observed | Wireshark | Informational | Confirms scanning activity during assessment | Wireshark packet capture | Continue monitoring for unexpected reconnaissance activity. | Closed (Expected Lab Activity) |

---

## Severity Distribution

| Severity | Count |
|---|---:|
| High | 2 |
| Medium | 4 |
| Low | 1 |
| Informational | 2 |

---

## Summary

The assessment identified **9 documented findings** based solely on the completed internship activities. Most issues relate to web server configuration and outdated software, while network reconnaissance and packet analysis provided supporting evidence of the system's exposed attack surface and observed communication patterns.
