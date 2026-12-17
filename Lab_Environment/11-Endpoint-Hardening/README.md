# 🔵 LAB 11: Windows Endpoint Hardening and Validation

**Difficulty:** Intermediate  
**Environment:** Windows Client → Active Directory  
**Category:** Endpoint Security  

---

## 📖 Scenario

An organization wants to improve the security of its Windows workstations. Your responsibility is to review existing configurations and implement appropriate endpoint security controls.

---

## 🎯 Objectives

- Review Windows Defender settings
- Enable Windows Firewall
- Configure appropriate password policies
- Review local administrator memberships
- Disable unnecessary services
- Apply suitable security baseline settings
- Validate endpoint protection
- Document improvements

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Windows 10/11 | Target workstation |
| Microsoft Defender | Antivirus and endpoint protection |
| Windows Firewall | Network security control |
| Group Policy | Security policy enforcement |
| PowerShell | Configuration automation |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Review Initial Endpoint Security Configuration

#### Step 1.1: Check Microsoft Defender Antivirus Status

```powershell
Get-MpPreference
```

**Image Placeholder:** `[IMAGE: PowerShell output showing current Defender settings]`

---

#### Step 1.2: Document Current Settings

| Setting | Current Value | Recommended Value |
|---------|---------------|-------------------|
| Real-time scanning | Enabled/Disabled | Enabled |
| Cloud-delivered protection | Enabled/Disabled | Enabled |
| Antimalware scan schedule | Daily at X:XX | Daily at 3:00 AM |
| Exclusion paths | [List] | Only OS files, not user data |

**Image Placeholder:** `[IMAGE: Table of current Defender settings]`

---

#### Step 1.3: Check Windows Firewall Status

```powershell
Get-NetFirewallProfile
```

Should show all three profiles (Domain, Private, Public) as **Enabled**.

**Image Placeholder:** `[IMAGE: PowerShell output showing firewall profile status]`

---

### Phase 2: Configure Microsoft Defender

#### Step 2.1: Enable Real-Time Protection

Microsoft Defender is typically already enabled by default on Windows 10/11. Verify it's active.

```powershell
Get-MpPreference | Select-Object RealTimeScanProtection, CloudDeliveryProtection
```

**Image Placeholder:** `[IMAGE: PowerShell output confirming real-time protection]`

---

#### Step 2.2: Configure Antimalware Scan Schedule

Set the scan schedule via Group Policy or registry:

**Via Registry (Admin):**
```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows Defender" `
    -Name "AntimalwareScanSchedule" `
    -Value 1 `
    -PropertyType DWORD `
    -Force
```

Then set the scan time:
```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows Defender" `
    -Name "AntimalwareScheduledScanTime" `
    -Value (Get-Date).Hour*60 + (Get-Date).Minute `
    -PropertyType DWORD32 `
    -Force
```

**Image Placeholder:** `[IMAGE: PowerShell output showing registry settings]`

---

#### Step 2.3: Exclude Unnecessary Paths (Optional)

Only exclude system files, not user data or application folders:

```powershell
# Example exclusions (only if needed for performance)
Set-MpPreference -ExclusionPaths "C:\Windows\System32"
```

**Image Placeholder:** `[IMAGE: PowerShell output showing exclusion paths]`

---

### Phase 3: Enable Windows Firewall

#### Step 3.1: Verify All Profiles Are Enabled

```powershell
Get-NetFirewallProfile | Format-Table Name, Enabled
```

Should show all three profiles as **True**.

**Image Placeholder:** `[IMAGE: PowerShell output showing firewall enabled]`

---

#### Step 3.2: Check Firewall Rules for Common Services

```powershell
Get-NetFirewallRule -DisplayName "*Microsoft Defender*" | Select-Object DisplayName, Enabled, Direction
```

**Image Placeholder:** `[IMAGE: PowerShell output showing Defender firewall rules]`

---

### Phase 4: Configure Password Policies

#### Step 4.1: Review Current Password Policy via Group Policy

Open Group Policy Management Console and navigate to:
**Computer Configuration → Windows Settings → Security Settings → Account Policies → Password Policy**

**Image Placeholder:** `[IMAGE: Screenshot of password policy GPO]`

---

#### Step 4.2: Document Current Password Policy Settings

| Setting | Current Value | Recommended Minimum |
|---------|---------------|---------------------|
| Maximum password age | X days | 90 days (or less) |
| Minimum password age | Y days | 1 day |
| Password length min | Z characters | 12 characters |
| Password history | N passwords | 40 passwords |

**Image Placeholder:** `[IMAGE: Table of current vs recommended password policy]`

---

#### Step 4.3: Apply Stronger Password Policy via GPO (If Not Already Set)

Create or edit a Group Policy Object with the following settings:
- **Maximum password age**: 90 days
- **Minimum password age**: 1 day
- **Password length minimum**: 12 characters
- **Password history length**: 40 passwords
- **Enforce change password at logon**: Enabled

**Image Placeholder:** `[IMAGE: Screenshot of GPO password policy settings]`

---

### Phase 5: Review Local Administrator Memberships

#### Step 5.1: Check Current Admin Group Membership

```powershell
Get-CimInstance Win32_LocalGroupMember | Where-Object { $_.Sid -like "S-1-5-32-544*" } | Select-Object Name, Sid
```

**Image Placeholder:** `[IMAGE: PowerShell output showing Domain Admins members]`

---

#### Step 5.2: Check for Excessive Privileged Access

Look for:
- Users in both Domain Admins and local Administrators groups
- Service accounts with excessive permissions
- Guest account enabled (should be disabled)

**Image Placeholder:** `[IMAGE: Screenshot showing admin group memberships]`

---

#### Step 5.3: Review Local Administrator Group Members

```powershell
Get-CimInstance Win32_Group -Filter "Name='Administrators'" | Select-Object Name, MemberCount
```

**Image Placeholder:** `[IMAGE: PowerShell output showing Administrators group members]`

---

### Phase 6: Disable Unnecessary Services

#### Step 6.1: Identify Running Services

```powershell
Get-Service | Where-Object { $_.StartupType -eq 'Automatic' } | Select-Object Name, DisplayName, StartupType
```

**Image Placeholder:** `[IMAGE: PowerShell output showing all automatic services]`

---

#### Step 6.2: Document Unnecessary Services to Disable

| Service Name | Description | Action |
|--------------|-------------|--------|
| Bluetooth Support Service | Not needed on desktop | Stop and Delete |
| Print Spooler (if not printing) | Only if no printers | Stop and Delete |
| Windows Search | Optional, can be disabled temporarily | Set to Manual |

**Image Placeholder:** `[IMAGE: Table of unnecessary services]`

---

#### Step 6.3: Disable Services via PowerShell

```powershell
# Stop a service (requires admin)
Stop-Service -Name "BluetoothSupport"

# Delete the service (requires admin)
Remove-Item "HKLM:\SYSTEM\CurrentControlSet\Services\BluetoothSupport" -Recurse -Force
```

**Image Placeholder:** `[IMAGE: PowerShell output showing services disabled]`

---

### Phase 7: Apply Security Baseline Settings

#### Step 7.1: Enable User Account Control (UAC)

Ensure UAC is set to "Always notify". This can be configured via Group Policy or registry.

**Image Placeholder:** `[IMAGE: Screenshot of UAC settings]`

---

#### Step 7.2: Configure Windows Defender Firewall Rules

Add rules for required services and block unnecessary inbound connections.

```powershell
# Example: Allow incoming HTTPS traffic
New-NetFirewallRule -DisplayName "Allow HTTPS" `
    -Direction Inbound `
    -Action Allow `
    -Protocol tcp `
    -LocalPort 443 `
    -Profile Any
```

**Image Placeholder:** `[IMAGE: PowerShell output showing firewall rule created]`

---

#### Step 7.3: Enable Windows Defender Firewall with Advanced Security

Ensure the firewall is configured to use the advanced security rules rather than simple rules.

**Image Placeholder:** `[IMAGE: Screenshot of firewall advanced settings]`

---

### Phase 8: Validate Endpoint Protection

#### Step 8.1: Run a Full Antivirus Scan

```powershell
Start-MpScan -FullScan
```

Wait for completion and review the results.

**Image Placeholder:** `[IMAGE: PowerShell output showing full scan results]`

---

#### Step 8.2: Verify Firewall is Blocking Inbound Traffic

From another machine, try to ping or access services on the hardened workstation from outside its network segment. It should be blocked by the firewall.

**Image Placeholder:** `[IMAGE: Terminal showing connection refused]`

---

#### Step 8.3: Check for Any Remaining Vulnerabilities

```powershell
# Check for unpatched systems (if connected to WSUS)
Get-WindowsUpdate -ErrorAction SilentlyContinue | Where-Object { $_.InstallDate -lt (Get-Date).AddDays(-7) }
```

**Image Placeholder:** `[IMAGE: PowerShell output showing pending updates]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Initial endpoint security configuration | Before hardening screenshots | ☐ |
| Security hardening checklist | All settings documented | ☐ |
| Group Policy settings | Password policy and firewall | ☐ |
| Microsoft Defender configuration | Real-time protection enabled | ☐ |
| Validation screenshots | Post-hardening verification | ☐ |
| Security improvement summary | Before-and-after comparison | ☐ |

---

## 🧠 Skills Demonstrated

- Endpoint Security
- Windows Hardening
- Microsoft Defender
- Security Policy Implementation
- Endpoint Protection

---

## 🔍 Additional PowerShell Commands for Endpoint Hardening

```powershell
# Check if UAC is enabled and at what level
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
    -Name "EnableLUA", "ConsentPromptBehaviorAdmin" | Select-Object Name, Value

# Get all local admin group members on this computer
Get-CimInstance Win32_Group -Filter "Name='Administrators'" | ForEach-Object { 
    $members = (Get-CimInstance Win32_LocalGroupMember).Where({ $_.Sid -like "S-1-5-32-544*" }).Name
    Write-Output "$($_.Name): $($members.Count) members"
}

# Check for services that can be safely disabled
$services = Get-Service | Where-Object { $_.StartupType -eq 'Automatic' }
$unnecessary = $services | Where-Object { 
    ($_.DisplayName -like "*Bluetooth*") -or 
    ($_.DisplayName -like "*Print Spooler*" -and (Test-NetConnection -ComputerName localhost -Port 9100).TcpTestSucceeded -eq $false)
}

# Enable Windows Defender Firewall with Advanced Security
Set-MpPreference -EnableFirewall $true
```

---

## ✅ Completion Checklist

- [ ] Reviewed initial Microsoft Defender configuration
- [ ] Verified all firewall profiles are enabled
- [ ] Configured real-time protection and scan schedule
- [ ] Documented current password policy settings
- [ ] Applied stronger password policy via GPO (if needed)
- [ ] Reviewed local administrator group memberships
- [ ] Identified and disabled unnecessary services
- [ ] Enabled UAC at appropriate level
- [ ] Configured firewall rules for required services
- [ ] Ran full antivirus scan to validate protection
- [ ] Verified firewall is blocking inbound traffic
- [ ] Documented all improvements

---

## 📚 References

- [Microsoft: Windows Endpoint Hardening Guide](https://learn.microsoft.com/en-us/windows/security/identity-protection/endpoints/hardening-guide)
- [Windows Defender Antivirus Best Practices](https://learn.microsoft.com/en-us/windows-server/security/threat-protection/windows-defender-antivirus-best-practices)
- [CIS Controls v8.1 - 7.3 Endpoint Configuration and Software Inventory]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and before-after comparison]`
