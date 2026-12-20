# 🏢 Lab Environment Overview
My virtual cybersecurity lab is designed to simulate an enterprise network environment for hands-on cybersecurity learning and security investigations.
The lab architecture includes:
- Active Directory Environment
- Windows Server Infrastructure
- Windows Client Workstations
- Linux Servers
- Demilitarized Zone (DMZ)
- Security Monitoring Environment
- Isolated Attacker Network
- Network Segmentation
- Firewall Security Controls

## 🌐 Lab Layout & Network Topology

This environment is architected based on the **[Mini-lab](https://github.com/H20-Jenish/Mini-lab)** project, providing a segmented enterprise network simulation for security operations training.

### 🔗 Network Architecture Diagram
![Representation: 1](Labs_layout.svg)

### 📋 Topology Components & IP Ranges
| Component | Role / Zone | IP Address | Subnet |
|-----------|-------------|------------|--------|
| Kali Linux | Attacker / Pentest Station | External IP | External IP |
| IIS Server | Web Server / DMZ | `192.168.50.11` | `192.168.50.0/24` (DMZ_ZONE) |
| VLPE Server | Vulnerable Web Server / DMZ | `192.168.50.101` | `192.168.50.0/24` (DMZ_ZONE) |
| AD_SRV | Domain Controller / Admin Zone | `192.168.20.11` | `192.168.20.0/24` (AD_ZONE) |
| AD_WRK | Domain Computer | `192.168.20.21` | `192.168.20.0/24` (AD_ZONE) |
| SOC-WZH | Security Operations Workstation | `192.168.130.11` | `192.168.130.0/24` (SOC_ZONE) |
| fw.rudrait.arc | Firewall / Gateway | N/A | Segments: DMZ, ADMIN, SOC Zones |

> **Note:** All network segments are isolated within VMware Workstation using VMnet configurations as defined in the [Mini-lab repository](https://github.com/H20-Jenish/Mini-lab).

## 🎯 Lab Objectives
The primary objectives of this cybersecurity lab are to:
- Develop practical cybersecurity skills.
- Understand enterprise security architecture.
- Perform authorized security assessments.
- Identify and investigate security threats.
- Analyze Windows and Linux security logs.
- Implement security monitoring solutions.
- Perform vulnerability assessments.
- Configure security controls.
- Investigate simulated security incidents.
- Document security findings and remediation steps.

**Difficulty Level:** Beginner to Intermediate
**Primary Focus:**
- Security Operations Center (SOC)
- Blue Team Security
- Network Security
- Vulnerability Management
- Active Directory Security
- Endpoint Security
- Incident Response

> **Disclaimer:** All security testing is performed within an isolated, authorized virtual lab environment for educational and defensive security purposes.
---
# 📋 Cybersecurity Lab Scenarios
## Lab Overview
| # | Lab Scenario | Technologies | Difficulty | Estimated Time |
|---|--------------|--------------|------------|----------------|
| 01 | [Network Reconnaissance and Service Discovery](01-Network-Reconnaissance/README.MD) | Kali Linux, Nmap | Beginner | 2–3 Hours |
<<<<<<< HEAD
| 02 | [Windows Failed Login Detection](02-Windows-Login-Detection/README.MD) | Windows Server, Event Viewer, Wazuh | Beginner | 2–3 Hours |
| 03 | [Active Directory Account Lockout Investigation](03-AD-Account-Lockout/README.MD) | Active Directory, PowerShell | Beginner | 3–4 Hours |
| 04 | [Network Traffic Analysis](04-Network-Traffic-Analysis/README.MD) | Wireshark, tcpdump | Beginner | 2–3 Hours |
| 05 | [Firewall Rule Testing and Network Segmentation](05-Firewall-Segmentation/README.MD) | pfSense, Nmap | Beginner | 3–4 Hours |
| 06 | [Vulnerability Scanning and Remediation](06-Vulnerability-Scanning/README.MD) | Nessus Essentials, Nmap | Intermediate | 4–6 Hours |
| 07 | [Suspicious PowerShell Activity Detection](07-PowerShell-Detection/README.MD) | Sysmon, PowerShell, Wazuh | Intermediate | 3–5 Hours |
| 08 | [Active Directory Security Auditing](08-AD-Security-Auditing/README.MD) | Active Directory, PowerShell, GPO | Intermediate | 4–5 Hours |
| 09 | [DMZ Web Server Security Assessment](09-DMZ-Security/README.MD) | Kali Linux, Nmap, Nikto | Intermediate | 3–5 Hours |
| 10 | [SSH Brute-Force Detection and Mitigation](10-SSH-Security/README.MD) | Ubuntu, Wazuh, Fail2ban | Intermediate | 3–4 Hours |
| 11 | [Windows Endpoint Hardening and Validatio](11-Endpoint-Hardening/README.MD) | Microsoft Defender, GPO | Intermediate | 4–5 Hours |
| 12 | [Simulated Security Incident Investigation](12-Incident-Response/README.MD) | Wazuh, Wireshark, Windows Logs | Intermediate | 4–6 Hours |
=======
| 02 | [Windows Failed Login Detection](Lab_Environment/02-Windows-Login-Detection/README.MD) | Windows Server, Event Viewer, Wazuh | Beginner | 2–3 Hours |
| 03 | [Active Directory Account Lockout Investigation](Lab_Environment\03-AD-Account-Lockout\README.MD) | Active Directory, PowerShell | Beginner | 3–4 Hours |
| 04 | [Network Traffic Analysis](Lab_Environment\04-Network-Traffic-Analysis\README.MD) | Wireshark, tcpdump | Beginner | 2–3 Hours |
| 05 | [Firewall Rule Testing and Network Segmentation](Lab_Environment\05-Firewall-Segmentation\README.MD) | pfSense, Nmap | Beginner | 3–4 Hours |
| 06 | [Vulnerability Scanning and Remediation](Lab_Environment/06-Vulnerability-Scanning/README.MD) | Nessus Essentials, Nmap | Intermediate | 4–6 Hours |
| 07 | [Suspicious PowerShell Activity Detection](Lab_Environment\07-PowerShell-Detection\README.MD) | Sysmon, PowerShell, Wazuh | Intermediate | 3–5 Hours |
| 08 | [Active Directory Security Auditing](Lab_Environment\08-AD-Security-Auditing\README.MD) | Active Directory, PowerShell, GPO | Intermediate | 4–5 Hours |
| 09 | [DMZ Web Server Security Assessment](Lab_Environment\09-DMZ-Security\README.MD) | Kali Linux, Nmap, Nikto | Intermediate | 3–5 Hours |
| 10 | [SSH Brute-Force Detection and Mitigation](Lab_Environment\10-SSH-Security\README.MD) | Ubuntu, Wazuh, Fail2ban | Intermediate | 3–4 Hours |
| 11 | [Windows Endpoint Hardening and Validatio](Lab_Environment\11-Endpoint-Hardening\README.MD) | Microsoft Defender, GPO | Intermediate | 4–5 Hours |
| 12 | [Simulated Security Incident Investigation](Lab_Environment\12-Incident-Response\README.MD) | Wazuh, Wireshark, Windows Logs | Intermediate | 4–6 Hours |
>>>>>>> dc7f8e8437dd2e37c064626166923d73c43cba4f

*Estimated times assume the virtual infrastructure is already configured.*

---

# 📊 Lab Progress Tracker

| Lab | Difficulty | Status |
|-----|------------|--------|
| 01 - Network Reconnaissance | Beginner | 🔄 In Progress|
| 02 - Windows Login Detection | Beginner | 🔄 In Progress |
| 03 - AD Account Lockout Investigation | Beginner | 🔄 In Progress |
| 04 - Network Traffic Analysis | Beginner | 🔄 In Progress |
| 05 - Firewall Segmentation | Beginner | 🔄 In Progress |
| 06 - Vulnerability Management | Intermediate | 🔄 In Progress |
| 07 - PowerShell Detection | Intermediate | 🔄 In Progress |
| 08 - AD Security Auditing | Intermediate | 🔄 In Progress |
| 09 - DMZ Security Assessment | Intermediate | 🔄 In Progress |
| 10 - SSH Security | Intermediate | 🔄 In Progress |
| 11 - Endpoint Hardening | Intermediate | 🔄 In Progress |
| 12 - Incident Response | Intermediate | 🔄 In Progress |

### Status Legend

- ✅ Completed
- 🔄 In Progress
- ⬜ Planned

*Update each project status as work progresses.*

---

# 📝 Project Documentation Standards

Each completed cybersecurity lab will include:

## 1. Project Overview
- Scenario description
- Security problem
- Project objectives

## 2. Lab Environment
- Virtual machines used
- Operating systems
- Network configuration
- Security tools

## 3. Implementation
- Configuration steps
- Commands executed
- Security settings applied

## 4. Security Testing
- Testing methodology
- Test scenarios
- Observed results

## 5. Investigation and Findings
- Security observations
- Relevant logs
- Identified vulnerabilities
- Root cause analysis

## 6. Remediation
- Security recommendations
- Configuration improvements
- Corrective actions

## 7. Validation
- Verification steps
- Before-and-after results
- Final security assessment

## 8. Evidence
- Screenshots
- Log samples
- Configuration files
- Investigation reports

---

# 🛠️ Tools and Technologies

## Operating Systems
- Windows 11
- Windows Server 2025
- Ubuntu Linux
- Kali Linux

## Security Monitoring
- Wazuh
- Windows Event Viewer
- Sysmon

## Network Security
- Nmap
- Wireshark
- tcpdump
- pfSense

## Vulnerability Assessment
- Nessus Essentials/OpenVAS
- Nikto
- Nmap

## Identity and Access Management
- Active Directory
- Group Policy
- PowerShell

## Endpoint Security
- Microsoft Defender
- Windows Firewall
- Wazuh XDR
- Sysmon

## Linux Security
- OpenSSH
- Fail2ban
- Linux Authentication Logs

## Security Frameworks
- MITRE ATT&CK
- NIST Cybersecurity Framework
- CIS Controls

---

# 🚀 Recommended Learning Path

## Phase 1: Foundational Security Skills

Complete the following beginner-level projects:

1. Network Reconnaissance
2. Windows Failed Login Detection
3. Active Directory Account Lockout Investigation
4. Network Traffic Analysis
5. Firewall Configuration and Segmentation

## Phase 2: Security Monitoring and Hardening

Complete the following intermediate projects:

6. Vulnerability Scanning and Remediation
7. Suspicious PowerShell Activity Detection
8. Active Directory Security Auditing
9. DMZ Web Server Security Assessment
10. SSH Brute-Force Detection and Mitigation
11. Windows Endpoint Hardening

## Phase 3: Security Incident Investigation

Complete the final scenario:

12. Simulated Security Incident Investigation

This project combines skills developed throughout the previous scenarios, including:

- Security Monitoring
- Windows Event Analysis
- Network Traffic Analysis
- Threat Detection
- Incident Investigation
- Security Reporting

---

# 📂 GitHub Repository Structure

The repository is organized into separate directories for each cybersecurity scenario.

```text
Lab_Environment_Overview/
│
├── README.md
│
├── 01-Network-Reconnaissance/
│   ├── README.md
│   ├── screenshots/
│   └── findings.md
│
├── 02-Windows-Login-Detection/
│   ├── README.md
│   ├── screenshots/
│   └── investigation.md
│
├── 03-AD-Account-Lockout/
│   ├── README.md
│   └── screenshots/
│
├── 04-Network-Traffic-Analysis/
│   ├── README.md
│   └── screenshots/
│
├── 05-Firewall-Segmentation/
│   ├── README.md
│   └── screenshots/
│
├── 06-Vulnerability-Management/
│   ├── README.md
│   └── remediation.md
│
├── 07-PowerShell-Detection/
│   ├── README.md
│   └── screenshots/
│
├── 08-AD-Security-Auditing/
│   ├── README.md
│   └── findings.md
│
├── 09-DMZ-Security/
│   ├── README.md
│   └── screenshots/
│
├── 10-SSH-Security/
│   ├── README.md
│   └── screenshots/
│
├── 11-Endpoint-Hardening/
│   ├── README.md
│   └── checklist.md
│
└── 12-Incident-Response/
    ├── README.md
    ├── screenshots/
    └── incident-report.md
```

---

# 📫 Connect With Me

- **GitHub:** https://github.com/H20-Jenish
- **LinkedIn:** www.linkedin.com/in/spatel275

---

# 🎯 Career Objectives

My goal is to transition from enterprise IT support into a cybersecurity-focused role.

Through this virtual cybersecurity lab, I am developing practical skills in:

- Security Operations Center (SOC)
- Security Monitoring
- Threat Detection
- Vulnerability Management
- Network Security
- Active Directory Security
- Endpoint Security
- Incident Response
- Security Investigation and Reporting

---

# ⭐ Final Note

This repository documents my ongoing cybersecurity learning journey through practical, hands-on projects.

Each completed scenario will include technical documentation, security findings, configuration details, and supporting evidence.

My objective is to demonstrate practical cybersecurity knowledge and build a professional portfolio supporting my transition into cybersecurity.

**Thank you for visiting my cybersecurity lab repo!**
