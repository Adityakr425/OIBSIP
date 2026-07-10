# Wireshark Network Traffic Analysis Report

## Project Information

**Project Title:** Wireshark Network Traffic Analysis

**Tool Used:** Wireshark 4.6.6

**Operating System:** Kali Linux

**Target Machines:**
- Ubuntu 26.04 LTS
- Metasploitable2

**Network Type:** VMware Host-Only Network

**Project Type:** Network Traffic Analysis

**Purpose:** Educational / Cybersecurity Internship

---

# 1. Introduction

Network traffic analysis is an essential cybersecurity skill used to inspect, monitor, and troubleshoot communication between systems. Wireshark enables security professionals to capture live network traffic and inspect network protocols in detail.

This project demonstrates packet capturing and protocol analysis using Wireshark within a controlled virtual lab consisting of Kali Linux, Ubuntu, and Metasploitable2 virtual machines.

---

# 2. Objectives

- Capture live network packets using Wireshark.
- Analyze ICMP communication.
- Inspect HTTP requests and responses.
- Capture DNS queries and responses.
- Observe encrypted TLS traffic.
- Analyze encrypted SSH sessions.
- Capture TCP three-way handshake.
- Observe Nmap scan packets.
- Study protocol hierarchy.
- Analyze conversations and endpoints.
- Follow TCP streams.
- Generate network traffic statistics.

---

# 3. Lab Environment

## Attacker Machine
- Kali Linux
- Wireshark 4.6.6
- Nmap

## Target Machines
- Ubuntu 26.04 LTS
- Metasploitable2 Linux

## Virtualization Platform
- VMware Workstation

## Network Configuration
- Host-Only Network

---

# 4. Methodology

1. Started Wireshark capture on eth0.
2. Generated ICMP traffic.
3. Accessed Ubuntu and Metasploitable2 web servers.
4. Generated DNS traffic.
5. Captured HTTPS (TLS) traffic.
6. Established SSH connection.
7. Observed TCP handshake and Nmap SYN scan.
8. Analyzed protocol hierarchy, conversations, endpoints, flow graph and TCP streams.

---

# 5. ICMP Analysis

**Display Filter**
```text
icmp
```

ICMP Echo Requests and Replies confirmed successful communication between virtual machines.

**Screenshot:** `assets/02_icmp_packets.png`

---

# 6. HTTP Analysis

**Display Filter**
```text
http
```

Captured HTTP GET requests and HTTP 200 OK responses from Ubuntu and Metasploitable2 web servers. HTTP traffic was visible in plaintext.

**Screenshots:**
- `assets/03_http_packets.png`
- `assets/04_http_metasploitable.png`

---

# 7. DNS Analysis

**Display Filter**
```text
dns
```

Captured DNS queries and responses showing hostname resolution.

**Screenshot:** `assets/05_dns_packets.png`

---

# 8. TLS Analysis

**Display Filter**
```text
tls
```

Captured encrypted TLS packets including Client Hello, Server Hello and encrypted application data.

**Screenshot:** `assets/06_https_tls.png`

---

# 9. SSH Analysis

**Display Filter**
```text
ssh
```

Established SSH connection from Kali Linux to Ubuntu using the `kali` user. Wireshark showed encrypted SSH packets, demonstrating secure remote login.

**Screenshot:** `assets/07_ssh_packets.png`

---

# 10. TCP SYN Analysis

**Display Filter**
```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Captured TCP SYN packets representing the first step of TCP connection establishment.

**Screenshot:** `assets/07_nmap_syn_scan.png`

---

# 11. TCP Handshake

Observed SYN → SYN-ACK → ACK sequence and connection termination packets (RST/FIN).

**Screenshot:** `assets/09_nmap_service_detection.png`

---

# 12. Protocol Hierarchy

Observed major protocols including TCP, HTTP, TLS, SSH, FTP, DNS, SMB and MySQL.

**Screenshot:** `assets/10_protocol_hierarchy.png`

---

# 13. Conversations

Analyzed host-to-host communication, packets exchanged and transferred bytes.

**Screenshots:**
- `assets/11_conversations.png`
- `assets/12_conversations_tcp.png`

---

# 14. Endpoints

Observed communicating endpoints, transmitted packets and received packets.

**Screenshots:**
- `assets/12_endpoints_IPV4.png`
- `assets/12_endpoints_tcp.png`

---

# 15. I/O Graph

Visualized packet activity and traffic spikes over the capture duration.

**Screenshot:** `assets/13_io_graph.png`

---

# 16. Flow Graph

Observed TCP handshake, HTTP request and HTTP response sequence.

**Screenshot:** `assets/14_flow_graph.png`

---

# 17. Follow TCP Stream

Reconstructed the HTTP conversation and viewed the Metasploitable2 webpage including HTTP headers and HTML response.

**Screenshot:** `assets/15_tcp_stream.png`

---

# 18. Key Findings

- Successfully captured network traffic.
- Verified ICMP communication.
- Observed plaintext HTTP traffic.
- Verified DNS resolution.
- Captured encrypted TLS traffic.
- Verified encrypted SSH communication.
- Observed TCP three-way handshake.
- Used Protocol Hierarchy, Conversations and Endpoints for analysis.
- Reconstructed HTTP sessions using Follow TCP Stream.

---

# 19. Conclusion

This project demonstrated practical packet capture and network traffic analysis using Wireshark. Multiple protocols were analyzed successfully, strengthening practical knowledge of packet inspection, protocol analysis, troubleshooting and network security monitoring.

## Skills Demonstrated

- Wireshark
- Packet Analysis
- Network Monitoring
- TCP/IP
- HTTP
- DNS
- TLS
- SSH
- TCP Handshake
- Protocol Analysis
- Cybersecurity Fundamentals
