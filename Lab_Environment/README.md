# 🏢 Lab Environment Overview

My virtual cybersecurity lab is designed to simulate an
enterprise network environment for hands-on cybersecurity
learning and security investigations.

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

> **Disclaimer:** All security testing is performed within
> an isolated, authorized virtual lab environment for
> educational and defensive security purposes.

---

# 📋 Cybersecurity Lab Scenarios

## Lab Overview

| # | Lab Scenario | Technologies | Difficulty | Estimated Time |
|---|--------------|--------------|------------|----------------|
| 01 | Network Reconnaissance and Service Discovery | Kali Linux, Nmap | Beginner | 2–3 Hours |
| 02 | Windows Failed Login Detection | Windows Server, Event Viewer, Wazuh | Beginner | 2–3 Hours |
| 03 | Active Directory Account Lockout Investigation | Active Directory, PowerShell | Beginner | 3–4 Hours |
| 04 | Network Traffic Analysis | Wireshark, tcpdump | Beginner | 2–3 Hours |
| 05 | Firewall Rule Testing and Network Segmentation | pfSense, Nmap | Beginner | 3–4 Hours |
| 06 | Vulnerability Scanning and Remediation | Nessus Essentials, Nmap | Intermediate | 4–6 Hours |
| 07 | Suspicious PowerShell Activity Detection | Sysmon, PowerShell, Wazuh | Intermediate | 3–5 Hours |
| 08 | Active Directory Security Auditing | Active Directory, PowerShell, GPO | Intermediate | 4–5 Hours |
| 09 | DMZ Web Server Security Assessment | Kali Linux, Nmap, Nikto | Intermediate | 3–5 Hours |
| 10 | SSH Brute-Force Detection and Mitigation | Ubuntu, Wazuh, Fail2ban | Intermediate | 3–4 Hours |
| 11 | Windows Endpoint Hardening and Validation | Microsoft Defender, GPO | Intermediate | 4–5 Hours |
| 12 | Simulated Security Incident Investigation | Wazuh, Wireshark, Windows Logs | Intermediate | 4–6 Hours |

*Estimated times assume the virtual infrastructure is already configured.*

---

# 🔵 LAB 01: Network Reconnaissance and Service Discovery

**Difficulty:** Beginner

**Environment:** Kali Linux → Internal Network

**Category:** Network Security

## 📖 Scenario

You are a security analyst responsible for identifying
active devices, open ports, and exposed network services
within an organization's internal network.

Your objective is to perform network reconnaissance
and identify potential security risks.

## 🎯 Objectives

- Identify active devices within the network.
- Discover open TCP ports.
- Identify running network services.
- Understand network exposure.
- Identify unnecessary services.
- Recommend security improvements.

## 🛠️ Tools

- Kali Linux
- Nmap
- Linux Terminal

## 🔬 Lab Tasks

1. Identify the subnet assigned to the lab.
2. Perform network host discovery.
3. Identify active devices.
4. Scan selected systems for open ports.
5. Identify running services and versions.
6. Document exposed services.
7. Recommend security improvements.

## 💻 Example Commands

### Discover Active Hosts

```bash
nmap -sn 192.168.10.0/24
```

### Identify Open Ports and Services

```bash
nmap -sV 192.168.10.20
```

### Scan Specific Ports

```bash
nmap -p 21,22,80,443,445,3389 192.168.10.20
```

Replace the example addresses with your authorized
lab network addresses.

## 📸 GitHub Evidence

- Network architecture diagram
- Nmap scan results
- Discovered hosts
- Open ports and services
- Security observations
- Remediation recommendations

## 🧠 Skills Demonstrated

- Network Reconnaissance
- TCP/IP Networking
- Port Scanning
- Service Enumeration
- Network Security Assessment

---

# 🔵 LAB 02: Windows Failed Login Detection

**Difficulty:** Beginner

**Environment:** Windows Server → Wazuh

**Category:** SOC and Threat Detection

## 📖 Scenario

A user account experiences multiple failed login attempts.

As a SOC analyst, your responsibility is to identify
suspicious authentication activity and investigate
the security events.

## 🎯 Objectives

- Understand Windows authentication logging.
- Identify failed login events.
- Monitor authentication activity.
- Investigate suspicious login attempts.
- Analyze SIEM alerts.

## 🛠️ Tools

- Windows Server
- Windows Event Viewer
- Wazuh SIEM
- Windows Security Logs

## 🔬 Lab Tasks

1. Enable Windows security auditing.
2. Create a dedicated test account.
3. Generate controlled failed login attempts.
4. Open Windows Event Viewer.
5. Identify Event ID 4625.
6. Review account and source workstation details.
7. Verify log collection in Wazuh.
8. Investigate generated alerts.
9. Document findings.

## 📊 Important Windows Event IDs

| Event ID | Description |
|----------|-------------|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4740 | User Account Locked Out |
| 4720 | User Account Created |
| 4726 | User Account Deleted |

## 📸 GitHub Evidence

- Windows Event Viewer screenshots
- Wazuh security alerts
- Authentication event analysis
- Investigation findings
- Security recommendations

## 🧠 Skills Demonstrated

- SIEM Monitoring
- Windows Security Logs
- Authentication Analysis
- Threat Detection
- Security Incident Investigation

---

# 🟢 LAB 03: Active Directory Account Lockout Investigation

**Difficulty:** Beginner

**Environment:** Domain Controller → Windows Client

**Category:** Active Directory Security

## 📖 Scenario

A domain user reports being unable to log in because
their Active Directory account is locked.

Your responsibility is to investigate the lockout,
identify the cause, and restore access.

## 🎯 Objectives

- Understand Active Directory account lockout policies.
- Investigate authentication failures.
- Identify locked accounts.
- Review Windows security events.
- Resolve account lockout issues.

## 🛠️ Tools

- Windows Server
- Active Directory
- PowerShell
- Event Viewer
- Group Policy

## 🔬 Lab Tasks

1. Create a test domain user.
2. Configure an account lockout policy.
3. Generate failed authentication attempts.
4. Investigate Event ID 4740.
5. Identify the locked account.
6. Determine the originating workstation.
7. Unlock the account.
8. Document the root cause and resolution.

## 💻 Example PowerShell Commands

### Identify Locked Accounts

```powershell
Search-ADAccount -LockedOut
```

### Review Domain Password Policy

```powershell
Get-ADDefaultDomainPasswordPolicy
```

## 📸 GitHub Evidence

- Account lockout policy configuration
- Active Directory screenshots
- Event Viewer logs
- PowerShell output
- Root cause analysis
- Resolution documentation

## 🧠 Skills Demonstrated

- Active Directory Security
- Identity Management
- Authentication Troubleshooting
- Security Event Analysis
- Account Security Policies

---

# 🟡 LAB 04: Network Traffic Analysis

**Difficulty:** Beginner

**Environment:** Kali Linux → Ubuntu Server

**Category:** Network Security

## 📖 Scenario

You are investigating network communication between
two systems to understand normal traffic patterns
and identify potentially suspicious activity.

## 🎯 Objectives

- Capture network packets.
- Analyze network protocols.
- Understand TCP communication.
- Identify source and destination addresses.
- Review DNS traffic.
- Investigate network connections.

## 🛠️ Tools

- Wireshark
- tcpdump
- Kali Linux
- Ubuntu Server

## 🔬 Lab Tasks

1. Start Wireshark.
2. Select the appropriate network interface.
3. Capture network traffic.
4. Generate DNS requests.
5. Establish an SSH connection.
6. Analyze TCP handshakes.
7. Identify source and destination IP addresses.
8. Document network communication patterns.

## 💻 Wireshark Filters

### DNS Traffic

```text
dns
```

### TCP Traffic

```text
tcp
```

### SSH Traffic

```text
tcp.port == 22
```

### TCP SYN Packets

```text
tcp.flags.syn == 1
```

## 📸 GitHub Evidence

- Wireshark packet captures
- DNS query analysis
- TCP handshake screenshots
- Protocol analysis
- Network traffic findings

## 🧠 Skills Demonstrated

- Packet Analysis
- Network Protocols
- TCP/IP
- DNS Analysis
- Network Traffic Investigation

---

# 🔴 LAB 05: Firewall Rule Testing and Network Segmentation

**Difficulty:** Beginner

**Environment:** pfSense → Internal Network → DMZ

**Category:** Network Security

## 📖 Scenario

An organization wants to restrict communication
between its internal network and DMZ.

Your responsibility is to implement firewall rules
and verify network segmentation.

## 🎯 Objectives

- Understand firewall rules.
- Configure network access controls.
- Restrict unnecessary communication.
- Validate network segmentation.
- Analyze firewall logs.

## 🛠️ Tools

- pfSense
- Nmap
- Kali Linux
- Windows/Linux Virtual Machines

## 🔬 Lab Tasks

1. Review existing firewall rules.
2. Identify internal and DMZ networks.
3. Configure access restrictions.
4. Allow required services.
5. Block unnecessary traffic.
6. Test connectivity before and after changes.
7. Review firewall logs.
8. Document results.

## 📊 Example Firewall Policy

| Source | Destination | Port | Action |
|--------|-------------|------|--------|
| Internal Network | DMZ Web Server | 443 | Allow |
| DMZ | Internal Network | Any | Block |
| Admin Workstation | DMZ Server | 22 | Allow |
| Attacker Network | Domain Controller | 3389 | Block |

These rules are illustrative and should be adapted
to the actual lab architecture.

## 📸 GitHub Evidence

- Network architecture diagram
- Firewall rule screenshots
- Connectivity tests
- Firewall logs
- Before-and-after results

## 🧠 Skills Demonstrated

- Firewall Management
- Network Segmentation
- Access Control
- Network Security Architecture
- Security Policy Validation

---

# 🟠 LAB 06: Vulnerability Scanning and Remediation

**Difficulty:** Intermediate

**Environment:** Kali Linux → Windows/Ubuntu

**Category:** Vulnerability Management

## 📖 Scenario

You are responsible for identifying security
vulnerabilities within an organization's servers.

Your objective is to identify weaknesses,
assess their severity, and validate remediation.

## 🎯 Objectives

- Perform vulnerability assessments.
- Identify security weaknesses.
- Understand vulnerability severity.
- Recommend remediation.
- Validate security improvements.

## 🛠️ Tools

- Nessus Essentials
- Nmap
- Windows Server
- Ubuntu Linux

## 🔬 Lab Tasks

1. Select an authorized lab target.
2. Perform a vulnerability scan.
3. Review identified findings.
4. Categorize vulnerabilities by severity.
5. Identify remediation priorities.
6. Apply security updates or configuration changes.
7. Rescan the target.
8. Compare results.
9. Document findings.

## 📸 GitHub Evidence

- Vulnerability scan summary
- Identified security findings
- Severity classifications
- Remediation actions
- Before-and-after scan results
- Final security assessment

## 🧠 Skills Demonstrated

- Vulnerability Assessment
- Risk Assessment
- Vulnerability Management
- Security Remediation
- Security Validation

---

# 🟣 LAB 07: Suspicious PowerShell Activity Detection

**Difficulty:** Intermediate

**Environment:** Windows Client → Sysmon → Wazuh

**Category:** Endpoint Security and Threat Detection

## 📖 Scenario

A SOC analyst receives an alert related to
unusual PowerShell activity on a Windows workstation.

The objective is to investigate the process
execution and determine whether the activity
requires further investigation.

## 🎯 Objectives

- Enable PowerShell security logging.
- Configure Sysmon monitoring.
- Analyze process execution.
- Investigate PowerShell activity.
- Correlate endpoint security events.

## 🛠️ Tools

- Windows PowerShell
- Sysmon
- Wazuh
- Windows Event Viewer

## 🔬 Lab Tasks

1. Enable PowerShell Script Block Logging.
2. Configure Sysmon process monitoring.
3. Execute a harmless PowerShell test command.
4. Review PowerShell Event ID 4104.
5. Review Sysmon Event ID 1.
6. Analyze process execution details.
7. Verify log collection in Wazuh.
8. Document investigation findings.

## 💻 Example PowerShell Command

```powershell
Get-Process | Select-Object -First 10
```

## 📊 Important Event IDs

| Event ID | Description |
|----------|-------------|
| 4104 | PowerShell Script Block Logging |
| Sysmon 1 | Process Creation |

## 📸 GitHub Evidence

- PowerShell logging configuration
- Sysmon event logs
- Wazuh monitoring results
- Process execution analysis
- Investigation findings

## 🧠 Skills Demonstrated

- Endpoint Monitoring
- PowerShell Security
- Process Analysis
- Threat Detection
- Security Log Correlation

---

# 🟢 LAB 08: Active Directory Security Auditing

**Difficulty:** Intermediate

**Environment:** Windows Server → Active Directory

**Category:** Identity and Access Management

## 📖 Scenario

An organization wants to review its Active Directory
security configuration to identify potential weaknesses.

Your responsibility is to audit user accounts,
privileged groups, and security policies.

## 🎯 Objectives

- Review Active Directory security settings.
- Identify privileged accounts.
- Audit account permissions.
- Review password policies.
- Identify potential misconfigurations.
- Recommend improvements.

## 🛠️ Tools

- Active Directory
- Windows Server
- PowerShell
- Group Policy Management

## 🔬 Lab Tasks

1. Review domain password policies.
2. Identify privileged groups.
3. Review domain administrator memberships.
4. Audit inactive test accounts.
5. Review Group Policy configurations.
6. Identify excessive permissions.
7. Recommend security improvements.
8. Document findings.

## 💻 Example PowerShell Commands

### Review Domain Administrators

```powershell
Get-ADGroupMember "Domain Admins"
```

### Review User Account Status

```powershell
Get-ADUser -Filter * -Properties Enabled |
Select-Object Name, Enabled
```

## 📸 GitHub Evidence

- Active Directory security checklist
- PowerShell audit results
- Privileged group review
- Group Policy screenshots
- Identified security weaknesses
- Remediation recommendations

## 🧠 Skills Demonstrated

- Identity and Access Management
- Active Directory Security
- Privileged Access Review
- Security Auditing
- Access Control

---

# 🔴 LAB 09: DMZ Web Server Security Assessment

**Difficulty:** Intermediate

**Environment:** Kali Linux → DMZ Web Server

**Category:** Web and Network Security

## 📖 Scenario

An organization has deployed a web server
within its DMZ.

Your responsibility is to evaluate its
security configuration and identify
potential weaknesses.

## 🎯 Objectives

- Identify exposed web services.
- Review HTTP security headers.
- Understand TLS configuration.
- Identify unnecessary services.
- Recommend web server hardening.
- Validate configuration improvements.

## 🛠️ Tools

- Kali Linux
- Nmap
- Nikto
- curl
- Ubuntu Web Server

## 🔬 Lab Tasks

1. Identify exposed services.
2. Review HTTP response headers.
3. Check TLS configuration.
4. Identify unnecessary services.
5. Perform an authorized web security assessment.
6. Apply appropriate hardening changes.
7. Validate improvements.
8. Document findings.

## 💻 Example Commands

### Identify Web Services

```bash
nmap -sV -p 80,443 192.168.20.10
```

### Review HTTP Headers

```bash
curl -I http://192.168.20.10
```

### Basic Web Server Assessment

```bash
nikto -h http://192.168.20.10
```

Use these commands only against authorized lab systems.

## 📸 GitHub Evidence

- Web server scan results
- HTTP security header analysis
- Identified security findings
- Configuration changes
- Validation results

## 🧠 Skills Demonstrated

- Web Server Security
- Vulnerability Assessment
- DMZ Security
- HTTP Security
- Security Hardening

---

# 🟡 LAB 10: SSH Brute-Force Detection and Mitigation

**Difficulty:** Intermediate

**Environment:** Ubuntu Server → Wazuh

**Category:** Linux Security

## 📖 Scenario

An Ubuntu server experiences repeated
unsuccessful SSH authentication attempts.

Your responsibility is to investigate
the activity and implement controls
to reduce unauthorized login attempts.

## 🎯 Objectives

- Monitor SSH authentication activity.
- Identify failed login attempts.
- Analyze Linux authentication logs.
- Configure Fail2ban.
- Validate intrusion prevention controls.
- Review SIEM alerts.

## 🛠️ Tools

- Ubuntu Linux
- OpenSSH
- Wazuh
- Fail2ban
- Linux Journal Logs

## 🔬 Lab Tasks

1. Enable SSH authentication logging.
2. Create a dedicated test account.
3. Generate controlled failed login attempts.
4. Review authentication logs.
5. Configure Fail2ban.
6. Verify temporary IP blocking.
7. Confirm Wazuh receives relevant events.
8. Document findings.

## 💻 Example Commands

### Review SSH Logs

```bash
sudo journalctl -u ssh
```

### Check Fail2ban Status

```bash
sudo fail2ban-client status sshd
```

## 📸 GitHub Evidence

- SSH authentication logs
- Fail2ban configuration
- Failed login detection
- Wazuh security alerts
- Mitigation validation

## 🧠 Skills Demonstrated

- Linux Security
- SSH Security
- Authentication Monitoring
- Intrusion Prevention
- SIEM Monitoring

---

# 🔵 LAB 11: Windows Endpoint Hardening and Validation

**Difficulty:** Intermediate

**Environment:** Windows Client → Active Directory

**Category:** Endpoint Security

## 📖 Scenario

An organization wants to improve
the security of its Windows workstations.

Your responsibility is to review
existing configurations and implement
appropriate endpoint security controls.

## 🎯 Objectives

- Review Windows security settings.
- Configure Microsoft Defender.
- Enable Windows Firewall.
- Review local administrator permissions.
- Apply security policies.
- Validate endpoint protection.

## 🛠️ Tools

- Windows 10/11
- Microsoft Defender
- Windows Firewall
- Group Policy
- PowerShell

## 🔬 Lab Tasks

1. Review Windows Defender settings.
2. Enable Windows Firewall.
3. Configure appropriate password policies.
4. Review local administrator memberships.
5. Disable unnecessary services.
6. Apply suitable security baseline settings.
7. Validate configuration changes.
8. Document improvements.

## 📸 GitHub Evidence

- Initial endpoint security configuration
- Security hardening checklist
- Group Policy settings
- Microsoft Defender configuration
- Validation screenshots
- Security improvement summary

## 🧠 Skills Demonstrated

- Endpoint Security
- Windows Hardening
- Microsoft Defender
- Security Policy Implementation
- Endpoint Protection

---

# 🟠 LAB 12: Simulated Security Incident Investigation

**Difficulty:** Intermediate

**Environment:** Kali Linux → Windows Client → Wazuh

**Category:** SOC and Incident Response

## 📖 Scenario

A security monitoring system reports
suspicious authentication activity
originating from a workstation.

As a SOC analyst, you are responsible
for investigating the incident,
identifying affected systems,
and documenting the findings.

## 🎯 Objectives

- Investigate security alerts.
- Analyze Windows authentication logs.
- Correlate multiple security events.
- Identify affected accounts.
- Create an incident timeline.
- Recommend containment actions.
- Prepare an incident investigation report.

## 🛠️ Tools

- Wazuh SIEM
- Windows Event Viewer
- Wireshark
- Windows Server
- Kali Linux

## 🔬 Lab Tasks

1. Generate controlled failed authentication attempts.
2. Review Wazuh alerts.
3. Identify affected user accounts.
4. Correlate Windows security events.
5. Review relevant network traffic.
6. Identify the originating workstation.
7. Create an incident timeline.
8. Recommend containment and remediation actions.
9. Prepare an incident report.

## 📊 Example Incident Timeline

| Time | Event | Evidence |
|------|-------|----------|
| 10:00 | First Failed Login | Event ID 4625 |
| 10:02 | Multiple Authentication Failures | Wazuh Alerts |
| 10:05 | Test Account Locked | Event ID 4740 |
| 10:10 | Investigation Started | Analyst Notes |
| 10:20 | Source Workstation Identified | Windows Logs |
| 10:30 | Mitigation Verified | Security Event Review |

*This timeline is illustrative and should be replaced
with actual timestamps and evidence from the lab.*

## 📸 GitHub Evidence

- Wazuh security alerts
- Windows security logs
- Network traffic analysis
- Incident timeline
- Investigation findings
- Recommended corrective actions
- Final incident report

## 🧠 Skills Demonstrated

- SOC Investigation
- Security Event Correlation
- Incident Response
- Threat Detection
- Security Reporting

---

# 📂 GitHub Repository Structure

The repository is organized into separate directories
for each cybersecurity scenario.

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

# ⭐ Recommended Projects for Career Transition

Based on my professional experience in Windows
endpoint support, enterprise IT infrastructure,
and healthcare technology, I am prioritizing
the following cybersecurity projects.

| Priority | Project | Career Relevance |
|----------|---------|------------------|
| 1 | Windows Failed Login Detection | SOC Analyst |
| 2 | Active Directory Security Auditing | Security Analyst |
| 3 | Vulnerability Scanning and Remediation | Vulnerability Management |
| 4 | Firewall and Network Segmentation | Network Security |
| 5 | Simulated Security Incident Investigation | Incident Response |

---

# 📊 Lab Progress Tracker

| Lab | Difficulty | Status |
|-----|------------|--------|
| 01 - Network Reconnaissance | Beginner | ⬜ Planned |
| 02 - Windows Login Detection | Beginner | ⬜ Planned |
| 03 - AD Account Lockout Investigation | Beginner | ⬜ Planned |
| 04 - Network Traffic Analysis | Beginner | ⬜ Planned |
| 05 - Firewall Segmentation | Beginner | ⬜ Planned |
| 06 - Vulnerability Management | Intermediate | ⬜ Planned |
| 07 - PowerShell Detection | Intermediate | ⬜ Planned |
| 08 - AD Security Auditing | Intermediate | ⬜ Planned |
| 09 - DMZ Security Assessment | Intermediate | ⬜ Planned |
| 10 - SSH Security | Intermediate | ⬜ Planned |
| 11 - Endpoint Hardening | Intermediate | ⬜ Planned |
| 12 - Incident Response | Intermediate | ⬜ Planned |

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
- Windows 10/11
- Windows Server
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
- Nessus Essentials
- Nikto
- Nmap

## Identity and Access Management
- Active Directory
- Group Policy
- PowerShell

## Endpoint Security
- Microsoft Defender
- Windows Firewall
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

# 🎯 Career Objectives

My goal is to transition from enterprise IT support
into a cybersecurity-focused role.

Through this virtual cybersecurity lab,
I am developing practical skills in:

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

This project combines skills developed throughout
the previous scenarios, including:

- Security Monitoring
- Windows Event Analysis
- Network Traffic Analysis
- Threat Detection
- Incident Investigation
- Security Reporting

---

# 📫 Connect With Me

- **GitHub:** [Add GitHub Profile]
- **LinkedIn:** [Add LinkedIn Profile]

---

# ⭐ Final Note

This repository documents my ongoing cybersecurity
learning journey through practical, hands-on projects.

Each completed scenario will include technical
documentation, security findings, configuration
details, and supporting evidence.

My objective is to demonstrate practical cybersecurity
knowledge and build a professional portfolio
supporting my transition into cybersecurity.

**Thank you for visiting my cybersecurity lab portfolio!**