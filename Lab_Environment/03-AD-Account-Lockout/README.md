# 🟢 LAB 03: Active Directory Account Lockout Investigation

**Difficulty:** Beginner  
**Environment:** Domain Controller → Windows Client  
**Category:** Active Directory Security  

---

## 📖 Scenario

A domain user reports being unable to log in because their Active Directory account is locked. Your responsibility is to investigate the lockout, identify the cause, and restore access.

---

## 🎯 Objectives

- Understand Active Directory account lockout policies
- Investigate authentication failures
- Identify locked accounts
- Review Windows security events
- Resolve account lockout issues

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Windows Server | Domain Controller |
| Active Directory | AD management and queries |
| PowerShell | AD object manipulation |
| Event Viewer | Security event analysis |
| Group Policy | Lockout policy configuration |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Understand Account Lockout Policies

#### Step 1.1: Review Default Domain Password Policy

```powershell
Get-ADDefaultDomainPasswordPolicy
```

**Key settings to note:**
- **Account lockout duration**: How long (minutes) the account remains locked
- **Account lockout threshold**: Number of failed attempts before lockout
- **Reset account lockout counter after**: Time to reset the attempt counter

**Image Placeholder:** `[IMAGE: PowerShell output showing default domain password policy]`

---

#### Step 1.2: Check Domain-Specific Lockout Policy

```powershell
Get-ADDomainPasswordPolicy -Identity "YourDomain.com"
```

This shows any custom lockout policies applied at the domain level.

**Image Placeholder:** `[IMAGE: PowerShell output showing domain password policy]`

---

### Phase 2: Create Test Domain User and Generate Lockouts

#### Step 2.1: Create a Test Domain User

On the Domain Controller (or using RSAT):

```powershell
New-ADAccount -Name "TestLockoutUser" -SamAccountName "testlockoutuser" -Path "OU=TestUsers,DC=yourdomain,DC=com"
```

**Image Placeholder:** `[IMAGE: PowerShell output showing test user created]`

---

#### Step 2.2: Configure Account Lockout Policy (Optional)

To simulate a lockout scenario faster, you can temporarily adjust the policy:

```powershell
Set-ADDefaultDomainPasswordPolicy -AccountLockoutThreshold 3 -AccountLockoutDuration 5
```

**Image Placeholder:** `[IMAGE: PowerShell output showing policy change]`

---

#### Step 2.3: Generate Failed Authentication Attempts

From a Windows client workstation, attempt to log in with the test account using incorrect credentials:

1. Open RDP or use WinRM from another machine
2. Enter username `TestLockoutUser` and wrong password (e.g., "WrongPass123")
3. Repeat 5-6 times to trigger lockout

**Image Placeholder:** `[IMAGE: Screenshot of multiple failed login attempts]`

---

### Phase 3: Investigate Event ID 4740 (Account Locked Out)

#### Step 3.1: Open Security Logs on Domain Controller

```
Event Viewer → Windows Logs → Security
```

**Image Placeholder:** `[IMAGE: Screenshot of Event Viewer with Security log selected]`

---

#### Step 3.2: Filter for Event ID 4740 (Account Locked Out)

Apply filter: `Event ID = 4740`

**Image Placeholder:** `[IMAGE: Screenshot showing Event ID 4740 filtered results]`

---

#### Step 3.3: Review Account Lockout Events

Key fields to examine:
- **Event ID**: Should be `4740` (Account Locked Out)
- **Source**: `Microsoft-Windows-Security-Auditing`
- **Level**: Warning
- **Subject User Name**: The account that was locked out
- **Target Account Name**: Same as subject user name
- **Logon Type**: Usually 3 (Batch logon - scheduled task or service)
- **Source Workstation**: The workstation where the failed login originated

**Image Placeholder:** `[IMAGE: Screenshot showing Event ID 4740 details]`

---

#### Step 3.4: Identify the Locked Account

Use PowerShell to find all locked accounts in AD:

```powershell
Search-ADAccount -LockedOut
```

This returns a list of all domain accounts that are currently locked out.

**Image Placeholder:** `[IMAGE: PowerShell output showing locked accounts]`

---

#### Step 3.5: Identify the Originating Workstation

From Event ID 4740, note the **Source Workstation** field. This tells you which machine is generating failed login attempts against your test account.

You can also cross-reference with Windows Security logs (Event ID 4625) to see the actual failed logon events.

**Image Placeholder:** `[IMAGE: Screenshot showing source workstation from Event ID 4740]`

---

### Phase 4: Resolve Account Lockout

#### Step 4.1: Unlock the Account via AD

```powershell
Unlock-ADAccount -Identity "TestLockoutUser"
```

**Image Placeholder:** `[IMAGE: PowerShell output showing account unlocked]`

---

#### Step 4.2: Reset Password (If Needed)

If you also want to reset the password:

```powershell
Set-ADAccountPassword -Identity "TestLockoutUser" -Reset
```

**Image Placeholder:** `[IMAGE: PowerShell output showing password reset]`

---

#### Step 4.3: Verify Account is Unlocked

```powershell
Get-ADAccount -Filter * -Properties Enabled, LockedOut | Select-Object Name, Enabled, LockedOut
```

**Image Placeholder:** `[IMAGE: PowerShell output confirming account unlocked]`

---

### Phase 5: Document Root Cause and Resolution

#### Step 5.1: Create Incident Report

| Field | Value |
|-------|-------|
| **Incident ID** | [Auto-generated or manual] |
| **Date/Time** | [Timestamp of lockout] |
| **Affected Account** | TestLockoutUser |
| **Source Workstation** | [IP from Event 4740] |
| **Root Cause** | Multiple failed login attempts with incorrect password |
| **Resolution** | Account unlocked via Unlock-ADAccount |

**Image Placeholder:** `[IMAGE: Incident report template filled out]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Account lockout policy configuration | Policy settings screenshot | ☐ |
| Active Directory screenshots | Test user creation, locked account | ☐ |
| Event Viewer logs | Event ID 4740 evidence | ☐ |
| PowerShell output | Locked accounts query results | ☐ |
| Root cause analysis | Timeline and findings | ☐ |
| Resolution documentation | Unlock command and verification | ☐ |

---

## 🧠 Skills Demonstrated

- Active Directory Security
- Identity Management
- Authentication Troubleshooting
- Security Event Analysis
- Account Security Policies

---

## 🔍 Additional PowerShell Commands

```powershell
# Get account lockout statistics for a specific user
Get-ADAccountStatistics -Identity "TestLockoutUser"

# Check if an account is locked out (without triggering)
Get-ADAccount -Filter {LockedOut} | Select-Object Name, LockedOut

# View all failed logons from last hour
Get-WinEvent -LogName 'Microsoft-Windows-Security-Auditing' | Where-Object { $_.Id -eq 4625 } | Format-Table TimeCreated, Message

# Get lockout policy for a specific OU
Get-ADDefaultDomainPasswordPolicy -AccountLockoutThreshold
```

---

## ✅ Completion Checklist

- [ ] Reviewed default domain password policy
- [ ] Created test domain user account
- [ ] Generated failed authentication attempts (5+ times)
- [ ] Opened Event Viewer and filtered by Event ID 4740
- [ ] Identified the locked account
- [ ] Determined originating workstation
- [ ] Unlocked the account via PowerShell
- [ ] Verified account is unlocked
- [ ] Documented root cause and resolution

---

## 📚 References

- [Microsoft: Active Directory Account Lockout](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/planning/account-lockout)
- [Event ID 4740 - Microsoft Docs](https://learn.microsoft.com/en-us/windows/win32/security/eventid-4740)
- [MITRE ATT&CK - Account Lockout: T1596.001]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and incident timeline]`
