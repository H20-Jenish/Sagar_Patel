# 🔵 LAB 02: Windows Failed Login Detection

**Difficulty:** Beginner  
**Environment:** Windows Server → Wazuh SIEM  
**Category:** SOC and Threat Detection  

---

## 📖 Scenario

A user account experiences multiple failed login attempts. As a SOC analyst, your responsibility is to identify suspicious authentication activity and investigate the security events.

---

## 🎯 Objectives

- Understand Windows authentication logging
- Identify failed login events
- Monitor authentication activity
- Investigate suspicious login attempts
- Analyze SIEM alerts

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Windows Server | Domain Controller / Target system |
| Windows Event Viewer | Local security event analysis |
| Wazuh SIEM | Centralized log management and alerting |
| Windows Security Logs | Authentication and audit logs |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Enable Security Auditing

#### Step 1.1: Open Local Security Policy

**Action:** Navigate to the security policy configuration.

```
Local Security Policy → Computer Configuration → Windows Settings → Security Options
```

**Image Placeholder:** `[IMAGE: Screenshot of Local Security Policy navigation path]`

---

#### Step 1.2: Enable Audit Log Generation

Set the following policies to **Generate**:

| Policy Name | Setting |
|-------------|---------|
| Account Logon: Generate an event when a user logs on interactively | Generate |
| Account Logon: Generate an event when a user logs on via network | Generate |
| Account Logon: Generate an event when a user logs on via remote interactive services | Generate |
| Account Logon: Generate an event when a user logs off | Generate |

**Image Placeholder:** `[IMAGE: Screenshot showing Audit Policy settings configured to "Generate"]`

---

#### Step 1.3: Enable Security Event Logging

Ensure the **Security** log is enabled in Event Viewer:

```
Event Viewer → Windows Logs → Security
```

If not enabled, right-click on "Windows Logs" → Properties → check "Security" under Log Types.

**Image Placeholder:** `[IMAGE: Screenshot of Event Viewer showing Security log properties]`

---

### Phase 2: Create Test Account and Generate Failed Logins

#### Step 2.1: Create a Dedicated Test Account

```powershell
New-LocalUser -Name "TestFailedLogin" -Password (ConvertTo-SecureString "P@ssw0rd!2024" -AsPlainText $true -Force)
```

**Image Placeholder:** `[IMAGE: PowerShell output showing test account created]`

---

#### Step 2.2: Generate Controlled Failed Login Attempts

From a different workstation (or using the same machine), attempt to log in with incorrect credentials:

```powershell
# Using WinRM or RDP from another system
$creds = New-Object System.Management.Automation.PSCredential("TestFailedLogin", (ConvertTo-SecureString "WrongPassword123" -AsPlainText $true -Force))
Invoke-WinRM -Credential $creds -Command "echo test"
```

Or manually:
1. Open RDP to the Windows Server
2. Enter username `TestFailedLogin` and wrong password
3. Repeat 5-10 times to trigger Event ID 4625

**Image Placeholder:** `[IMAGE: Screenshot of failed login attempt in RDP]`

---

### Phase 3: Analyze Windows Event Viewer

#### Step 3.1: Open Security Logs

```
Event Viewer → Windows Logs → Security
```

#### Step 3.2: Filter for Event ID 4625 (Failed Logon)

**Image Placeholder:** `[IMAGE: Screenshot of Event Viewer with filter "Event ID=4625"]`

---

#### Step 3.3: Review Failed Login Events

Key fields to examine in each event:
- **Event ID**: Should be `4625` (Failed Logon)
- **Source**: `Microsoft-Windows-Security-Auditing`
- **Level**: Warning
- **User Name**: The account that failed login
- **Account Domain**: The domain the account belongs to
- **Logon Type**: 
 - 10 = Interactive logon (user at console)
 - 2 = Network logon (remote access)
 - 3 = Batch logon (scheduled task)
 - 7 = Network interactive logon (RDP, etc.)
- **Target Account Name**: The account being accessed
- **Logon Time**: Timestamp of the failed attempt

**Image Placeholder:** `[IMAGE: Screenshot showing Event ID 4625 details]`

---

#### Step 3.4: Identify Suspicious Patterns

Look for:
- Multiple failed logins from same source IP within short time window
- Failed logins against common passwords (admin, password123)
- Logins during unusual hours
- Logins from unexpected geographic locations

**Image Placeholder:** `[IMAGE: Screenshot showing multiple failed login events in Event Viewer]`

---

### Phase 4: Verify Wazuh SIEM Collection

#### Step 4.1: Check Wazuh Dashboard

Log into the Wazuh dashboard and navigate to **Logs → Windows Logs**.

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh dashboard showing Security logs]`

---

#### Step 4.2: Filter for Failed Logins in Wazuh

In Wazuh query builder, use:
```
event_id == 4625 AND level == "warning"
```

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh query showing failed login filter]`

---

#### Step 4.3: Review Wazuh Alerts

Wazuh should generate alerts for each failed login attempt based on configured rules. Look for:
- **Alert ID**: Unique identifier
- **Message**: Description of the alert
- **Severity**: Critical/High/Medium/Low
- **Source IP**: Originating IP address
- **Target Account**: Account being accessed

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh alerts showing failed login events]`

---

### Phase 5: Investigation and Documentation

#### Step 5.1: Correlate Events Across Systems

If the Windows Server is part of a domain, check:
- Domain Controller security logs (Event ID 4625)
- Wazuh centralized alerts
- Network flow data (if available)

**Image Placeholder:** `[IMAGE: Screenshot showing correlation across multiple systems]`

---

#### Step 5.2: Document Findings

Create an investigation report with:
- Timeline of failed login attempts
- Source IP addresses involved
- Target accounts affected
- Time window of activity
- Potential attacker profile (based on patterns)

**Image Placeholder:** `[IMAGE: Investigation findings table]`

---

## 📊 Important Windows Event IDs

| Event ID | Description | Severity |
|----------|-------------|----------|
| 4624 | Successful Logon | Informational |
| 4625 | Failed Logon | Warning |
| 4740 | User Account Locked Out | Warning |
| 4720 | User Account Created | Informational |
| 4726 | User Account Deleted | Informational |

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Windows Event Viewer screenshots | Failed login events | ☐ |
| Wazuh security alerts | SIEM detection results | ☐ |
| Authentication event analysis | Correlation findings | ☐ |
| Investigation findings | Timeline and patterns | ☐ |
| Security recommendations | Mitigation steps | ☐ |

---

## 🧠 Skills Demonstrated

- SIEM Monitoring
- Windows Security Logs
- Authentication Analysis
- Threat Detection
- Security Incident Investigation

---

## 🔍 Additional Event Viewer Filters

```powershell
# Get all failed logons from last hour
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Security-Auditing'; Id=4625} -MaxEvents 100 | Format-Table TimeCreated, Message

# Filter by specific user
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Security-Auditing'; Id=4625; Message='TestFailedLogin'}

# Get unique source IPs from failed logons
(Get-WinEvent -LogName 'Microsoft-Windows-Security-Auditing' | Where-Object { $_.Id -eq 4625 }).Message | ForEach-Object { [regex]::Matches($_, '\s+SourceIPAddress\s+(\d+\.\d+\.\d+\.\d+)').Groups[1].Value } | Select-Object -Unique
```

---

## ✅ Completion Checklist

- [ ] Enabled security auditing on Windows Server
- [ ] Configured Audit Policy to generate events
- [ ] Created test account for controlled testing
- [ ] Generated failed login attempts (5+ attempts)
- [ ] Opened Event Viewer and filtered by Event ID 4625
- [ ] Identified suspicious patterns in failed logins
- [ ] Verified Wazuh SIEM is collecting logs
- [ ] Reviewed Wazuh alerts for failed logins
- [ ] Documented all findings

---

## 📚 References

- [Microsoft: Understanding Windows Security Event IDs](https://learn.microsoft.com/en-us/windows/win32/security/eventids)
- [Wazuh Failed Login Detection Rules](https://documentation.wazuh.com/current/user-manual/parsing/log-parsers/windows.html#failed-login-detection)
- [MITRE ATT&CK - Credential Access: Brute Force](https://attack.mitre.org/techniques/T1596.002)

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and investigation timeline]`
