<h1 align="center">🛰️ Network Discovery and Mapping Using Nmap</h1>

<p align="center">
  <b>A Hands-On Cybersecurity Practical Project</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Nmap-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-purple?style=for-the-badge">
  <img src="https://img.shields.io/badge/Target-Metasploitable%202-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Project-Network%20Security-green?style=for-the-badge">
</p>

---

## 📌 1. Project Overview

Network discovery and mapping are important activities in cybersecurity. Before assessing the security of a network, security professionals need to understand which devices are active, which ports are accessible, and what services are running.

This project demonstrates practical network discovery and mapping using **Nmap (Network Mapper)**.

The practical was performed using Kali Linux as the scanning machine and Metasploitable 2 as an intentionally vulnerable target machine in a virtual lab environment.

The project covers host discovery, TCP and UDP port scanning, service version detection, operating system fingerprinting, and scan report generation.

---

## 🎯 2. Project Objectives

- Discover active devices in a network.
- Identify target IP addresses.
- Perform TCP and UDP port scanning.
- Identify open, closed, and filtered ports.
- Detect running services and their versions.
- Perform operating system detection.
- Understand basic network mapping.
- Save and document scan results.
- Identify services that may require further security assessment.

---

## 🖥️ 3. Lab Environment

| Component | Configuration |
|---|---|
| Scanner Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Scanning Tool | Nmap |
| Virtualisation | Oracle VirtualBox |
| Scanner IP | `192.168.1.3` |
| Target IP | `192.168.1.37` |
| Network Interface | `eth0` |
| Subnet | `192.168.1.0/24` |

### Lab Architecture

```text
             VIRTUAL LAB ENVIRONMENT

        ┌─────────────────────────────┐
        │          Kali Linux         │
        │                             │
        │       Nmap Scanner          │
        │                             │
        │       IP: 192.168.1.3       │
        └──────────────┬──────────────┘
                       │
                       │ Network Scanning
                       │
                       ▼
        ┌─────────────────────────────┐
        │       Metasploitable 2      │
        │                             │
        │       Target Machine        │
        │                             │
        │       IP: 192.168.1.37      │
        └─────────────────────────────┘
```

---

## 🔍 4. Practical Activities Performed

### Activity 1: Network Configuration

Commands used:

```bash
ip a
ip route
```

**Purpose:**
- Identify the scanner's IP address.
- Identify the active network interface.
- Identify the default gateway.

### Activity 2: Host Discovery

```bash
nmap -sn 192.168.1.0/24
```

**Purpose:** Discover active devices within the specified network range without performing a normal port scan.

### Activity 3: TCP Connect Scan

```bash
nmap -sT 192.168.1.37
```

**Purpose:** Identify accessible TCP ports on the target machine.

### Activity 4: Service and Version Detection

```bash
nmap -sV 192.168.1.37
```

**Purpose:** Identify services running on open ports and attempt to detect their software versions.

### Activity 5: Operating System Detection

```bash
sudo nmap -O 192.168.1.37
```

**Purpose:** Estimate the operating system of the target using network fingerprinting.

### Activity 6: UDP Scan

```bash
sudo nmap -sU -p 53,111,161 192.168.1.37
```

**Purpose:** Check selected UDP ports and identify their states.

### Activity 7: SYN Scan

```bash
sudo nmap -sS -p 443,445,3389 192.168.1.37
```

**Purpose:** Perform a TCP SYN scan on selected ports.

### Activity 8: Save Scan Results

```bash
nmap -sV -oA network-scan 192.168.1.37
```

**Purpose:** Save scan results in normal, grepable, and XML formats.

---

## 📊 5. Key Findings

The service detection scan identified multiple accessible services on the Metasploitable 2 target.

| Port | Service | Detected Software |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 111 | RPCBind | RPC service |
| 139 | NetBIOS | Samba |
| 445 | SMB | Samba |
| 1524 | Bindshell | Metasploitable root shell |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3.x |
| 5900 | VNC | VNC protocol 3.3 |
| 6667 | IRC | UnrealIRCd |
| 8180 | HTTP | Apache Tomcat |

**Observation:** The target exposed several network services, including older software versions and services that require security review.

These findings are preliminary observations. A port scan alone does not establish that a service is exploitable.

---

## ⚠️ 6. Security Observations

The scan highlighted several areas that a security professional should investigate further.

| Observation | Security Concern |
|---|---|
| Telnet service detected | Unencrypted remote communication |
| FTP service detected | Review authentication and encryption |
| SMB service detected | Review access permissions and configuration |
| Older software versions detected | Check vendor security advisories and patch status |
| Database services detected | Review network exposure and access controls |
| Multiple accessible ports | Review whether every exposed service is necessary |

### Recommended Security Measures

- Disable unnecessary services.
- Use SSH instead of Telnet.
- Apply security patches and software updates.
- Restrict database access to authorised systems.
- Review firewall rules.
- Apply strong authentication.
- Monitor network activity.
- Conduct further vulnerability assessment where authorised.

---

## 📁 7. Project Structure

```text
Network-Discovery-and-Mapping-Using-Nmap/
│
├── README.md
│
├── commands/
│   └── nmap-commands.md
│
├── reports/
│   └── network-scan-report.md
│
├── screenshots/
│   ├── README.md
│   ├── 01-ip-configuration.png
│   ├── 02-host-discovery.png
│   ├── 03-tcp-connect-scan.png
│   ├── 04-service-version-detection.png
│   ├── 05-os-detection.png
│   ├── 06-udp-scan.png
│   ├── 07-syn-scan.png
│   └── 08-scan-results.png
│
└── docs/
    └── methodology.md
```

---

## 📸 8. Screenshots and Evidence

Screenshots are included to demonstrate the practical activities performed in the lab.

| Screenshot | Description |
|---|---|
| 01 | Kali Linux IP configuration |
| 02 | Network host discovery |
| 03 | TCP connect scan |
| 04 | Service and version detection |
| 05 | Operating system detection |
| 06 | UDP port scanning |
| 07 | TCP SYN scanning |
| 08 | Saved Nmap scan results |

---

## 📚 9. Learning Outcomes

Through this project, I gained practical experience in:

- Network discovery and mapping.
- IPv4 addressing and subnet identification.
- TCP and UDP protocols.
- Port scanning techniques.
- Service and version detection.
- Operating system fingerprinting.
- Interpreting Nmap scan results.
- Basic network security observations.
- Technical documentation and report preparation.

---

## 🚀 10. Future Improvements

- Perform additional authorised Nmap scans.
- Explore Nmap Scripting Engine (NSE).
- Compare TCP and UDP scan behaviour.
- Create a visual network topology.
- Map discovered services to relevant security controls.
- Develop a structured network asset inventory.

---

## 🛠️ 11. Tools and Technologies

- **Nmap:** Network discovery and security auditing.
- **Kali Linux:** Security testing environment.
- **Metasploitable 2:** Intentionally vulnerable practice machine.
- **Oracle VirtualBox:** Virtual machine environment.

---

## ⚖️ 12. Disclaimer

This project was conducted in a controlled virtual lab environment for educational purposes.

All scanning activities should be performed only on systems and networks that you own or have explicit permission to assess.

The findings are intended for learning and security awareness, not as confirmation of exploitable vulnerabilities.

---

<p align="center">
  <b>Building Practical Skills in Network Security and Cybersecurity</b>
</p>
