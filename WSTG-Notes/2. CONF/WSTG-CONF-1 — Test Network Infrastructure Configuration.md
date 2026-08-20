## 🎯 What This Test Is For

A web app doesn't run alone — it runs on a **stack of components**. If any one component is misconfigured or unpatched, the entire application can be compromised.

> 🔗 Think of it as a chain — **one weak link breaks everything**

---

## 🧱 Components to Check

- Web server (Apache, Nginx, IIS)
- Backend database (MySQL, MongoDB)
- Authentication servers
- Reverse proxies
- Admin tools and interfaces

---

## 🔍 3 Things to Test

### 1️⃣ Known Server Vulnerabilities

- Identify software versions → search for known CVEs
- ⚠️ Automated scanners can give **false positives** (flagging fixed bugs) and **false negatives** (missing hidden versions)
- Scanners only see **exposed** components — they miss databases and auth servers behind the scenes
- Old unsupported software = **no patches ever** — silent risk

### 2️⃣ Administrative Interfaces

- Every server has admin tools — FTP, WebDAV, config files, web panels
- Check if admin interfaces are **exposed on the internet**
- Always test for **default credentials** — admin:admin, root:root etc
- If an attacker gets into an admin panel = full infrastructure compromise

### 3️⃣ Authentication Systems

- Are auth mechanisms strong enough?
- Can external users manipulate them to gain access?

---

## 🛠️ How to Test Practically

```bash
# Identify versions of running services
nmap -sV target.com

# Search for known CVEs on found versions
searchsploit apache 2.4.41

# Find hidden admin interfaces
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt

# Common admin paths to check manually
/admin /manager /phpmyadmin /wp-admin /cpanel /administrator
```

---

## ⚠️ Key Watchouts

|Risk|Why It Matters|
|---|---|
|Outdated software|Vendor stops patching — no fixes ever come|
|Obscured version headers|Scanners miss vulnerabilities|
|Exposed admin panels|One login = full server access|
|Default credentials unchanged|Instant compromise|
|Third party managing content|Their access = your risk|

---

## 💡 Bug Bounty Relevance

> Exposed admin panel + default credentials = **Critical finding** = High bounty 🎯

---

_Source: OWASP WSTG v4.2 — Section 4.2.1_