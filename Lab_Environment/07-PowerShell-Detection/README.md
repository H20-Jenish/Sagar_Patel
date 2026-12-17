# 🟣 LAB 07: Suspicious PowerShell Activity Detection

**Difficulty:** Intermediate  
**Environment:** Windows Client → Sysmon → Wazuh  
**Category:** Endpoint Security and Threat Detection  

---

## 📖 Scenario

A SOC analyst receives an alert related to unusual PowerShell activity on a Windows workstation. The objective is to investigate the process execution and determine whether the activity requires further investigation.

---

## 🎯 Objectives

- Enable PowerShell security logging
- Configure Sysmon monitoring
- Analyze process execution
- Investigate PowerShell activity
- Correlate endpoint security events

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Windows PowerShell | Scripting and automation |
| Sysmon | System monitoring and event logging |
| Wazuh | SIEM and log management |
| Windows Event Viewer | Local event analysis |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Enable PowerShell Security Logging

#### Step 1.1: Open PowerShell as Administrator

Right-click on PowerShell → **Run as Administrator**.

**Image Placeholder:** `[IMAGE: Screenshot of PowerShell opened as Admin]`

---

#### Step 1.2: Enable PowerShell Script Block Logging

Create a registry key to enable logging of all script blocks executed by PowerShell:

```powershell
# Create the registry path and set the value
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\PowerShell\ScriptBlock" `
    -Name "LogEnabled" `
    -Value 1 `
    -PropertyType DWORD `
    -Force
```

**Image Placeholder:** `[IMAGE: PowerShell output showing registry key created]`

---

#### Step 1.3: Verify Logging is Enabled

Check the registry value to confirm:

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\PowerShell\ScriptBlock" -Name "LogEnabled"
```

Should return `LogEnabled : 1`

**Image Placeholder:** `[IMAGE: PowerShell output confirming LogEnabled = 1]`

---

#### Step 1.4: Enable Script Block Message Logging (Optional)

This logs the full script content for each execution:

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\PowerShell\ScriptBlock" `
    -Name "LogMessageEnabled" `
    -Value 1 `
    -PropertyType DWORD `
    -Force
```

**Image Placeholder:** `[IMAGE: PowerShell output showing message logging enabled]`

---

### Phase 2: Configure Sysmon Process Monitoring

#### Step 2.1: Download and Install Sysmon

Download the latest version from Microsoft Sysinternals:
https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

**Image Placeholder:** `[IMAGE: Screenshot of Sysmon download page]`

---

#### Step 2.2: Configure Sysmon for Process Creation Monitoring

Create a configuration file (`Sysmon.xml`) with the following settings:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Configuration>
 <Monitor id="1" channel="ProcessCreation">
 <ChannelLevel>2</ChannelLevel> <!-- Detailed process creation -->
 <EventFilter level="2">
 <SearchFolder>.*</SearchFolder>
 </EventFilter>
 <OmitLogonInfo>true</OmitLogonInfo>
 <OmitParentId>false</OmitParentId>
 <OmitCommandLine>false</OmitCommandLine>
 <OmitImagePath>false</OmitImagePath>
 <OmitProcessId>false</OmitProcessId>
 </Channel>
</Monitor>
</Configuration>
```

**Image Placeholder:** `[IMAGE: Screenshot of Sysmon configuration file]`

---

#### Step 2.3: Start Sysmon Service

```powershell
Start-Service Sysmon
sc query Sysmon | findstr "STATE"
```

**Image Placeholder:** `[IMAGE: PowerShell output showing Sysmon service started]`

---

#### Step 2.4: Verify Sysmon is Running

Check the Sysmon event log in Event Viewer:

```
Event Viewer → Windows Logs → System
Filter by Source: "Microsoft-Windows-Sysmon/Operational"
```

**Image Placeholder:** `[IMAGE: Screenshot of Sysmon operational events]`

---

### Phase 3: Execute a Harmless PowerShell Test Command

#### Step 3.1: Run a Simple PowerShell Command

From the same machine, execute a simple command that will be logged by both PowerShell and Sysmon:

```powershell
Get-Process | Select-Object -First 5
```

**Image Placeholder:** `[IMAGE: Terminal output showing Get-Process]`

---

#### Step 3.2: Observe Logs in Event Viewer

After running the command, check for two types of events:

1. **Event ID 4104** (PowerShell Script Block Logging)
2. **Sysmon Event ID 1** (Process Creation)

**Image Placeholder:** `[IMAGE: Screenshot showing both Event IDs after test command]`

---

### Phase 4: Analyze PowerShell Event ID 4104

#### Step 4.1: Open Security Logs in Event Viewer

```
Event Viewer → Windows Logs → Security
Filter by Source: "Microsoft-Windows-PowerShell/Operational"
Filter by Event ID: 4104
```

**Image Placeholder:** `[IMAGE: Screenshot of PowerShell operational events filtered]`

---

#### Step 4.2: Review Script Block Execution Details

Each event contains:
- **Process Name**: The PowerShell process (e.g., powershell.exe)
- **CommandLine**: Full command line used to invoke the script block
- **Parent Process Name**: Parent process that spawned PowerShell
- **User Name**: Account under which it ran
- **Script Block ID**: Unique identifier for this execution

**Image Placeholder:** `[IMAGE: Screenshot showing Event ID 4104 details]`

---

#### Step 4.3: Identify Suspicious Patterns

Look for:
- Commands with encoded strings (`[System.Management.Automation.PSCommandAbortionException]`)
- Commands that download and execute remote content
- Commands using `Invoke-WebRequest`, `New-Object System.Net.WebClient`
- Commands with unusual encoding (Base64, URL encoding)

**Image Placeholder:** `[IMAGE: Screenshot highlighting suspicious PowerShell commands]`

---

### Phase 5: Analyze Sysmon Event ID 1 (Process Creation)

#### Step 5.1: Open Windows Logs → System

Filter by Source: `Microsoft-Windows-Sysmon/Operational` and Event ID: `1`

**Image Placeholder:** `[IMAGE: Screenshot of Sysmon process creation events]`

---

#### Step 5.2: Review Process Creation Details

Each event contains:
- **Process Name**: Executable name (e.g., powershell.exe, msiexec.exe)
- **CommandLine**: Full command line arguments
- **Parent Process Name**: Parent that spawned it
- **Image Path**: Full path to the executable
- **Process ID**: Unique process identifier

**Image Placeholder:** `[IMAGE: Screenshot showing Sysmon Event ID 1 details]`

---

#### Step 5.3: Correlate with PowerShell Activity

Compare Sysmon events for `powershell.exe` with the corresponding Event ID 4104 entries to understand the full execution chain.

**Image Placeholder:** `[IMAGE: Screenshot showing correlation between Sysmon and PowerShell logs]`

---

### Phase 6: Verify Log Collection in Wazuh

#### Step 6.1: Check Wazuh Dashboard

Log into the Wazuh dashboard → **Logs → Windows Logs**.

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh dashboard showing Security logs]`

---

#### Step 6.2: Filter for PowerShell Events in Wazuh

Use the query builder to search for:
- `event_id == 4104` (PowerShell Script Block)
- `source == "Microsoft-Windows-PowerShell/Operational"`

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh query showing PowerShell events]`

---

#### Step 6.3: Review Sysmon Events in Wazuh

Search for Sysmon process creation events to verify they are being ingested and parsed correctly.

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh alerts from Sysmon]`

---

### Phase 7: Document Investigation Findings

#### Step 7.1: Create Incident Report

| Field | Value |
|-------|-------|
| **Incident ID** | [Auto-generated or manual] |
| **Date/Time** | [Timestamp of detection] |
| **Affected System** | [Workstation name/IP] |
| **Detection Method** | Wazuh SIEM alert / Event Viewer |
| **Event IDs** | 4104, Sysmon 1 |

**Image Placeholder:** `[IMAGE: Incident report template filled out]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| PowerShell logging configuration | Registry settings screenshot | ☐ |
| Sysmon event logs | Process creation events | ☐ |
| Wazuh monitoring results | SIEM detection evidence | ☐ |
| Process execution analysis | Correlation findings | ☐ |
| Investigation findings | Timeline and patterns | ☐ |

---

## 🧠 Skills Demonstrated

- Endpoint Monitoring
- PowerShell Security
- Process Analysis
- Threat Detection
- Security Log Correlation

---

## 🔍 Additional Event ID References

### Windows Event IDs Related to PowerShell:

| Event ID | Source | Description |
|----------|--------|-------------|
| 4103 | Microsoft-Windows-PowerShell/Operational | Script Block Message Logging enabled |
| 4104 | Microsoft-Windows-PowerShell/Operational | A script block was executed |
| 4105 | Microsoft-Windows-PowerShell/Operational | A command was invoked |

### Sysmon Event IDs:

| Event ID | Channel | Description |
|----------|---------|-------------|
| 1 | ProcessCreation | A process has been created |
| 2 | ProcessCreateParentProcess | A process has been created by another process |
| 3 | ProcessCreateThread | A thread was created in a process |

---

## ✅ Completion Checklist

- [ ] Enabled PowerShell Script Block Logging via registry
- [ ] Verified LogEnabled = 1 in registry
- [ ] Downloaded and installed Sysmon
- [ ] Configured Sysmon for detailed process creation monitoring
- [ ] Started Sysmon service
- [ ] Executed a harmless test command
- [ ] Reviewed Event ID 4104 in Windows Security logs
- [ ] Reviewed Sysmon Event ID 1 in System logs
- [ ] Verified log collection in Wazuh SIEM
- [ ] Documented investigation findings

---

## 📚 References

- [Sysmon Official Documentation](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [PowerShell Script Block Logging - Microsoft Docs](https://learn.microsoft.com/en-us/windows/win32/security/eventid-4104)
- [Wazuh PowerShell Detection Rules](https://documentation.wazuh.com/current/user-manual/parsing/log-parsers/windows.html#power-shell-script-block-detection)

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and investigation timeline]`
