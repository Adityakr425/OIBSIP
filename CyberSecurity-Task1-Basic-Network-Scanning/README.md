# Network Scanning with Nmap

## 1. Project Overview

This project demonstrates network reconnaissance using **Nmap** in a controlled virtual laboratory as part of the **Oasis Infobyte Cyber Security Internship**. The assessment was performed against an Ubuntu Server and a Metasploitable 2 virtual machine to identify active hosts, open ports, running services, service versions, and operating system information.

---

## 2. Objectives

- Perform network reconnaissance using Nmap.
- Identify active hosts and open ports.
- Detect running services and versions.
- Perform operating system detection.
- Analyze exposed services and their security implications.

---

## 3. Lab Environment

- **Scanner:** Kali Linux
- **Targets:** Ubuntu Server, Metasploitable 2
- **Virtualization:** VMware Workstation

---

## 4. Nmap Installation

```bash
sudo apt update
sudo apt install nmap
nmap --version
```

---

## 5. Commands Used

```bash
nmap <ubuntu_ip>
nmap <metasploitable_ip>
nmap -sV <metasploitable_ip>
nmap -A <metasploitable_ip>
```

---

## 6. Scan Results

### Ubuntu Server

- Port **22 (SSH)** detected as open.

### Metasploitable 2

- **23 open ports** detected.
- Service version detection completed.
- Operating system identified as **Linux 2.6.x**.

### Screenshot – Basic Scan

> Basic host discovery and open port enumeration.

<p align="center">
<img src="assets/Metasploit_Basic-Scan.png" width="900">
</p>

### Screenshot – Aggressive Scan

> Aggressive scan including service detection, OS detection, version detection and default NSE scripts.

<p align="center">
<img src="assets/Metasploit_Aggresive-Scan.png" width="900">
</p>

---

## 7. Security Risk Analysis

| Port | Service | Risk |
|------|---------|------|
|21|FTP|Credentials may be transmitted in plaintext.|
|22|SSH|Secure when properly configured.|
|23|Telnet|High risk due to unencrypted communication.|
|80|HTTP|Traffic may be intercepted if HTTPS is unavailable.|
|445|SMB|Common target for lateral movement and exploits.|
|3306|MySQL|Database exposure if externally accessible.|
|5900|VNC|Requires strong authentication and restricted access.|

---

## 8. Why Network Scanning Matters

Network scanning helps administrators:

- Discover active hosts.
- Identify exposed services.
- Verify network configurations.
- Detect unnecessary attack surfaces.
- Prioritize security hardening activities.

---

## 9. Evidence

This directory includes:

- Nmap scan outputs
- Screenshots
- Technical report
- README documentation

---

## 10. Ethical Statement

All scans were conducted within an isolated and authorized laboratory environment for educational purposes. No unauthorized systems or production environments were scanned.
