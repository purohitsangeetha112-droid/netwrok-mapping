<h1 align="center">🔍 NETWORK SCAN REPORT</h1>

<h3 align="center">Network Discovery and Mapping Using Nmap</h3>

<p align="center">  </p>

---

# 1. Executive Summary

This report documents a network discovery and port scanning assessment performed using Nmap in a controlled virtual lab environment.

The assessment was conducted using Kali Linux as the scanning machine and Metasploitable 2 as the target machine.

The purpose was to identify active hosts, discover accessible TCP and UDP ports, detect running services, estimate the target operating system, and evaluate potential security concerns associated with exposed network services.

The assessment identified multiple open TCP ports and several network services, including FTP, SSH, Telnet, HTTP, SMB, MySQL, PostgreSQL, VNC and IRC.

The findings demonstrate how network scanning can support initial security assessments by identifying exposed services that may require further investigation.

---

# 2. Assessment Information

| Category                 | Details                        |
| ------------------------ | ------------------------------ |
| Assessment Name          | Network Discovery and Mapping  |
| Assessment Type          | Network Scanning               |
| Scanning Tool            | Nmap                           |
| Scanner Operating System | Kali Linux                     |
| Target Operating System  | Metasploitable 2               |
| Virtualization Platform  | Oracle VirtualBox              |
| Scanner IP               | 192.168.1.3                    |
| Target IP                | 192.168.1.37                   |
| Network Interface        | eth0                           |
| Assessment Method        | TCP, UDP and Service Detection |
| Environment              | Controlled Virtual Lab         |

---

# 3. Assessment Objectives

The assessment was performed to achieve the following objectives:

1. Identify the scanner's network configuration.
2. Discover active devices within the authorised network.
3. Identify accessible TCP ports on the target.
4. Detect running services and software versions.
5. Perform operating system fingerprinting.
6. Identify selected UDP services.
7. Understand different Nmap scanning techniques.
8. Document potential security exposures.
9. Provide recommendations for improving network security.

---

# 4. Scope of Assessment

### In Scope

- Kali Linux scanner configuration.
- Metasploitable 2 target machine.
- Host discovery.
- TCP port scanning.
- UDP port scanning.
- Service version detection.
- Operating system detection.
- Scan result documentation.

### Out of Scope

- Exploitation of vulnerabilities.
- Password attacks.
- Social engineering.
- Denial-of-service testing.
- Production network testing.
- Unauthorised access attempts.

**Assessment limitation:** This was a network discovery and scanning exercise. It was not a complete penetration test or vulnerability assessment.

---

# 5. Methodology

The assessment followed a structured network reconnaissance process.

```text
        Network Configuration
                 |
                 v
           Host Discovery
                 |
                 v
          TCP Port Scanning
                 |
                 v
        Service Version Detection
                 |
                 v
         OS Fingerprinting
                 |
                 v
           UDP Scanning
                 |
                 v
          Result Collection
                 |
                 v
          Security Analysis
                 |
                 v
           Documentation
```

### Phase 1: Network Configuration

**Commands executed:**

```bash
ip a
ip route
```

**Purpose:**

To identify the scanner's IP address, network interface and default gateway.

**Observation:**

- Scanner IP: `192.168.1.3/24`
- Interface: `eth0`
- Default gateway: `192.168.1.1`

### Phase 2: Host Discovery

**Command executed:**

```bash
nmap -sn 192.168.1.3/24
```

**Purpose:**

To identify active hosts within the specified subnet without performing a port scan.

**Observation:**

Nmap reported 9 active hosts during the recorded scan.

**Result:**

Host discovery successfully identified responsive devices in the scanned network.

> The subnet scan included devices beyond the Metasploitable target. Only authorised lab results should be retained in the public report.

### Phase 3: TCP Connect Scan

**Command executed:**

```bash
nmap -sT 192.168.1.37
```

**Purpose:**

To identify accessible TCP ports on the target machine.

**Observation:**

Multiple open TCP ports were discovered.

The results indicated that several network services were accessible on the target.

### Phase 4: Service Version Detection

**Command executed:**

```bash
nmap -sV 192.168.1.37
```

**Purpose:**

To identify services and their software versions.

**Observation:**

Nmap identified FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, MySQL, PostgreSQL and other services.

### Phase 5: Operating System Detection

**Command executed:**

```bash
sudo nmap -O 192.168.1.37
```

**Purpose:**

To estimate the target operating system through TCP/IP fingerprinting.

**Observation:**

Nmap suggested an older Linux 2.6.x operating system family.

### Phase 6: UDP Port Scanning

**Command executed:**

```bash
sudo nmap -sU -p 53,111,161 192.168.1.37
```

**Purpose:**

To identify selected UDP services.

**Observation:**

| Port    | State  | Service |
| ------- | ------ | ------- |
| 53/UDP  | Open   | DNS     |
| 111/UDP | Open   | RPC     |
| 161/UDP | Closed | SNMP    |

### Phase 7: TCP SYN Scan

**Command executed:**

```bash
sudo nmap -sS -p 443,445,3389 192.168.1.37
```

**Purpose:**

To examine selected TCP ports using SYN scanning.

**Observation:**

| Port | State  |
| ---- | ------ |
| 443  | Closed |
| 445  | Open   |
| 3389 | Closed |

### Phase 8: Result Collection

**Command executed:**

```bash
nmap -sV -oA FILENAME2 192.168.1.37
```

**Purpose:**

To save the scan results in different formats.

**Generated files:**

- `FILENAME2.nmap`
- `FILENAME2.gnmap`
- `FILENAME2.xml`

---

# 6. Detailed TCP Port Findings

The following table summarises the open TCP ports identified during the initial scan.

| Port | Service           | Purpose                                |
| ---- | ----------------- | -------------------------------------- |
| 21   | FTP               | File transfer                          |
| 22   | SSH               | Secure remote administration           |
| 23   | Telnet            | Remote terminal access                 |
| 25   | SMTP              | Email transmission                     |
| 53   | DNS               | Domain name resolution                 |
| 80   | HTTP              | Web communication                      |
| 111  | RPC               | Remote procedure calls                 |
| 139  | NetBIOS           | Network communication and file sharing |
| 445  | SMB               | File and printer sharing               |
| 512  | rexec             | Remote command execution service       |
| 513  | rlogin            | Remote login                           |
| 514  | rsh               | Remote shell                           |
| 1099 | Java RMI Registry | Java remote object registry            |
| 1524 | Bindshell         | Remote shell service                   |
| 2049 | NFS               | Network file sharing                   |
| 2121 | FTP               | File transfer                          |
| 3306 | MySQL             | Database service                       |
| 5432 | PostgreSQL        | Database service                       |
| 5900 | VNC               | Remote desktop access                  |
| 6000 | X11               | Graphical display service              |
| 6667 | IRC               | Internet Relay Chat                    |
| 8009 | AJP               | Apache JServ Protocol                  |
| 8180 | HTTP / Tomcat     | Web application service                |

---

# 7. Service Version Analysis

Selected services identified during version detection:

| Port | Detected Service   | Version    |
| ---- | ------------------ | ---------- |
| 21   | vsftpd             | 2.3.4      |
| 22   | OpenSSH            | 4.7p1      |
| 25   | Postfix            | SMTP       |
| 53   | ISC BIND           | 9.4.2      |
| 80   | Apache HTTP Server | 2.2.8      |
| 3306 | MySQL              | 5.0.51a    |
| 5432 | PostgreSQL         | 8.3.x      |
| 6667 | UnrealIRCd         | Identified |
| 8180 | Apache Tomcat      | Identified |

### Analysis

The scan identified several older software versions.

Older versions may contain publicly documented vulnerabilities, depending on the exact build, configuration and available security patches.

However, service detection alone does not establish that a vulnerability is present or exploitable.

Further validation against reliable vulnerability databases and vendor security advisories would be required.

---

# 8. Security Risk Observations

The following are preliminary security observations based on the scan results.

| ID     | Observation                      | Potential Security Concern                                    | Recommended Action                              |
| ------ | -------------------------------- | ------------------------------------------------------------- | ----------------------------------------------- |
| OBS-01 | FTP service exposed              | Unencrypted file transfer may expose credentials or data      | Prefer secure file transfer and restrict access |
| OBS-02 | Telnet service exposed           | Remote communication may lack encryption                      | Disable Telnet and use SSH                      |
| OBS-03 | SMB port accessible              | Unnecessary or weakly configured file sharing may expose data | Restrict SMB access and review configuration    |
| OBS-04 | Database ports accessible        | Unauthorised database access may expose sensitive information | Restrict database access to trusted systems     |
| OBS-05 | Older software versions detected | Known vulnerabilities may affect outdated software            | Validate versions and apply security updates    |
| OBS-06 | Remote access services detected  | Excessive remote access may increase attack surface           | Apply access controls and monitor access        |
| OBS-07 | RPC and NFS services detected    | Unnecessary network sharing or service exposure               | Restrict access to authorised hosts             |

**Important:** These are potential risk observations, not confirmed vulnerabilities.

---

# 9. Recommended Security Controls

The following controls can help reduce the risks associated with exposed services.

### 9.1 Access Control

- Restrict access to authorised users.
- Apply least-privilege permissions.
- Review unnecessary user accounts.
- Enforce strong authentication.

### 9.2 Network Security

- Implement firewall rules.
- Restrict unnecessary open ports.
- Separate critical systems using network segmentation.
- Allow database connections only from authorised systems.

### 9.3 Secure Configuration

- Disable unnecessary services.
- Replace insecure remote access protocols.
- Apply secure service configurations.
- Review exposed network services periodically.

### 9.4 Patch Management

- Maintain an inventory of installed software.
- Identify outdated software versions.
- Review vendor security advisories.
- Apply approved security updates.

### 9.5 Monitoring

- Monitor network traffic.
- Review service access logs.
- Investigate unexpected connections.
- Perform periodic authorised network scans.

---

# 10. Assessment Limitations

This practical had the following limitations:

1. The assessment was limited to Nmap-based network discovery and scanning.
2. Service versions were identified through network responses and may not always be exact.
3. Operating system detection was an estimate.
4. Only selected UDP ports were scanned.
5. No vulnerability exploitation or authentication testing was performed.
6. No firewall configuration review was conducted.
7. The results represent a point-in-time assessment.

Therefore, the findings should not be treated as a complete security assessment.

---

# 11. Final Assessment Summary

| Assessment Activity       | Status     |
| ------------------------- | ---------- |
| Network configuration     | Completed  |
| Host discovery            | Completed  |
| TCP Connect scan          | Completed  |
| Service version detection | Completed  |
| OS detection              | Completed  |
| UDP scanning              | Completed  |
| TCP SYN scanning          | Completed  |
| Result collection         | Completed  |
| Security observations     | Documented |
| Recommendations           | Documented |

### Overall Conclusion

The Nmap practical successfully demonstrated how network discovery and mapping can be performed in a controlled cybersecurity lab.

The assessment identified multiple accessible TCP ports, selected UDP services, software versions and potential security concerns associated with exposed network services.

The practical provided hands-on experience in network reconnaissance, service identification, port analysis and security documentation.

These activities form an important foundation for further learning in vulnerability assessment, penetration testing and Governance, Risk and Compliance (GRC).

---

# 12. Evidence and Supporting Files

Supporting documentation:

- `commands/nmap-commands.md` – Complete Nmap command reference.
- `screenshots/` – Practical execution screenshots.
- `README.md` – Project overview and documentation.

---

# 13. Disclaimer

This report was prepared for educational purposes using an intentionally vulnerable Metasploitable 2 virtual machine.

All scanning activities must be performed only on systems and networks owned by the tester or covered by explicit authorisation.

No unauthorised access or exploitation was performed as part of this assessment.

---

<h3 align="center">🔐 Discover • Analyse • Assess • Secure</h3>

<p align="center">
  <b>Network Security Practical Documentation</b>
</p>
