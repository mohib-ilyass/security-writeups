## 🎯 What This Test Is For

Developers and admins accidentally leave **forgotten files** on web servers — old backups, temp files, renamed copies, archives. These expose source code, credentials, admin pages, and old vulnerabilities.

> 💡 Example: Developer edits `login.asp` → editor auto-creates `login.asp~` → server serves it as plain text → attacker reads full source code including passwords. Instant critical.

---

## 🔥 Why These Files Are Dangerous

|File Type|Risk|
|---|---|
|`viewdoc.old.jsp`|Old vulnerabilities already fixed in current version|
|`viewdoc.bak`|Source code returned as plain text instead of executing|
|`backup.zip`|Entire application source code exposed|
|Log files in webroot|Session IDs, credentials, user activity leaked|
|Unlinked admin pages|Accessible to anyone who finds the URL|
|`/.snapshot/` directories|Old code with old vulnerabilities still live|

---

## 🕵️ 5 Ways to Find These Files

---

### 1️⃣ Guess from Naming Patterns

Found `viewuser.asp`? Also try:

```
edituser.asp
adduser.asp
deleteuser.asp
viewuser.asp.bak
viewuser.asp.old
```

Found `/app/user`? Also try:

```
/app/admin
/app/manager
/app/backup
```

---

### 2️⃣ Read HTML Source & Comments

Developers comment out old links — those pages still exist:

```html
<!-- <A HREF="uploadfile.jsp">Upload document</A> -->
<!-- Link removed while bugs in uploadfile.jsp are fixed -->
```

> That comment reveals `uploadfile.jsp` exists AND has bugs 👀

Check JavaScript for hidden admin URLs:

```javascript
var adminUser=false;
if (adminUser) menu.add(new menuItem("Maintain users", "/admin/useradmin.jsp"));
```

> `/admin/useradmin.jsp` is a real URL — just hidden in the UI

---

### 3️⃣ Check robots.txt

Lists directories the owner doesn't want indexed = sensitive paths:

```
Disallow: /Admin
Disallow: /uploads
Disallow: /backup
Disallow: /include
```

> Everything disallowed is worth visiting manually 🎯

---

### 4️⃣ Blind Guessing / Dirbusting

```bash
# Dirbust with backup extensions
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt \
  -e ~,.bak,.old,.tmp,.swp,.orig,.copy,.inc,.src,.dev

# Response codes to investigate
# 200 → File exists and accessible
# 403 → File exists but blocked — still worth noting
# 401 → Auth required — something is there
# 301/302 → Redirect — follow it
```

---

### 5️⃣ Google Dorks & Wayback Machine

```
site:target.com filetype:bak
site:target.com filetype:old
site:target.com inurl:backup
site:target.com filetype:zip
```

> Old pages removed from site may still be indexed — or still live on the server

---

## 🛠️ Full Test Checklist

```bash
# 1. Always check robots.txt first
curl https://target.com/robots.txt

# 2. Dirbust with backup extensions
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt \
  -e ~,.bak,.old,.tmp,.swp,.orig,.copy,.inc,.src

# 3. Check for directory listing
curl https://target.com/backup/
curl https://target.com/admin/
curl https://target.com/uploads/

# 4. Check snapshot directories
curl https://target.com/.snapshot/

# 5. View page source — look for commented links
curl https://target.com | grep "<!--"

# 6. Run Nikto
nikto -h https://target.com
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|`.bak` file exposing source code with credentials|🔴 Critical|
|`backup.zip` containing entire application|🔴 Critical|
|Unlinked admin page accessible without auth|🔴 Critical|
|Old version of file with unpatched vulnerability|🔴 Critical|
|Log files exposed in webroot|🟠 High|
|Directory listing enabled|🟠 Medium-High|
|Commented out links to hidden functionality|🟡 Low-Medium|

---

## ⚡ Quick Wins to Always Try

```
/backup
/backup.zip
/www.zip
/site.tar.gz
/.git
/robots.txt
/.snapshot/
/admin (check if unlinked)
index.php.bak
config.php.old
login.asp~
```

---

_Source: OWASP WSTG v4.2 — Section 4.2.4_