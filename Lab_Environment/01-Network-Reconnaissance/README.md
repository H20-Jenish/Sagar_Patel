# 🔵 LAB 01: Network Reconnaissance and Service Discovery

**Difficulty:** Beginner  
**Environment:** Kali Linux → Internal Network  
**Category:** Network Security  

---

## 📖 Scenario

You are a security analyst responsible for identifying active devices, open ports, and exposed network services within an organization's internal network. Your objective is to perform network reconnaissance and identify potential security risks.

---

## 🎯 Objectives

- Identify active devices within the network
- Discover open TCP ports
- Identify running network services
- Understand network exposure
- Identify unnecessary services
- Recommend security improvements

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Kali Linux | Attack/assessment platform |
| Nmap | Network discovery and port scanning |
| Linux Terminal | Command-line execution |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Preparation

#### Step 1.1: Identify the Subnet Assigned to the Lab

Before starting reconnaissance, determine your lab network's subnet.

**Action:** Check your Kali Linux interface IP address and calculate the subnet.

```bash
ip addr show eth0
# or
ifconfig eth0
```

If your lab uses `192.168.10.x`, then:
- Network ID: `192.168.10.0`
- Subnet Mask: `255.255.255.0` (/24)
- Broadcast Address: `192.168.10.255`

**Image Placeholder:** `[IMAGE: Network architecture diagram showing Kali Linux, internal network segment, and target workstations]`

---

#### Step 1.2: Verify Nmap Installation

```bash
nmap --version
```

If not installed, install via Kali repositories:
```bash
apt update && apt install nmap -y
```

**Image Placeholder:** `[IMAGE: Terminal screenshot showing nmap version output]`

---

### Phase 2: Network Host Discovery

#### Step 2.1: Ping Sweep (Host Discovery)

Use Nmap's ping sweep to identify all active hosts in the subnet.

```bash
nmap -sn 192.168.10.0/24
```

**Parameters:**
- `-sP` or `-sn`: Ping scan (no port scanning)
- `192.168.10.0/24`: Target network range

**Expected Output:** Lists of hosts that respond to ICMP ping requests.

**Image Placeholder:** `[IMAGE: Nmap output showing active hosts from ping sweep]`

---

#### Step 2.2: ARP Scan (Layer 2 Discovery)

For more detailed host information including MAC addresses:

```bash
nmap -PR 192.168.10.0/24
```

**Parameters:**
- `-Pn`: Skip ping checks (useful for firewalled networks)
- `-PR`: Resolve ARP entries to get MAC addresses

---

### Phase 3: Port and Service Enumeration

#### Step 3.1: Full TCP Port Scan with Service Version Detection

Scan all open ports on a target system:

```bash
nmap -sV 192.168.10.20
```

**Parameters:**
- `-sV`: Detect service names and versions (TCP connect scan)
- `192.168.10.20`: Target IP address

**Image Placeholder:** `[IMAGE: Nmap output showing open ports, services, and versions]`

---

#### Step 3.2: TCP SYN Scan (Stealth Scan)

```bash
nmap -sS -sV 192.168.10.20
```

**Parameters:**
- `-sS`: SYN scan (half-open, faster than full connect)
- `-sV`: Service version detection

---

#### Step 3.3: Scan Specific Ports

Focus on commonly used ports:

```bash
nmap -p 21,22,80,443,445,3389 192.168.10.20
```

**Parameters:**
- `-p`: Specify specific port numbers (comma-separated)
- `21`: FTP
- `22`: SSH
- `80`: HTTP
- `443`: HTTPS
- `445`: SMB/CIFS
- `3389`: RDP

---

#### Step 3.4: UDP Port Scan

```bash
nmap -sU 192.168.10.20
```

**Parameters:**
- `-sU`: UDP scan (UDP is less common but important)

---

### Phase 4: Service Analysis and Documentation

#### Step 4.1: Identify Running Services from Nmap Output

From the `nmap -sV` output, note:
- **Open ports** with their service names
- **Version numbers** (e.g., Apache httpd 2.4.41)
- **State** (open, closed, filtered)

#### Step 4.2: Cross-Reference with Known Services

| Port | Service | Common Vulnerabilities |
|------|---------|------------------------|
| 21 | FTP | Cleartext credentials |
| 22 | SSH | Brute-force attacks |
| 80 | HTTP | Unencrypted traffic |
| 443 | HTTPS | TLS configuration review |
| 445 | SMB | EternalBlue, ransomware |
| 3389 | RDP | BlueKeep vulnerability |

**Image Placeholder:** `[IMAGE: Table of discovered services with associated vulnerabilities]`

---

### Phase 5: Security Observations and Recommendations

#### Step 5.1: Document Findings

Create a findings table:

| Target IP | Open Ports | Services | Risk Level |
|-----------|------------|----------|------------|
| 192.168.10.20 | 22, 443 | SSH, Apache | Medium |
| 192.168.10.25 | 21, 22, 80, 445 | FTP, SSH, HTTP, SMB | High |

#### Step 5.2: Security Recommendations

**High Priority:**
- Disable unnecessary services (FTP if not required)
- Enable TLS/SSL for all web servers
- Configure firewall rules to restrict access
- Change default passwords on discovered services

**Medium Priority:**
- Implement strong authentication mechanisms
- Enable logging and monitoring
- Apply security patches promptly

**Low Priority:**
- Document network topology
- Conduct regular vulnerability assessments
- Train users on phishing awareness

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Network architecture diagram | Shows lab topology | ☐ |
| Nmap scan results | Full port scan output | ☐ |
| Discovered hosts list | From ping sweep | ☐ |
| Open ports and services | Detailed service enumeration | ☐ |
| Security observations | Findings summary | ☐ |
| Remediation recommendations | Actionable security advice | ☐ |

---

## 🧠 Skills Demonstrated

- Network Reconnaissance
- TCP/IP Networking
- Port Scanning
- Service Enumeration
- Network Security Assessment

---

## 🔍 Additional Nmap Commands Reference

```bash
# Scan with timing template (fast)
nmap -T4 192.168.10.0/24

# Scan with OS detection
nmap -O 192.168.10.20

# Scan and filter output
nmap -sV -oX scan.xml 192.168.10.20

# Save results to file
nmap -sn -oN hosts.txt 192.168.10.0/24
```

---

## 📝 Lab Report Template

**Lab Name:** Network Reconnaissance and Service Discovery  
**Date:** [Insert Date]  
**Analyst:** Sagar Patel  

### Executive Summary
[Summarize key findings in 3-5 sentences]

### Methodology
[Briefly describe the scanning approach used]

### Findings
| Finding | Severity | Description |
|---------|----------|-------------|
| ... | High/Medium/Low/Critical | ... |

### Recommendations
1. [Priority 1 - Actionable step]
2. [Priority 2 - Actionable step]
3. [Priority 3 - Actionable step]

---

## ✅ Completion Checklist

- [ ] Identified lab subnet and network range
- [ ] Verified Nmap installation
- [ ] Performed ping sweep on target subnet
- [ ] Scanned at least one target for open ports
- [ ] Documented all discovered services
- [ ] Assessed security risks of each service
- [ ] Provided actionable recommendations

---

## 📚 References

- [Nmap Official Documentation](https://nmap.org/book/)
- [MITRE ATT&CK - Network Discovery](https://attack.mitre.org/techniques/T1597)
- [CIS Controls v8.1 - 4.2 Network Infrastructure Management]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and findings table]`
