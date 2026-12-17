# 🔴 LAB 09: DMZ Web Server Security Assessment

**Difficulty:** Intermediate  
**Environment:** Kali Linux → DMZ Web Server  
**Category:** Web and Network Security  

---

## 📖 Scenario

An organization has deployed a web server within its DMZ. Your responsibility is to evaluate its security configuration and identify potential weaknesses.

---

## 🎯 Objectives

- Identify exposed web services
- Review HTTP security headers
- Understand TLS configuration
- Identify unnecessary services
- Recommend web server hardening
- Validate configuration improvements

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Kali Linux | Assessment platform |
| Nmap | Network scanning and service discovery |
| Nikto | Web server vulnerability scanner |
| curl | HTTP client for header inspection |
| Ubuntu Web Server | Target DMZ web server |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Identify Exposed Services

#### Step 1.1: Perform Service Discovery on DMZ Web Server

```bash
nmap -sV -p 80,443,21,22,25,53,110,143,993,995,3306,5432 [DMZ_SERVER_IP]
```

**Parameters:**
- `-sV`: Detect service names and versions
- `-p 80,443,...`: Specify ports to scan (common web/server ports)

**Image Placeholder:** `[IMAGE: Nmap output showing open ports on DMZ server]`

---

#### Step 1.2: Identify Web Server Type and Version

From the Nmap results, note which web server is running:
- Apache httpd (ports 80, 443)
- Nginx (ports 80, 443) 
- IIS (ports 80, 443)
- Other: Tomcat, Jetty, etc.

**Image Placeholder:** `[IMAGE: Screenshot highlighting web server identification]`

---

### Phase 2: Review HTTP Security Headers

#### Step 2.1: Inspect HTTP Response Headers

```bash
curl -I http://[DMZ_SERVER_IP]:80
# or for HTTPS
curl -I https://[DMZ_SERVER_IP]:443
```

**Image Placeholder:** `[IMAGE: Terminal output showing HTTP headers]`

---

#### Step 2.2: Document Security Headers

| Header | Recommended Value | Current Value | Status |
|--------|------------------|---------------|-------|
| X-Frame-Options | DENY or SAMEORIGIN | ... | ☐ Pass/Fail |
| X-Content-Type-Options | nosniff | ... | ☐ Pass/Fail |
| X-XSS-Protection | 1; mode=block | ... | ☐ Pass/Fail |
| Content-Security-Policy | Strict CSP | ... | ☐ Pass/Fail |
| Strict-Transport-Security | max-age=31536000; includeSubDomains | ... | ☐ Pass/Fail |
| Referrer-Policy | strict-origin-when-cross-origin | ... | ☐ Pass/Fail |

**Image Placeholder:** `[IMAGE: Table of HTTP security headers]`

---

#### Step 2.3: Identify Missing or Weak Headers

Common issues to look for:
- **Missing X-Frame-Options**: Vulnerable to clickjacking attacks
- **Missing Strict-Transport-Security (HSTS)**: Browsers may downgrade to HTTP
- **Weak Content-Security-Policy**: Allows XSS via inline scripts/styles
- **Missing X-Content-Type-Options**: May allow MIME sniffing

**Image Placeholder:** `[IMAGE: Screenshot highlighting missing/weak headers]`

---

### Phase 3: Check TLS Configuration

#### Step 3.1: Verify HTTPS is Enabled

```bash
curl -I https://[DMZ_SERVER_IP]:443
# Should return HTTP/2 or HTTP/1.1 with SSL/TLS handshake
```

**Image Placeholder:** `[IMAGE: Terminal showing successful HTTPS connection]`

---

#### Step 3.2: Check TLS Version and Cipher Suite

```bash
openssl s_client -connect [DMZ_SERVER_IP]:443 -servername yourdomain.com
```

Look for output indicating:
- **Protocol**: TLSv1.2 or higher (TLSv1.0, TLSv1.1 are deprecated)
- **Cipher**: Strong cipher suite (e.g., AES-GCM-SHA256)
- **Compression**: Should be disabled

**Image Placeholder:** `[IMAGE: OpenSSL output showing TLS configuration]`

---

#### Step 3.3: Verify SSL Certificate

```bash
openssl x509 -in /path/to/certificate.pem -text -noout | grep -E "Subject|Issuer|Not After"
```

Check for:
- Valid certificate chain (not self-signed)
- Correct Common Name or Subject Alternative Names
- Not expired
- Strong key length (2048-bit RSA minimum, 3072-bit recommended)

**Image Placeholder:** `[IMAGE: OpenSSL output showing certificate details]`

---

#### Step 3.4: Check for SSL/TLS Vulnerabilities

```bash
# Check for weak cipher suites
openssl s_client -connect [DMZ_SERVER_IP]:443 -tls1_2_server | grep "Cipher"

# Check for SSLv3 vulnerability (POODLE)
openssl s_client -connect [DMZ_SERVER_IP]:443 -tls1_server 2>/dev/null | grep "Protocol"
```

**Image Placeholder:** `[IMAGE: Terminal showing TLS version negotiation]`

---

### Phase 4: Identify Unnecessary Services

#### Step 4.1: Review All Open Ports

```bash
nmap -sS [DMZ_SERVER_IP]
```

Look for services that should not be exposed from the DMZ:
- **FTP (21)**: Should use SFTP instead
- **Telnet (23)**: Insecure, should never be used
- **RDP (3389)**: Only if required and properly secured
- **MySQL/PostgreSQL**: Database ports should not be open to DMZ

**Image Placeholder:** `[IMAGE: Nmap output showing all services on DMZ server]`

---

#### Step 4.2: Document Unnecessary Services

| Port | Service | Should It Be Open? | Risk Level |
|------|---------|-------------------|------------|
| 21 | FTP | No (use SFTP) | Medium |
| 3306 | MySQL | No (internal only) | High |
| 5432 | PostgreSQL | No (internal only) | High |

**Image Placeholder:** `[IMAGE: Table of unnecessary services]`

---

### Phase 5: Perform Authorized Web Security Assessment

#### Step 5.1: Run Nikto Vulnerability Scanner

```bash
nikto -h http://[DMZ_SERVER_IP] -p [PORT] --scan-type full
```

**Image Placeholder:** `[IMAGE: Terminal output showing Nikto scan in progress]`

---

#### Step 5.2: Review Nikto Findings

Nikto will report vulnerabilities such as:
- Outdated server software versions
- Missing security headers
- Directory traversal issues
- SQL injection vulnerabilities
- Cross-site scripting (XSS) vulnerabilities

**Image Placeholder:** `[IMAGE: Screenshot of Nikto vulnerability report]`

---

#### Step 5.3: Document Critical Findings

| Vulnerability | Severity | Description | Evidence |
|---------------|----------|-------------|----------|
| ... | High/Critical | ... | Nikto output line #X |

**Image Placeholder:** `[IMAGE: Table of critical Nikto findings]`

---

### Phase 6: Apply Web Server Hardening Changes

#### Step 6.1: Enable HTTPS and Force Redirect to HTTPS

For Apache (Ubuntu):
```bash
# Install Let's Encrypt certificate
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache
```

**Image Placeholder:** `[IMAGE: Terminal output showing Let's Encrypt installation]`

---

#### Step 6.2: Configure Security Headers in Apache (.htaccess)

Create or edit `/var/www/html/.htaccess`:

```apache
# Force HTTPS redirect
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# Security headers
<IfModule mod_headers.c>
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-XSS-Protection "1; mode=block"
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
</IfModule>

# Disable directory listing
Options -Indexes

# Enable mod_security (WAF)
LoadModule mod_security.c
<IfModule mod_security.c>
    SecRuleEngine On
    SecRequestBodyAccess On
    SecRequestBodyLimit 1024000
</IfModule>
```

**Image Placeholder:** `[IMAGE: Screenshot of .htaccess security configuration]`

---

#### Step 6.3: Harden Apache Configuration (apache.conf)

Edit `/etc/apache2/apache2.conf`:

```apache
# Disable server signature
ServerSignature Off

# Limit request body size
LimitRequestBody 10485760 # 10MB

# Enable mod_security
LoadModule mod_security.so modules/mod_security.so

# Configure mod_security rules (WAF)
SecRuleEngine On
SecRequestBodyAccess On
```

**Image Placeholder:** `[IMAGE: Screenshot of apache2.conf security settings]`

---

#### Step 6.4: Disable Unnecessary Apache Modules

Edit `/etc/apache2/mods-available/`:

```apache
# Comment out or disable unnecessary modules
<IfModule mpm_event.c>
    ServerLimit 100
</IfModule>

# Disable PHP if not needed (for pure static site)
<FilesMatch \.php$>
    Deny from all
</FilesMatch>
```

**Image Placeholder:** `[IMAGE: Screenshot of disabled modules]`

---

### Phase 7: Validate Configuration Improvements

#### Step 7.1: Re-run Security Scans

After applying changes, re-execute the same security checks to verify improvements.

**Image Placeholder:** `[IMAGE: Before-and-after comparison table]`

---

#### Step 7.2: Verify HTTPS is Now Enforced

```bash
curl -I https://[DMZ_SERVER_IP]:443
# Should show HTTP/2 or HTTP/1.1 with all security headers present
```

**Image Placeholder:** `[IMAGE: Terminal showing improved HTTPS response]`

---

#### Step 7.3: Re-run Nikto Scan

```bash
nikto -h http://[DMZ_SERVER_IP] --scan-type full > after_scan.txt
```

Compare the new findings with the original scan to confirm improvements.

**Image Placeholder:** `[IMAGE: Screenshot of improved Nikto results]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Web server scan results | Nmap service discovery | ☐ |
| HTTP security header analysis | curl -I output | ☐ |
| TLS configuration verification | OpenSSL output | ☐ |
| Identified unnecessary services | Port scan findings | ☐ |
| Nikto vulnerability report | Full scan results | ☐ |
| Configuration changes applied | .htaccess, apache.conf | ☐ |
| Validation results | Before-and-after comparison | ☐ |

---

## 🧠 Skills Demonstrated

- Web Server Security
- Vulnerability Assessment
- DMZ Security
- HTTP Security
- Security Hardening

---

## 🔍 Additional Web Security Tools and Commands

```bash
# Check for open redirects
curl -I "http://[DMZ_SERVER_IP]/redirect?url=http://evil.com"

# Test for SQL injection (manual)
curl http://[DMZ_SERVER_IP]/search?q=test' OR '1'='1

# Check for directory listing vulnerability
curl http://[DMZ_SERVER_IP]/../etc/passwd

# View Apache error logs
tail -f /var/log/apache2/error.log

# Test SSL/TLS configuration with testssl.sh (if available)
testssl.sh [DMZ_SERVER_IP]
```

---

## ✅ Completion Checklist

- [ ] Identified exposed web services via Nmap
- [ ] Reviewed HTTP response headers for security
- [ ] Checked TLS/SSL configuration and certificate
- [ ] Identified unnecessary services on DMZ server
- [ ] Ran Nikto vulnerability scanner
- [ ] Documented all critical findings
- [ ] Enabled HTTPS with Let's Encrypt
- [ ] Configured security headers in .htaccess
- [ ] Hardened Apache configuration (mod_security)
- [ ] Disabled unnecessary modules/services
- [ ] Validated improvements via re-scanning

---

## 📚 References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Nikto Vulnerability Scanner Documentation](https://www.cert-knack.de/nikto/)
- [Apache HTTP Server Security Best Practices](https://httpd.apache.org/docs/2.4/mod/mod_security.html)
- [MITRE ATT&CK - Web Application: T1190]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and before-after comparison]`
