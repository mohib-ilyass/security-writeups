## 🎯 What This Test Is For

File extensions reveal what technology a server runs. Misconfigured servers sometimes **serve files they should never serve publicly** — exposing source code, credentials, or backup files.

> 🔥 Real example: Tester found `connection.inc` accessible publicly → server returned full MySQL credentials. Instant critical.

---

## 🚫 Extensions That Should NEVER Be Public

|Extension|Why Dangerous|
|---|---|
|`.inc`|Include files — often contain DB credentials|
|`.config`|Configuration — credentials & settings|
|`.asa`|IIS config files|
|`.bak`|Backup — contains source code|
|`.old`|Old file versions|
|`.sql`|Database dumps|
|`.env`|Environment file — API keys, passwords|

---

## ⚠️ Extensions to Check Carefully

|Extension|What to Look For|
|---|---|
|`.zip .tar .gz .rar`|Archives — may contain source code|
|`.java`|Source code should never be public|
|`.txt`|May contain credentials or internal notes|
|`.pdf .docx .xlsx`|Internal documents accidentally exposed|
|`.log`|Log files with sensitive data|

---

## 🪟 Windows Upload Bypass (8.3 Legacy)

Attackers abuse Windows legacy file handling to bypass upload filters:

```
file.phtml     → processed as PHP
shell.phPWND   → bypasses upload filter
SHELL~1.PHP    → OS expands → PHP processes it
FILE~1.PHT     → served but not processed correctly
```

> Even if `.php` is blocked on upload — these tricks bypass the filter

---

## 🛠️ How to Test

```bash
# Dirbust with sensitive extensions
ffuf -u https://target.com/FUZZ -w /wordlist/common.txt \
  -e .bak,.old,.inc,.config,.sql,.txt,.zip,.env,.log

# Try common sensitive files directly
curl https://target.com/.env
curl https://target.com/config.inc
curl https://target.com/connection.inc
curl https://target.com/database.bak
curl https://target.com/web.config

# Nikto auto-checks known sensitive files
nikto -h https://target.com
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|`.env` file with credentials/API keys|🔴 Critical|
|`.bak` or `.old` with source code|🔴 Critical|
|`.sql` database dump publicly accessible|🔴 Critical|
|`.inc` file with DB credentials|🔴 Critical|
|Internal `.pdf` or `.docx` exposed|🟠 Medium|
|Archive files with sensitive content|🟠 Medium|

---

_Source: OWASP WSTG v4.2 — Section 4.2.3_