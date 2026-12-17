# 🟠 LAB 12: Simulated Security Incident Investigation

**Difficulty:** Intermediate  
**Environment:** Kali Linux → Windows Client → Wazuh  
**Category:** SOC and Incident Response  

---

## 📖 Scenario

A security monitoring system reports suspicious authentication activity originating from a workstation. As a SOC analyst, you are responsible for investigating the incident, identifying affected systems, and documenting the findings.

---

## 🎯 Objectives

- Investigate security alerts
- Analyze Windows authentication logs
- Correlate multiple security events
- Identify affected accounts
- Create an incident timeline
- Recommend containment actions
- Prepare an incident investigation report

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Wazuh SIEM | Centralized log management and alerting |
| Windows Event Viewer | Local security event analysis |
| Wireshark | Network traffic analysis |
| Windows Server | Domain Controller / Target system |
| Kali Linux | Assessment platform |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Generate Controlled Failed Authentication Attempts

#### Step 1.1: Create a Test Account on the Target Workstation

On the Windows workstation that will be used to simulate an attacker:

```powershell
New-LocalUser -Name "TestIncidentUser" -Password (ConvertTo-SecureString "P@ssw0rd!2024" -AsPlainText $true -Force)
```

**Image Placeholder:** `[IMAGE: PowerShell output showing test account created]`

---

#### Step 1.2: Generate Multiple Failed Login Attempts

From a different machine (or using WinRM), attempt to log in with incorrect credentials against the target workstation's domain controller or local AD:

```powershell
# Using WinRM from another system
$creds = New-Object System.Management.Automation.PSCredential("TestIncidentUser", (ConvertTo-SecureString "WrongPassword123" -AsPlainText $true -Force))
Invoke-WinRM -Credential $creds -Command "echo test"
```

Repeat 5-10 times to generate multiple failed login events.

**Image Placeholder:** `[IMAGE: Terminal showing repeated failed login attempts]`

---

### Phase 2: Review Wazuh Security Alerts

#### Step 2.1: Log into Wazuh Dashboard

Navigate to the **Alerts** section and filter for authentication-related alerts.

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh dashboard showing alerts]`

---

#### Step 2.2: Filter for Failed Login Events in Wazuh

Use the query builder with filters:
- `message LIKE "%Failed password%"` or similar
- `level == "warning"` 
- `source == "*Windows*"`

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh query showing failed login filter]`

---

#### Step 2.3: Review Each Alert in Detail

For each alert, examine:
- **Alert ID**: Unique identifier for the incident
- **Message**: Description of the suspicious activity
- **Severity**: Critical/High/Medium/Low
- **Source IP address**: Which machine initiated the attack
- **Target Account**: The account being accessed
- **Timestamp**: When the event occurred

**Image Placeholder:** `[IMAGE: Screenshot showing Wazuh alert details]`

---

#### Step 2.4: Identify Affected User Accounts

From the alerts, compile a list of all unique user accounts that were targeted by failed login attempts.

| Account | Number of Failed Attempts | Time Window |
|---------|--------------------------|-------------|
| TestIncidentUser | X | [Start] to [End] |
| ... | ... | ... |

**Image Placeholder:** `[IMAGE: Table of affected accounts from Wazuh alerts]`

---

### Phase 3: Correlate Windows Security Events

#### Step 3.1: Open Event Viewer on Target Workstation

```
Event Viewer → Windows Logs → Security
```

**Image Placeholder:** `[IMAGE: Screenshot of Event Viewer with Security log selected]`

---

#### Step 3.2: Filter for Failed Logon Events (Event ID 4625)

Apply filter: `Event ID = 4625`

**Image Placeholder:** `[IMAGE: Screenshot showing Event ID 4625 filtered results]`

---

#### Step 3.3: Review Each Failed Login Event

Key fields to examine:
- **Event ID**: Should be `4625` (Failed Logon)
- **Source**: `Microsoft-Windows-Security-Auditing`
- **Level**: Warning
- **User Name**: The account that failed login
- **Account Domain**: The domain the account belongs to
- **Logon Type**: 
 - 10 = Interactive logon (user at console)
 - 2 = Network logon (remote access)
 - 7 = Network interactive logon (RDP, WinRM)
- **Target Account Name**: The account being accessed
- **Source Workstation**: The machine that attempted the login

**Image Placeholder:** `[IMAGE: Screenshot showing Event ID 4625 details]`

---

#### Step 3.4: Correlate with Wazuh Alerts

Compare the timestamps and source IPs from Windows logs with those in Wazuh alerts to verify SIEM is correctly ingesting local events.

**Image Placeholder:** `[IMAGE: Screenshot showing correlation between Event Viewer and Wazuh]`

---

### Phase 4: Review Relevant Network Traffic

#### Step 4.1: Start Wireshark on the Target Workstation

```bash
wireshark
```

**Image Placeholder:** `[IMAGE: Terminal output starting Wireshark]`

---

#### Step 4.2: Capture Network Traffic During Attack Window

Start capture and allow the failed login attempts to occur (or replay them).

**Image Placeholder:** `[IMAGE: Screenshot of Wireshark with capture started]`

---

#### Step 4.3: Filter for SSH/TCP Traffic

Apply filter: `tcp.port == 22` or `ssh`

This will show all SSH-related packets during the attack window.

**Image Placeholder:** `[IMAGE: Screenshot of Wireshark showing SSH traffic]`

---

#### Step 4.4: Analyze TCP Handshakes and Failed Connections

Look for:
- **SYN packets**: Initial connection attempt
- **RST packets**: Connection reset (server rejected the login)
- **TCP flags**: SYN, ACK, RST patterns indicating failed authentication

**Image Placeholder:** `[IMAGE: Screenshot showing failed SSH TCP handshake]`

---

#### Step 4.5: Identify Source and Destination IPs

From the Wireshark capture, note:
- **Source IP**: The attacking machine
- **Destination IP**: The target workstation
- **Source Port**: Random ephemeral port on attacker
- **Destination Port**: 22 (SSH) or other service port

**Image Placeholder:** `[IMAGE: Screenshot showing source/destination IPs in Wireshark]`

---

### Phase 5: Identify the Originating Workstation

#### Step 5.1: Cross-Reference Source IP with Network Infrastructure

From the failed login events and network capture, identify the source IP address of the attacker.

Then map this IP to a physical or virtual machine in your lab environment.

**Image Placeholder:** `[IMAGE: Screenshot showing source IP mapped to workstation]`

---

#### Step 5.2: Verify Workstation Identity

Check if the originating workstation is:
- A legitimate user's machine (e.g., employee forgot password)
- A compromised system (e.g., malware on another PC)
- An attacker's machine in your lab

**Image Placeholder:** `[IMAGE: Screenshot showing workstation identification]`

---

### Phase 6: Create an Incident Timeline

#### Step 6.1: Compile All Timestamped Events

Create a chronological timeline of all relevant events:

| Time | Event | Evidence Source |
|------|-------|-----------------|
| [Start] | First failed login attempt detected | Wazuh Alert #XXX |
| [Start+2s] | Second failed login (same account) | Windows Event ID 4625 |
| [Start+5s] | Third failed login, account locked out | Event ID 4740 |
| [Start+10s] | Wazuh alert generated for brute force | SIEM Alert #YYY |

**Image Placeholder:** `[IMAGE: Incident timeline table]`

---

#### Step 6.2: Document the Attack Chain

Based on your investigation, describe what happened:
1. Attacker (or compromised system) initiated SSH connection
2. Multiple failed authentication attempts with incorrect password
3. Windows account lockout triggered after threshold exceeded
4. Wazuh SIEM detected and alerted on brute force activity

**Image Placeholder:** `[IMAGE: Attack chain diagram]`

---

### Phase 7: Recommend Containment Actions

#### Step 7.1: Immediate Containment (If Active Threat)

| Action | Description |
|--------|-------------|
| Block source IP at firewall | Prevent further attempts |
| Disable affected account temporarily | Stop access until resolved |
| Isolate compromised workstation | If the attacker's machine is identified |

**Image Placeholder:** `[IMAGE: Containment actions table]`

---

#### Step 7.2: Short-Term Remediation

| Action | Description |
|--------|-------------|
| Reset password for affected account | Force new credentials |
| Review and update firewall rules | Block source IP permanently |
| Investigate originating workstation | Check for malware or misconfiguration |

**Image Placeholder:** `[IMAGE: Remediation actions table]`

---

#### Step 7.3: Long-Term Prevention

| Action | Description |
|--------|-------------|
| Enable MFA on all accounts | Prevent brute force even with wrong password |
| Configure account lockout policy | Reduce time window for attackers |
| Implement rate limiting at application level | Slow down automated attacks |
| Regular security awareness training | Reduce human error |

**Image Placeholder:** `[IMAGE: Prevention measures table]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Wazuh security alerts | SIEM detection evidence | ☐ |
| Windows security logs | Event ID 4625, 4740 evidence | ☐ |
| Network traffic analysis | Wireshark capture and filters | ☐ |
| Incident timeline | Chronological event log | ☐ |
| Investigation findings | Root cause analysis | ☐ |
| Recommended corrective actions | Containment, remediation, prevention | ☐ |

---

## 🧠 Skills Demonstrated

- SOC Investigation
- Security Event Correlation
- Incident Response
- Threat Detection
- Security Reporting

---

## 🔍 Additional Event ID References for Incident Investigation

### Windows Security Event IDs:

| Event ID | Source | Description | Relevance to This Lab |
|----------|--------|-------------|----------------------|
| 4625 | Microsoft-Windows-Security-Auditing | Failed Logon | Primary evidence of attack |
| 4740 | Microsoft-Windows-Security-Auditing | Account Locked Out | Indicates multiple failed attempts |
| 4672 | Microsoft-Windows-Security-Auditing | User Account Created | May indicate attacker account creation |
| 4697 | Microsoft-Windows-Security-Auditing | User Account Deleted | May indicate attacker cleanup |

### Sysmon Event IDs (if enabled):

| Event ID | Channel | Description | Relevance |
|----------|---------|-------------|-----------|
| 1 | ProcessCreation | A process has been created | Identify what the attacker ran |
| 2 | ProcessCreateParentProcess | Parent process info | Understand execution chain |
| 3 | ProcessCreateThread | Thread creation | See if attacker spawned threads |

---

## ✅ Completion Checklist

- [ ] Generated controlled failed authentication attempts (5+ times)
- [ ] Reviewed Wazuh security alerts for brute force activity
- [ ] Identified affected user accounts from alerts
- [ ] Opened Event Viewer and filtered by Event ID 4625
- [ ] Correlated Windows logs with Wazuh SIEM data
- [ ] Started Wireshark capture on target workstation
- [ ] Filtered and analyzed network traffic (SSH/TCP)
- [ ] Identified source IP of the attacking machine
- [ ] Verified originating workstation identity
- [ ] Created incident timeline with all events
- [ ] Recommended containment actions
- [ ] Documented remediation steps
- [ ] Prepared final incident report

---

## 📝 Incident Report Template

**Incident ID:** [Auto-generated or manual]  
**Date/Time of Detection:** [Timestamp]  
**Analyst:** Sagar Patel  

### Executive Summary
[Brief 3-5 sentence summary of the incident, what happened, and impact]

### Incident Timeline
| Time | Event | Evidence |
|------|-------|----------|
| ... | ... | ... |

### Investigation Findings
[Detailed analysis of what was discovered, root cause]

### Affected Systems and Accounts
[List all systems and accounts impacted]

### Containment Actions Taken
[Immediate steps to stop the attack]

### Remediation Steps
[Long-term fixes implemented]

### Recommendations for Prevention
[Future actions to prevent recurrence]

---

## 📚 References

- [NIST SP 800-61 Rev. 2 - Computer Security Incident Handling Guide](https://www.nist.gov/publications/computer-security-incident-handling-guide)
- [MITRE ATT&CK - Credential Access: Brute Force: T1596.002]
- [Wazuh Incident Response Documentation](https://documentation.wazuh.com/current/user-manual/incident-response.html)

---

**Image Placeholder:** `[IMAGE: Complete incident report with all evidence, timeline, and recommendations]`
