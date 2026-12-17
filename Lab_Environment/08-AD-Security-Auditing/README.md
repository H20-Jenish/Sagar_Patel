# 🟢 LAB 08: Active Directory Security Auditing

**Difficulty:** Intermediate  
**Environment:** Windows Server → Active Directory  
**Category:** Identity and Access Management  

---

## 📖 Scenario

An organization wants to review its Active Directory security configuration to identify potential weaknesses. Your responsibility is to audit user accounts, privileged groups, and security policies.

---

## 🎯 Objectives

- Review Active Directory security settings
- Identify privileged accounts
- Audit account permissions
- Review password policies
- Identify potential misconfigurations
- Recommend improvements

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Active Directory | AD management and queries |
| Windows Server | Domain Controller |
| PowerShell | AD object manipulation |
| Group Policy Management | GPO configuration review |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Review Domain Password Policies

#### Step 1.1: Check Default Domain Password Policy

```powershell
Get-ADDefaultDomainPasswordPolicy
```

**Key settings to document:**

| Setting | Value | Security Implication |
|---------|-------|---------------------|
| Minimum password length | X characters | Longer = better security |
| Password history length | Y passwords | Prevents password reuse |
| Maximum password age | Z days | Regular rotation required |
| Account expiration | Enabled/Disabled | Auto-expiry for test accounts |

**Image Placeholder:** `[IMAGE: PowerShell output showing default domain password policy]`

---

#### Step 1.2: Check Domain-Specific Password Policy

```powershell
Get-ADDomainPasswordPolicy -Identity "YourDomain.com"
```

This shows any custom policies applied at the domain level that override defaults.

**Image Placeholder:** `[IMAGE: PowerShell output showing domain password policy]`

---

#### Step 1.3: Review Password Complexity Requirements

```powershell
Get-ADDefaultDomainPasswordPolicy | Select-Object PasswordLength, PasswordHistoryLength, MaxPasswordAge, MinPasswordAge, PasswordComplexity
```

**Image Placeholder:** `[IMAGE: PowerShell output showing password complexity settings]`

---

### Phase 2: Identify Privileged Groups and Memberships

#### Step 2.1: List All Built-in Security Groups

```powershell
Get-ADGroup -Filter {SecurityEnabled} | Select-Object Name, DistinguishedName, GroupScope
```

**Image Placeholder:** `[IMAGE: PowerShell output showing all security groups]`

---

#### Step 2.2: Review Domain Administrators Membership

```powershell
Get-ADGroupMember "Domain Admins" -Recursive
```

This returns all members of the Domain Admins group, including nested groups.

**Image Placeholder:** `[IMAGE: PowerShell output showing Domain Admins members]`

---

#### Step 2.3: Review Enterprise Administrators Membership

```powershell
Get-ADGroupMember "Enterprise Admins" -Recursive
```

**Image Placeholder:** `[IMAGE: PowerShell output showing Enterprise Admins members]`

---

#### Step 2.4: Identify Privileged Group Members

| Group | Privilege Level | Risk |
|-------|----------------|------|
| Domain Admins | Full AD control | High |
| Enterprise Admins | Full enterprise control | Critical |
| Schema Admins | Schema modification | High |
| DCOM Users | DCOM access | Medium-High |

**Image Placeholder:** `[IMAGE: Table of privileged groups and their members]`

---

### Phase 3: Audit User Accounts

#### Step 3.1: Review All User Accounts

```powershell
Get-ADUser -Filter * -Properties Enabled, AccountPasswordLastSet, LastLogonTimestamp | `
    Select-Object Name, Enabled, AccountPasswordLastSet, LastLogonTimestamp
```

**Image Placeholder:** `[IMAGE: PowerShell output showing all user accounts]`

---

#### Step 3.2: Identify Inactive/Disabled Accounts

```powershell
Get-ADUser -Filter {Enabled -eq $false} | Select-Object Name, DistinguishedName, AccountPasswordLastSet
```

**Image Placeholder:** `[IMAGE: PowerShell output showing disabled accounts]`

---

#### Step 3.3: Identify Test Accounts

Search for common test account names:
- `Test*`, `Tester*`, `TestUser*`
- `Dev*`, `QA*`, `Sandbox*`
- `Temp*`, `Temporary*`

**Image Placeholder:** `[IMAGE: PowerShell output showing test accounts]`

---

#### Step 3.4: Review Account Age and Password History

```powershell
Get-ADUser -Filter * | Select-Object Name, Enabled, AccountPasswordLastSet, LastLogonTimestamp
```

Look for:
- Accounts with no password set (never had a password)
- Accounts that haven't logged in recently but are still enabled
- Accounts with very old password last-set dates

**Image Placeholder:** `[IMAGE: Screenshot showing account age analysis]`

---

### Phase 4: Review Group Policy Configurations

#### Step 4.1: Open Group Policy Management Console

```
Group Policy Management → Your Domain
```

**Image Placeholder:** `[IMAGE: Screenshot of GPMC console]`

---

#### Step 4.2: Identify Security-Related GPOs

Look for GPOs with names containing:
- "Security"
- "Password" 
- "Authentication"
- "Access Control"
- "Audit"

**Image Placeholder:** `[IMAGE: Screenshot of GPO list filtered by security]`

---

#### Step 4.3: Review Password Policy GPOs

Double-click on the **Default Domain Controller Policy** or any custom password policy GPO and review:

| Setting | Recommended Value |
|---------|-------------------|
| Minimum password length | At least 12 characters |
| Password history | At least 40 passwords |
| Maximum password age | 90 days (or less) |
| Account lockout threshold | 5-10 failed attempts |

**Image Placeholder:** `[IMAGE: Screenshot of password policy GPO settings]`

---

#### Step 4.4: Check for Excessive Permissions in GPOs

Review the **Security** tab of each security-related GPO to ensure only appropriate groups have Full Control or Modify permissions.

**Image Placeholder:** `[IMAGE: Screenshot of GPO security permissions]`

---

### Phase 5: Identify Potential Misconfigurations

#### Step 5.1: Check for Unnecessary Group Memberships

| Issue | Detection Command |
|-------|-------------------|
| Domain Admins in local admin groups | `Get-ADGroupMember "Domain Admins" -Recursive` |
| Schema Admins with excessive permissions | Review each member's GPO memberships |
| Test accounts still enabled | `Get-ADUser -Filter {Enabled -eq $true} \| Where-Object Name -like "*Test*"` |

**Image Placeholder:** `[IMAGE: Table of identified misconfigurations]`

---

#### Step 5.2: Check for Weak Password Policies

| Misconfiguration | Detection |
|------------------|-----------|
| Minimum password length < 8 | `Get-ADDefaultDomainPasswordPolicy \| Select-Object PasswordLength` |
| No password complexity requirement | `Get-ADDefaultDomainPasswordPolicy \| Select-Object PasswordComplexity` |
| Password history = 0 | Same as above |

**Image Placeholder:** `[IMAGE: Screenshot showing weak policy detection]`

---

#### Step 5.3: Check for Excessive Privileged Access

```powershell
# Find all users in Domain Admins group
Get-ADGroupMember "Domain Admins" -Recursive | Select-Object Name, DistinguishedName

# Count members at each level
$members = Get-ADGroupMember "Domain Admins" -Recursive
$levels = $members.Group | Measure-Object
```

**Image Placeholder:** `[IMAGE: Screenshot showing privileged access distribution]`

---

### Phase 6: Recommend Security Improvements

#### Step 6.1: Document Findings and Recommendations

| Finding | Severity | Recommendation |
|---------|----------|----------------|
| Test account still enabled | Medium | Disable or delete the test account |
| Domain Admins has too many members | High | Reduce to minimum required (2-3) |
| Password history = 0 | High | Set password history length to at least 40 |
| Account never logged in but enabled | Low | Review and either use or disable |

**Image Placeholder:** `[IMAGE: Security audit findings table]`

---

#### Step 6.2: Create Remediation Plan

| Priority | Action | Owner | Deadline |
|----------|--------|-------|----------|
| High | Reduce Domain Admins membership to 2-3 members | IT Manager | ASAP |
| High | Set password history length to 40+ passwords | SysAdmin | Within 1 week |
| Medium | Disable all test accounts not in use | Developer Lead | End of month |

**Image Placeholder:** `[IMAGE: Remediation plan table]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Active Directory security checklist | Summary of findings | ☐ |
| PowerShell audit results | All query outputs | ☐ |
| Privileged group review | Domain Admins, Enterprise Admins members | ☐ |
| Group Policy screenshots | Password policy and permissions | ☐ |
| Identified security weaknesses | Misconfiguration list | ☐ |
| Remediation recommendations | Actionable improvements | ☐ |

---

## 🧠 Skills Demonstrated

- Identity and Access Management
- Active Directory Security
- Privileged Access Review
- Security Auditing
- Access Control

---

## 🔍 Additional PowerShell Commands for AD Security Audit

```powershell
# Get all groups with their members count
Get-ADGroup -Filter * | Select-Object Name, DistinguishedName, (Get-ADGroupMember $_.DistinguishedName).Count

# Find accounts that haven't logged in since a specific date
$days = 90; $cutoff = (Get-Date).AddDays(-$days)
Get-ADUser -Filter * | Where-Object { $_.LastLogonTimestamp -lt $cutoff } | Select-Object Name, LastLogonTimestamp

# Check for accounts with no password set
Get-ADUser -Filter * | Where-Object { $_.AccountPasswordLastSet -eq $null } | Select-Object Name, AccountPasswordLastSet

# Get all GPOs and their security settings
Get-GPO -Scope "YourDomain" | ForEach-Object { 
    $gpo = Get-GPO -Name $_.Name -Scope $_.Scope
    $security = (Get-GPOResult -Policy $_.Name).Security
    $members = $security.GetMembers()
    Write-Output "$($_.Name): $($members.Count) members"
}

# Find all users in local admin groups on a specific computer
$computer = "WORKSTATION01"
Get-CimInstance Win32_LocalGroupMember -ComputerName $computer | Where-Object { $_.Sid -like "S-1-5-32-544*" } | Select-Object Name, Sid
```

---

## ✅ Completion Checklist

- [ ] Reviewed default domain password policy
- [ ] Checked domain-specific password policy overrides
- [ ] Listed all security groups in AD
- [ ] Reviewed Domain Admins and Enterprise Admins memberships
- [ ] Audited all user accounts (enabled/disabled, age)
- [ ] Identified inactive test accounts
- [ ] Opened GPMC and reviewed security-related GPOs
- [ ] Checked password policy settings in GPOs
- [ ] Verified GPO security permissions
- [ ] Identified potential misconfigurations
- [ ] Documented findings and recommendations

---

## 📚 References

- [Microsoft: Active Directory Security Best Practices](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/planning/security-best-practices)
- [Event ID 4720, 4726 - Account Creation/Deletion](https://learn.microsoft.com/en-us/windows/win32/security/eventid-4720)
- [MITRE ATT&CK - Privilege Escalation: T1548]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and remediation plan]`
