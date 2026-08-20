# 🔍 WSTG-INFO-01 — Search Engine Discovery

**Tags:** #WSTG #Recon #InformationGathering #Dorking

---

## 🎯 What This Test Is For

Find sensitive information about a target that is **publicly exposed** — either directly on their site or indirectly through third-party sources — using search engines.

---

## 🕵️ What to Look For

- Network diagrams and configs
- Admin emails and archived posts
- Login procedures and username formats
- Usernames, passwords, private keys
- Cloud/third-party config files
- Revealing error messages
- Dev, test, UAT, staging versions of the site

---

## 🔧 Search Engines to Use

|Engine|Why Useful|
|---|---|
|**Google**|Best overall + supports dorks|
|**Bing**|Different index, different results|
|**Shodan**|Internet-connected devices & services|
|**Wayback Machine**|Old/deleted content|
|**DuckDuckGo**|Privacy-focused, good syntax support|

> ⚠️ Never use just one engine — different engines = different results

---

## ⚡ Key Search Operators

|Operator|What It Does|Example|
|---|---|---|
|`site:`|Limit to one domain|`site:target.com`|
|`inurl:`|Keyword must be in URL|`inurl:admin site:target.com`|
|`intitle:`|Keyword in page title|`intitle:login site:target.com`|
|`intext:`|Keyword in page body|`intext:password site:target.com`|
|`filetype:`|Specific file type only|`filetype:pdf site:target.com`|
|`cache:`|View cached version|`cache:target.com`|

---

## 💣 Google Dorking

Chaining operators to find sensitive files = **Google Dorking**

**Useful dork examples:**

```
filetype:env site:target.com
filetype:sql site:target.com
inurl:config site:target.com
intitle:"index of" site:target.com
intext:"password" filetype:log site:target.com
```

> 📚 Resource: **Google Hacking Database (GHDB)** — ready-made dorks by category

**GHDB Categories worth checking:**

- Files containing passwords
- Sensitive directories
- Error messages
- Vulnerable files/servers

---

## 🔁 How to Apply on a Target

1. Start with `site:target.com` — see what's indexed
2. Use `cache:target.com` — check for old/deleted content
3. Run dorks for sensitive files — env, sql, log, config
4. Check Wayback Machine for old versions
5. Search Shodan for exposed devices/services
6. Search on Bing separately — different results than Google

---

## 💡 Quick Reminder

> robots.txt tells search engines what NOT to crawl — but it's public. Always check `site:target.com/robots.txt` — it often reveals hidden directories the owner didn't want indexed.

---

_Source: OWASP WSTG v4.2 — Section 4.1.1_