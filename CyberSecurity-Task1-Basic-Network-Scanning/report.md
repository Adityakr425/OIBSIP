# Detailed Report -- Basic Network Scanning with Nmap

## Objective

Perform reconnaissance against lab systems to identify open ports,
running services, service versions, and operating system details.

## Experimental Setup

-   Kali Linux (Scanner)
-   Ubuntu Server
-   Metasploitable2
-   VMware Workstation

## Scan Scenarios

### Ubuntu Server

Target: `192.168.157.129`

Command:

``` bash
sudo nmap 192.168.157.129
```

Finding: - Port 22 (SSH) was the only exposed service, indicating a
minimal attack surface.

### Metasploitable2

Target: `192.168.157.130`

Commands:

``` bash
sudo nmap 192.168.157.130
sudo nmap -A 192.168.157.130
```

Key Findings: - 23 open ports detected. - Service versions successfully
identified. - Operating system identified as Linux 2.6.x.

## Security Analysis

### High Risk

-   Telnet (23)
-   FTP (21)
-   SMB (445)

### Medium Risk

-   MySQL (3306)
-   PostgreSQL (5432)
-   VNC (5900)

### Low Risk

-   SSH (22)

## Recommendations

1.  Disable unused services.
2.  Replace Telnet with SSH.
3.  Disable anonymous FTP access.
4.  Restrict database access using firewall rules.
5.  Keep operating systems and applications updated.
6.  Monitor exposed services regularly using Nmap.

## Conclusion

The assessment successfully demonstrated host discovery, service
enumeration, version detection, and operating system identification. The
Ubuntu server presented a hardened configuration, whereas
Metasploitable2 intentionally exposed numerous services suitable for
security testing and learning.

## Ethical Consideration

All activities were performed only on systems owned and controlled
within a local virtual laboratory for educational purposes.
