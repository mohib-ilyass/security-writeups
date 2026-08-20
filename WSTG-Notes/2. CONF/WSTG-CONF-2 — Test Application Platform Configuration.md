
## 🎯 What This Test Is For

When servers are installed they come with **default files, sample apps, and extra modules** that are unnecessary and dangerous in production. This test ensures the platform is cleaned up, properly configured, and logging correctly.

> 🚨 Default = Dangerous. Everything unnecessary must be removed before going live.

---

## 🔍 3 Main Things to Test

---

### 1️⃣ Sample & Default Files

Default installations include test pages and sample apps — **publicly known and often vulnerable.**

Real CVE examples:

- IIS → DoS via Exair sample site
- Apache Cocoon → Directory traversal in view-source sample
- Oracle 9iAS → Issue with sendmail.jsp

**What to look for:** Any default/sample files still present on a live production server.

```bash
# Find default/sample files
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt

# Run Nikto for known default files
nikto -h https://target.com
```

---

### 2️⃣ HTML Comment Review

Developers leave comments during development that leak sensitive info in page source:

```html
<!-- TODO: remove test admin /admin_test -->
<!-- DB password: root123 -->
<!-- old login: admin/admin -->
```

> Anyone can read these by pressing Ctrl+U 👀

```bash
# Extract all HTML comments
curl https://target.com | grep "<!--"

# In Burp Suite → search responses for <!--
```

---

### 3️⃣ Logging Configuration

#### ⚠️ What Bad Logging Looks Like

|Issue|Risk|
|---|---|
|Sensitive data in logs|Passwords in GET requests end up logged|
|Logs stored on same server|Attacker compromises server → wipes logs|
|No disk limit on logs|Attacker floods requests → disk fills → DoS|
|Logs kept too short|Attack evidence lost|
|End users can access logs|Information leakage|
|Logs not on separate server|No forensic evidence after compromise|

#### 🚫 Things That Should NEVER Be in Logs

- Passwords & session tokens
- Access tokens
- Database connection strings
- Encryption keys
- Bank/card data
- PII (personally identifiable information)

#### 🔍 What to Look For When Reviewing Logs

- **Many 40x errors from same IP** → someone running a scanner
- **Many 50x errors** → someone attempting SQLi or breaking the app

```bash
# Check for exposed log files
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt
# Target: /logs /log /error.log /access.log /debug.log
```

---

## ⚙️ Key Configuration Rules

|Rule|Why|
|---|---|
|Only enable needed modules|Reduces attack surface|
|Use custom error pages|Default pages leak server info|
|Run server with minimum privileges|Limits damage if compromised|
|Never store sensitive info in public config files|Readable by everyone|
|Store logs on a **separate server**|Attacker can't wipe them|
|Monitor log disk usage|Detect DoS attempts|

---

## 🛠️ Full Test Checklist

```bash
# 1. Find default/sample files
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt

# 2. Check HTML comments in source
curl https://target.com | grep "<!--"

# 3. Check default error pages
curl https://target.com/thispagenotexist123

# 4. Look for exposed logs
# Try: /logs /log /error.log /access.log /debug.log

# 5. Check robots.txt for hidden paths
curl https://target.com/robots.txt
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Credentials in HTML comments|🔴 Critical|
|Exposed log files with sensitive data|🔴 Critical|
|Default admin credentials working|🔴 Critical|
|Verbose error pages leaking stack traces|🟠 Medium-High|
|Sample/default files present|🟡 Low-Medium|

---

_Source: OWASP WSTG v4.2 — Section 4.2.2_