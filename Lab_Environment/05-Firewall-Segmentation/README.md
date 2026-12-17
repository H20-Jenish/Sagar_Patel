# 🔴 LAB 05: Firewall Rule Testing and Network Segmentation

**Difficulty:** Beginner  
**Environment:** pfSense → Internal Network → DMZ  
**Category:** Network Security  

---

## 📖 Scenario

An organization wants to restrict communication between its internal network and DMZ. Your responsibility is to implement firewall rules and verify network segmentation.

---

## 🎯 Objectives

- Understand firewall rules
- Configure network access controls
- Restrict unnecessary communication
- Validate network segmentation
- Analyze firewall logs

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| pfSense | Enterprise firewall appliance |
| Nmap | Network scanning and testing |
| Kali Linux | Assessment platform |
| Windows/Linux Virtual Machines | Test systems |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Understand pfSense Firewall Architecture

#### Step 1.1: Review pfSense Interface Setup

**Image Placeholder:** `[IMAGE: Screenshot of pfSense dashboard showing interfaces]`

In the **Interfaces** tab, note:
- **LAN**: Internal network (e.g., 192.168.10.x)
- **DMZ**: Demilitarized zone (e.g., 192.168.20.x)
- **WAN**: External internet connection

**Image Placeholder:** `[IMAGE: Screenshot of pfSense interface IP configuration]`

---

#### Step 1.2: Understand Firewall Zones

pfSense uses zones to group interfaces and apply consistent rules:
- **LAN Zone**: Internal trusted network
- **DMZ Zone**: Semi-trusted public-facing servers
- **WAN Zone**: External internet

**Image Placeholder:** `[IMAGE: Screenshot of pfSense firewall zones]`

---

### Phase 2: Review Existing Firewall Rules

#### Step 2.1: Open Firewall Rule Editor

Navigate to **Firewall → Rules → LAN**, then click the **Edit** button on each rule.

**Image Placeholder:** `[IMAGE: Screenshot of pfSense LAN firewall rules]`

---

#### Step 2.2: Document Current Rules

Create a table of existing rules:

| Rule Name | Source Zone | Destination Zone | Source IP | Dest IP | Port Range | Action |
|-----------|-------------|------------------|-----------|---------|------------|--------|
| LAN to DMZ Web | LAN | DMZ | Any | 192.168.20.x | 443 | Pass |

**Image Placeholder:** `[IMAGE: Table of current firewall rules]`

---

### Phase 3: Configure Network Access Controls

#### Step 3.1: Restrict Internal to DMZ Communication

Create a new rule on the **LAN** interface:

| Field | Value |
|-------|-------|
| **Name** | LAN to DMZ - Web Only |
| **Source Zone** | LAN |
| **Destination Zone** | DMZ |
| **Source Address** | Any (or specific subnet) |
| **Destination Address** | 192.168.20.x/24 |
| **Service** | HTTPS (443), HTTP (80) |

**Image Placeholder:** `[IMAGE: Screenshot of new firewall rule creation form]`

---

#### Step 3.2: Block DMZ to Internal Communication

Create a rule on the **DMZ** interface:

| Field | Value |
|-------|-------|
| **Name** | DMZ to LAN - Block All |
| **Source Zone** | DMZ |
| **Destination Zone** | LAN |
| **Source Address** | Any |
| **Destination Address** | 192.168.10.x/24 |
| **Service** | All (Any) |
| **Action** | Block |

**Image Placeholder:** `[IMAGE: Screenshot of DMZ to LAN block rule]`

---

#### Step 3.3: Allow Admin Workstation RDP Access

Create a specific rule for admin access:

| Field | Value |
|-------|-------|
| **Name** | Admin RDP Access |
| **Source Zone** | LAN |
| **Destination Zone** | DMZ |
| **Source Address** | 192.168.10.5 (admin workstation) |
| **Destination Address** | 192.168.20.x/24 |
| **Service** | RDP (3389) |

**Image Placeholder:** `[IMAGE: Screenshot of admin-specific firewall rule]`

---

#### Step 3.4: Block Attacker Network from Domain Controller

Create a block rule on the appropriate interface:

| Field | Value |
|-------|-------|
| **Name** | Block Attacker Network |
| **Source Zone** | WAN (or specific zone) |
| **Destination Zone** | LAN |
| **Source Address** | 10.0.0.x/24 (attacker network) |
| **Destination Address** | Domain Controller IP |
| **Service** | RDP (3389), SMB (445) |

**Image Placeholder:** `[IMAGE: Screenshot of attacker network block rule]`

---

### Phase 4: Test Connectivity Before and After Changes

#### Step 4.1: Test Internal to DMZ Web Access

From a Windows client on the internal network, try accessing the DMZ web server:

```bash
# From internal machine (should work after configuration)
curl -I https://dmz-web-server.internal
```

**Image Placeholder:** `[IMAGE: Terminal showing successful HTTPS access]`

---

#### Step 4.2: Test DMZ to Internal Access (Should Fail)

From the DMZ server, try accessing an internal resource:

```bash
# From DMZ machine (should fail after configuration)
curl -I http://internal-server.internal
```

**Image Placeholder:** `[IMAGE: Terminal showing connection refused]`

---

#### Step 4.3: Test RDP Access from Admin Workstation

From the admin workstation, try to connect via RDP to the DMZ server. This should succeed with the specific rule in place.

**Image Placeholder:** `[IMAGE: Screenshot of successful RDP login attempt]`

---

### Phase 5: Review Firewall Logs

#### Step 5.1: Check LAN Interface Logs

Navigate to **Diagnostics → System Log → LAN**. Look for:
- **Pass** entries - Allowed connections
- **Block** entries - Denied connections

**Image Placeholder:** `[IMAGE: Screenshot of pfSense system log]`

---

#### Step 5.2: Analyze Blocked Traffic

Filter the logs by source IP or destination to identify patterns in blocked traffic.

**Image Placeholder:** `[IMAGE: Screenshot showing blocked connection attempts]`

---

### Phase 6: Validate Network Segmentation

#### Step 6.1: Verify Segmentation with Nmap

From a machine on one segment, try to discover hosts on another segment:

```bash
# From internal network, should NOT see DMZ hosts after configuration
nmap -sn 192.168.20.0/24
```

**Image Placeholder:** `[IMAGE: Nmap output showing no hosts found (segmentation verified)]`

---

#### Step 6.2: Document Segmentation Results

Create a validation table:

| Test | Expected Result | Actual Result | Pass/Fail |
|------|-----------------|---------------|-----------|
| Internal → DMZ Web | Should succeed | ... | ☐ |
| DMZ → Internal HTTP | Should fail | ... | ☐ |
| Admin RDP to DMZ | Should succeed | ... | ☐ |
| Attacker Network → DC | Should fail | ... | ☐ |

**Image Placeholder:** `[IMAGE: Segmentation validation table]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Network architecture diagram | Shows firewall zones and interfaces | ☐ |
| Firewall rule screenshots | All configured rules | ☐ |
| Connectivity tests | Before-and-after results | ☐ |
| Firewall logs | Pass/Block entries | ☐ |
| Segmentation validation | Nmap test results | ☐ |

---

## 🧠 Skills Demonstrated

- Firewall Management
- Network Segmentation
- Access Control
- Network Security Architecture
- Security Policy Validation

---

## 🔍 Additional pfSense Commands and Tips

```bash
# Check firewall status
curl -s http://pfSense_IP/status | jq '.firewall'

# View interface statistics
curl -s http://pfSense_IP/interfaces | jq '.interfaces[]'

# Enable/Disable a rule
curl -X POST http://pfSense_IP/cgi-bin/diag_syslog.cgi?cmd=enable_rule&rule_id=X

# Clear firewall logs
curl -X POST http://pfSense_IP/cgi-bin/diag_syslog.cgi?cmd=clear_log
```

---

## ✅ Completion Checklist

- [ ] Reviewed existing firewall rules on LAN and DMZ interfaces
- [ ] Configured LAN → DMZ web access rule (HTTPS, HTTP)
- [ ] Created DMZ → LAN block-all rule
- [ ] Added admin-specific RDP access rule
- [ ] Blocked attacker network from domain controller
- [ ] Tested connectivity before and after changes
- [ ] Reviewed firewall logs for pass/block entries
- [ ] Validated segmentation with Nmap

---

## 📚 References

- [pfSense Official Documentation](https://docs.pfsense.org/)
- [MITRE ATT&CK - Network Traffic: T1021]
- [CIS Controls v8.1 - 4.3 Firewall Management]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and segmentation validation results]`
