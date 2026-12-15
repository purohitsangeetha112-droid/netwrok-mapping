<h1 align="center">🛰️ Nmap Commands – Network Discovery and Mapping</h1>

<p align="center">
  <b>Practical Cybersecurity Lab | Kali Linux | Metasploitable 2</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Nmap-blue">
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-purple">
  <img src="https://img.shields.io/badge/Lab-Metasploitable%202-red">
  <img src="https://img.shields.io/badge/Level-Beginner-green">
</p>

---

## 1. Introduction

**Nmap (Network Mapper)** is an open-source network scanning tool used to discover devices, identify open ports, detect running services, and collect information about operating systems.

In this practical lab, Nmap was used from Kali Linux to scan an intentionally vulnerable Metasploitable 2 virtual machine.

### Lab Configuration

| Component | Details |
|---|---|
| Scanner | Kali Linux |
| Target | Metasploitable 2 |
| Scanner IP | `192.168.1.3` |
| Target IP | `192.168.1.37` |
| Network Interface | `eth0` |
| Subnet | `192.168.1.0/24` |
| Tool | Nmap |

---

## 2. Basic Network Commands

### Command 1: Display IP Configuration

```bash
ip a
```

**Purpose:** Displays network interfaces and their IP addresses.

- `ip` – Network configuration command.
- `a` – Short form of `address`.

**Observation:** Identified the Kali Linux IP address as `192.168.1.3/24`.

### Command 2: Display Routing Information

```bash
ip route
```

**Purpose:** Displays the routing table and default gateway.

**Observation:** Identified the default gateway as `192.168.1.1`.

---

## 3. Host Discovery

### Command 3: Discover Active Devices

```bash
nmap -sn 192.168.1.0/24
```

**Purpose:** Discovers active hosts in the subnet without performing a port scan.

- `nmap` – Starts Nmap.
- `-sn` – Host discovery only; skips the normal port scan.
- `192.168.1.0/24` – Specifies the network range.

**Observation:** Discovered active devices in the local network.

**Important:** `/24` represents a subnet containing 256 total IPv4 addresses.

---

## 4. TCP Port Scanning

### Command 4: TCP Connect Scan

```bash
nmap -sT 192.168.1.37
```

**Purpose:** Performs a TCP connect scan against the target.

- `-s` – Specifies the scan type.
- `T` – TCP connect scan.

**How it works:** Nmap attempts to establish a complete TCP connection to identify accessible ports.

**Observation:** Identified several open TCP ports on the target.

### Command 5: Scan a Network Range

```bash
nmap -sT 192.168.1.0/24
```

**Purpose:** Performs TCP connect scanning across the specified subnet.

**Important:** This scans the entire subnet, not just the target machine. Only scan networks for which you have permission.

---

## 5. Service and Version Detection

### Command 6: Identify Running Services

```bash
nmap -sV 192.168.1.37
```

**Purpose:** Detects services and attempts to identify their software versions.

- `-sV` – Service and version detection.

**Examples observed:**

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 139 | NetBIOS | Samba |
| 445 | SMB | Samba |
| 3306 | MySQL | 5.0.51a |
| 5432 | PostgreSQL | 8.3.x |
| 5900 | VNC | Protocol 3.3 |
| 6667 | IRC | UnrealIRCd |
| 8180 | HTTP | Apache Tomcat |

**Security observation:** Older software versions may require additional security review. Version detection alone does not confirm that a vulnerability exists.

---

## 6. Operating System Detection

### Command 7: Detect Operating System

```bash
sudo nmap -O 192.168.1.37
```

**Purpose:** Attempts to identify the target operating system using network behaviour and TCP/IP fingerprinting.

- `sudo` – Runs the command with administrator privileges.
- `-O` – Enables OS detection.

**Observation:** Nmap suggested an older Linux 2.6.x system. This is an estimate, not a guaranteed exact identification.

---

## 7. UDP Scanning

### Command 8: Scan Selected UDP Ports

```bash
sudo nmap -sU -p 53,111,161 192.168.1.37
```

**Purpose:** Checks selected UDP ports.

- `-sU` – UDP scan.
- `-p` – Specifies the ports to scan.
- `53` – DNS.
- `111` – RPCBind.
- `161` – SNMP.

**Observation:**

| Port | Protocol | State | Service |
|---|---|---|---|
| 53 | UDP | Open | DNS |
| 111 | UDP | Open | RPCBind |
| 161 | UDP | Closed | SNMP |

**Important:** UDP scans can take longer because UDP services may not respond to every probe.

---

## 8. SYN Scan

### Command 9: TCP SYN Scan

```bash
sudo nmap -sS -p 443,445,3389 192.168.1.37
```

**Purpose:** Performs a TCP SYN scan on selected ports.

- `-sS` – TCP SYN or half-open scan.
- `-p` – Specifies selected ports.
- `sudo` – Provides the privileges generally required for raw packet scanning.

**Observation:**

| Port | State |
|---|---|
| 443 | Closed |
| 445 | Open |
| 3389 | Closed |

**How it works:** Nmap sends a TCP SYN packet and analyses the response without completing a normal TCP connection.

---

## 9. Additional Useful Nmap Commands

### Command 10: Scan Specific Ports

```bash
nmap -p 21,22,80,443 192.168.1.37
```

Scans only the specified ports.

### Command 11: Scan All TCP Ports

```bash
nmap -p- 192.168.1.37
```

Scans all 65,535 TCP ports.

### Command 12: Fast Scan

```bash
nmap -F 192.168.1.37
```

Scans a smaller selection of commonly used ports.

### Command 13: Skip Host Discovery

```bash
nmap -Pn 192.168.1.37
```

Treats the target as online and proceeds without normal host discovery.

### Command 14: Verbose Output

```bash
nmap -v 192.168.1.37
```

Displays more information while the scan is running.

### Command 15: Disable DNS Resolution

```bash
nmap -n 192.168.1.37
```

Prevents Nmap from performing DNS resolution.

### Command 16: Aggressive Scan

```bash
sudo nmap -A 192.168.1.37
```

Enables several advanced detection features, including OS detection, service detection, default script scanning, and traceroute.

**Note:** Aggressive scanning generates more traffic and should only be used on authorised targets.

---

## 10. Saving Scan Results

### Command 17: Save Results in Multiple Formats

```bash
nmap -sV -oA network-scan 192.168.1.37
```

**Purpose:** Saves the scan output in three formats.

| File | Purpose |
|---|---|
| `network-scan.nmap` | Normal readable output |
| `network-scan.gnmap` | Grepable output |
| `network-scan.xml` | XML output for tools and processing |

### Command 18: Read Saved Results

```bash
cat network-scan.nmap
```

**Purpose:** Displays the saved scan report in the terminal.

---

## 11. Understanding Nmap Port States

| State | Meaning |
|---|---|
| Open | An application is accepting connections on the port. |
| Closed | The port is reachable, but no application is listening. |
| Filtered | Nmap cannot determine whether the port is open because packet filtering prevents a clear response. |
| Unfiltered | The port is accessible, but Nmap cannot determine whether it is open or closed. |
| Open\|Filtered | Nmap cannot distinguish between open and filtered. |
| Closed\|Filtered | Nmap cannot distinguish between closed and filtered. |

---

## 12. Important Nmap Options – Quick Revision

| Option | Meaning |
|---|---|
| `-sn` | Host discovery without a port scan |
| `-sT` | TCP connect scan |
| `-sS` | TCP SYN scan |
| `-sU` | UDP scan |
| `-sV` | Service version detection |
| `-O` | Operating system detection |
| `-A` | Aggressive scan |
| `-p` | Select specific ports |
| `-p-` | Scan all TCP ports |
| `-F` | Fast scan |
| `-Pn` | Skip host discovery |
| `-v` | Verbose output |
| `-n` | Disable DNS resolution |
| `-oA` | Save results in three formats |
| `sudo` | Run with administrator privileges |

---

## 13. Practical Learning Outcomes

Through this practical, I learned how to:

1. Identify the IP address and network configuration of a system.
2. Discover active devices in a network.
3. Perform TCP connect scanning.
4. Identify open, closed, and filtered ports.
5. Detect running services and software versions.
6. Perform operating system detection.
7. Understand the difference between TCP and UDP scanning.
8. Save scan results for documentation.
9. Interpret network scan output.
10. Identify services that may require further security assessment.

---

## 14. Safety and Ethical Considerations

- Perform scanning only on systems you own or have explicit permission to assess.
- Use intentionally vulnerable environments such as Metasploitable 2 for practice.
- Do not scan public networks or other people's devices without authorisation.
- Protect scan reports because they may contain sensitive network information.
- Do not treat a detected service version as proof of a confirmed vulnerability.

---

<p align="center">
  <b>Learning Network Discovery | Understanding Ports | Building Cybersecurity Skills</b>
</p>
