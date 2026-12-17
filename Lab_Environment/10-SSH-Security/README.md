# 🟡 LAB 10: SSH Brute-Force Detection and Mitigation

**Difficulty:** Intermediate  
**Environment:** Ubuntu Server → Wazuh  
**Category:** Linux Security  

---

## 📖 Scenario

An Ubuntu server experiences repeated unsuccessful SSH authentication attempts. Your responsibility is to investigate the activity and implement controls to reduce unauthorized login attempts.

---

## 🎯 Objectives

- Monitor SSH authentication activity
- Identify failed login attempts
- Analyze Linux authentication logs
- Configure Fail2ban
- Validate intrusion prevention controls
- Review SIEM alerts

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Ubuntu Linux | Target server |
| OpenSSH | SSH service and client |
| Wazuh | SIEM and log management |
| Fail2ban | Intrusion prevention system |
| Linux Journal Logs | System logs |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Enable SSH Authentication Logging

#### Step 1.1: Check Current SSH Logging Status

```bash
journalctl -u ssh.service --no-pager | grep "Accepted\|Failed" | head -20
```

**Image Placeholder:** `[IMAGE: Terminal output showing current SSH log entries]`

---

#### Step 1.2: Verify SSH Service is Running

```bash
systemctl status ssh
```

Should show `active (running)`.

**Image Placeholder:** `[IMAGE: Terminal output showing SSH service status]`

---

### Phase 2: Create a Dedicated Test Account and Generate Failed Logins

#### Step 2.1: Create a Test User for Controlled Testing

```bash
sudo useradd -m testsshuser
echo "testsshuser:Password123!" | chpasswd
```

**Image Placeholder:** `[IMAGE: Terminal output showing test user created]`

---

#### Step 2.2: Generate Controlled Failed Login Attempts

From another machine (or same machine), attempt to log in with incorrect credentials:

```bash
# Using SSH client from another system
ssh -o StrictHostKeyChecking=no wrongpassword@testsshuser@192.168.x.x
```

Or manually via terminal:
1. Open a new terminal session on the Ubuntu server
2. Enter `wrongpassword` as username and any incorrect password
3. Repeat 5-10 times to trigger authentication failures

**Image Placeholder:** `[IMAGE: Terminal showing failed SSH login attempts]`

---

### Phase 3: Review Authentication Logs

#### Step 3.1: Check Journal Logs for Failed Logins

```bash
sudo journalctl -u ssh.service --no-pager | grep "Failed password" | head -20
```

**Image Placeholder:** `[IMAGE: Terminal output showing failed SSH login entries]`

---

#### Step 3.2: Analyze Failed Login Entries

Each entry should contain:
- **Timestamp**: When the failure occurred
- **Username**: The account being accessed
- **Source IP address**: Which machine attempted the connection
- **Port**: Usually 22 (SSH)

**Image Placeholder:** `[IMAGE: Screenshot of journalctl failed login output]`

---

#### Step 3.3: Count Failed Login Attempts by Source IP

```bash
sudo journalctl -u ssh.service --no-pager | grep "Failed password" | \
    awk '{print $10}' | cut -d' ' -f2- | sort | uniq -c | sort -rn
```

This shows the number of failed attempts per source IP.

**Image Placeholder:** `[IMAGE: Terminal output showing failed login counts by IP]`

---

### Phase 4: Configure Fail2ban

#### Step 4.1: Install Fail2ban on Ubuntu

```bash
sudo apt update
sudo apt install fail2ban -y
```

**Image Placeholder:** `[IMAGE: Terminal output showing Fail2ban installation]`

---

#### Step 4.2: Start and Enable Fail2ban Service

```bash
sudo systemctl start fail2ban
sudo systemctl enable fail2ban
```

**Image Placeholder:** `[IMAGE: Terminal output showing service started and enabled]`

---

#### Step 4.3: Check Fail2ban Status

```bash
sudo fail2ban-client status sshd
```

Should show `active (running)`.

**Image Placeholder:** `[IMAGE: Terminal output showing Fail2ban status]`

---

#### Step 4.4: Review Default SSHD Jail Configuration

Fail2ban has a default configuration for the `sshd` jail. Check it at:
`/etc/fail2ban/sshd.conf`

**Image Placeholder:** `[IMAGE: Screenshot of /etc/fail2ban/sshd.conf]`

---

#### Step 4.5: Customize Fail2ban Configuration (Optional)

Edit `/etc/fail2ban/sshd.conf`:

| Setting | Recommended Value |
|---------|-------------------|
| `maxretry` | 3-5 failed attempts before ban |
| `bantime` | 3600 seconds (1 hour) or longer |
| `findtime` | 600 seconds (1 minute) between attempts |
| `ipset` | Use for faster IP tracking |

**Image Placeholder:** `[IMAGE: Screenshot of customized sshd.conf]`

---

### Phase 5: Verify Temporary IP Blocking

#### Step 5.1: Check Fail2ban Ban List

```bash
sudo fail2ban-client status --ipset
# or
sudo fail2ban-client list
```

**Image Placeholder:** `[IMAGE: Terminal output showing banned IPs]`

---

#### Step 5.2: Verify IP is Actually Blocked

From a different machine, try to SSH into the Ubuntu server using one of the blocked IPs. It should be rejected.

**Image Placeholder:** `[IMAGE: Terminal showing connection refused from blocked IP]`

---

### Phase 6: Confirm Wazuh Receives Relevant Events

#### Step 6.1: Check Wazuh Dashboard for SSH Alerts

Log into the Wazuh dashboard → **Logs → Linux Logs**.

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh dashboard showing Linux logs]`

---

#### Step 6.2: Filter for Failed SSH Attempts in Wazuh

Use the query builder to search for:
- `message LIKE "%Failed password%"` or similar
- `source == "sshd"` 
- `level == "warning"`

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh query showing failed SSH filter]`

---

#### Step 6.3: Review Wazuh Alerts for SSH Brute Force

Wazuh should generate alerts based on configured rules. Look for:
- **Alert ID**: Unique identifier
- **Message**: Description of the brute force attempt
- **Severity**: Critical/High/Medium/Low
- **Source IP**: Originating IP address
- **Target Host**: The Ubuntu server

**Image Placeholder:** `[IMAGE: Screenshot of Wazuh alerts for SSH brute force]`

---

### Phase 7: Document Findings and Mitigation Validation

#### Step 7.1: Create Incident Report

| Field | Value |
|-------|-------|
| **Incident ID** | [Auto-generated or manual] |
| **Date/Time** | [Timestamp of detection] |
| **Affected System** | Ubuntu Server IP |
| **Detection Method** | Wazuh SIEM alert / journalctl |
| **Source IPs Involved** | [List from logs] |

**Image Placeholder:** `[IMAGE: Incident report template filled out]`

---

#### Step 7.2: Document Mitigation Steps Applied

1. Fail2ban installed and configured
2. SSHD jail rules customized (maxretry, bantime)
3. Failed login attempts detected in journalctl
4. IPs blocked via fail2ban ipset
5. Wazuh alerts generated for brute force activity

**Image Placeholder:** `[IMAGE: Mitigation steps table]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| SSH authentication logs | journalctl failed login entries | ☐ |
| Fail2ban configuration | sshd.conf settings | ☐ |
| Failed login detection | Before Fail2ban evidence | ☐ |
| IP blocking verification | Banned IPs list | ☐ |
| Wazuh security alerts | SIEM detection results | ☐ |
| Mitigation validation | After mitigation confirmation | ☐ |

---

## 🧠 Skills Demonstrated

- Linux Security
- SSH Security
- Authentication Monitoring
- Intrusion Prevention
- SIEM Monitoring

---

## 🔍 Additional Fail2ban Commands and Tips

```bash
# Check all jails status
sudo fail2ban-client status --all

# View jail-specific logs
sudo tail -f /var/log/fail2ban.log | grep sshd

# Ban a specific IP manually
sudo fail2ban-client set sshd banip 192.168.x.x

# Unban an IP
sudo fail2ban-client set sshd unbanip 192.168.x.x

# View jail configuration
sudo fail2ban-client get sshd config

# Check if a specific IP is banned
sudo fail2ban-client status --ipset | grep -A5 "192.168.x.x"
```

---

## ✅ Completion Checklist

- [ ] Verified SSH service is running and logging failures
- [ ] Created test user for controlled testing
- [ ] Generated failed login attempts (5+ times)
- [ ] Reviewed journalctl logs for failed logins
- [ ] Counted failed attempts by source IP
- [ ] Installed Fail2ban on Ubuntu server
- [ ] Started and enabled Fail2ban service
- [ ] Reviewed default sshd jail configuration
- [ ] Customized maxretry, bantime settings (optional)
- [ ] Verified IPs are blocked via fail2ban ipset
- [ ] Confirmed Wazuh receives SSH brute force alerts
- [ ] Documented all findings and mitigation steps

---

## 📚 References

- [Fail2ban Official Documentation](https://www.fail2ban.org/docs/)
- [Ubuntu Fail2ban Configuration Guide](https://help.ubuntu.com/community/Fail2Ban)
- [Wazuh SSH Brute Force Detection Rules](https://documentation.wazuh.com/current/user-manual/parsing/log-parsers/linux.html#ssh-brute-force-detection)
- [MITRE ATT&CK - Credential Access: Brute Force: T1596.002]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and mitigation validation results]`
