## 🎯 What This Test Is For

Almost every web app has an **admin panel** somewhere. These panels are often poorly protected, hidden but guessable, or using default credentials. Goal is to **find them and check if unauthorized users can access them.**

> 🚨 Admin panel access = game over. User management, data manipulation, full config control.

---

## 🕵️ 7 Ways to Find Admin Interfaces

---

### 1️⃣ Direct Path Guessing

```
/admin              /administrator
/admin/login        /admin/dashboard
/manage             /management
/backend            /cpanel
/panel              /controlpanel
/secure             /moderator
```

---

### 2️⃣ Google Dorks

```
site:target.com inurl:admin
site:target.com inurl:administrator
site:target.com intitle:"admin login"
site:target.com inurl:login.php
```

---

### 3️⃣ HTML Source & Parameter Tampering

Check page source for hidden fields:

```html
<input type="hidden" name="admin" value="no">
<!-- Admin panel moved to /secret-admin-2024 -->
```

Check cookies:

```
Cookie: session_cookie; useradmin=0
```

> 🔧 In Burp Suite — change `value="no"` → `value="yes"` or `useradmin=0` → `useradmin=1` and resend

---

### 4️⃣ Check Different Ports

```
target.com:8080   → Apache Tomcat admin
target.com:8443   → HTTPS admin panel
target.com:9090   → Management interface
target.com:10000  → Webmin
```

```bash
nmap -p 8080,8443,9090,10000 target.com
```

---

### 5️⃣ Framework-Specific Default Paths

**WordPress:**

```
/wp-admin/
/wp-login.php
/wp-admin/admin-ajax.php
```

**PHP:**

```
/phpmyadmin/
/phpMyAdmin/
/phpinfo
/dbadmin
/login.php
/xmlrpc.php
```

**WebSphere:**

```
/admin
/admin/logon.jsp
/admin/secure/logon.jsp
```

**WebLogic:**

```
/AdminMain
/AdminProps
/AdminRealm
/AdminEvents
```

**FrontPage:**

```
/admin.dll
/admin.exe
/administrators.pwd
```

---

### 6️⃣ Default Credentials

Always try these when admin panel is found:

```
admin:admin
admin:password
admin:123456
root:root
administrator:administrator
admin:1234
test:test
```

> 📚 Full list: cirt.net/passwords

---

### 7️⃣ Check Documentation

Default config apps → vendor docs reveal exact admin panel location and default credentials. Always Google:

```
"[framework name] default admin path"
"[framework name] default credentials"
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Dirbust for admin panels
ffuf -u https://target.com/FUZZ -w /wordlist/admin-panels.txt

# 2. Dirbust with extensions
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt \
  -e .php,.asp,.aspx,.jsp,.html

# 3. Check alternate ports
nmap -p 8080,8443,9090,10000 target.com

# 4. View source — look for hidden fields and comments
curl https://target.com | grep -i "admin\|hidden\|<!--"

# 5. If panel found — try default creds manually first
# Then brute force with Hydra if needed
hydra -l admin -P /wordlist/passwords.txt target.com \
  http-post-form "/admin/login:user=^USER^&pass=^PASS^:Invalid"

# 6. Check cookies in Burp Suite for admin parameters
# Modify useradmin=0 → useradmin=1
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Admin panel accessible without authentication|🔴 Critical|
|Admin panel with default credentials working|🔴 Critical|
|Parameter tampering grants admin access|🔴 Critical|
|Admin panel found but login required|🟠 Medium (report + test further)|
|Admin panel on alternate port exposed publicly|🟠 Medium-High|

---

## ⚡ Quick Wins — Always Try First

```
/admin
/wp-admin
/phpmyadmin
/administrator
/cpanel
/manage
/dashboard
robots.txt       ← often reveals admin paths
```

---

_Source: OWASP WSTG v4.2 — Section 4.2.5_