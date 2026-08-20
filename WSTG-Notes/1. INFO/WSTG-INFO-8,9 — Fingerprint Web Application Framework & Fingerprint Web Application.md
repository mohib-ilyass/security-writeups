

> [!info] Summary Most web apps aren't built from scratch — they run on known frameworks (WordPress, phpBB, MediaWiki, etc). **Identifying the framework early** saves huge time during testing.

## 🎯 Objective

Fingerprint the components/frameworks used by the web application.

---

## 🕵️ Where to Look (Black-Box)

|Location|What to Check|
|---|---|
|**HTTP Headers**|`X-Powered-By`, `Server`, `X-Generator`|
|**Cookies**|Framework-specific cookie names|
|**HTML Source**|Comments, meta tags, JS/CSS paths|
|**Files & Folders**|Dirbusting for known paths|
|**File Extensions**|`.php`, `.aspx`, `.jsp`|
|**Error Messages**|Leaked file paths, stack traces|

---

## 📡 HTTP Headers

```
X-Powered-By: Mono
X-Generator: Swiftlet
```

> [!warning] Not always reliable Headers can be disabled or faked ("obfuscated") — e.g. `X-Powered-By: Blood, sweat and tears` 😅 Still — **inspect every header**, generator fields often leak the real framework.

---

## 🍪 Cookies

- e.g. `CAKEPHP` cookie → CakePHP framework
- More **reliable** than headers (devs rarely bother renaming cookies)

> [!example] Common cookie markers
> 
> - `wp-settings` → WordPress
> - `laravel_session` → Laravel
> - `phpbb3_` → phpBB
> - `django` → Django CMS

---

## 📄 HTML Source Code

Look for:

- HTML comments (`<!-- ZK`, `<!-- BC_OBNW -->`)
- `<meta name="generator" content="...">`
- Framework-specific CSS/JS paths
- Script variables

> [!tip] Example `<meta name="generator" content="WordPress 3.9.2" />` → dead giveaway

---

## 📁 Specific Files & Folders

- Technique: **Dirbusting / forced browsing** (brute-force known paths)
- Tools: Burp Suite Intruder
- Watch response codes:
    - `403` → exists, forbidden
    - `302` → redirect (e.g. to login)
    - `200` → found

> [!tip] Quick win Check `robots.txt` first — often leaks app-specific folders for free.

---

## 🧩 File Extensions

|Extension|Tech|
|---|---|
|`.php`|PHP|
|`.aspx`|ASP.NET|
|`.jsp`|Java Server Pages|

---

## ❌ Error Messages

Stack traces / parse errors can reveal file paths like `wp-content/` → confirms **WordPress + PHP**.

---

## 🛠️ Remediation

> [!danger] Security through obscurity ≠ security Hiding headers/cookies/paths only slows down beginners. Better to invest in **awareness + patching**.

---

## 🧰 Tools

- **[[WhatWeb]]** — Ruby-based, uses regex/hashes/GHDB, built into Kali
- **[[Wappalyzer]]** — Browser extension, regex-based, instant visual results

---