## 🎯 What This Test Is For

**HSTS** is a response header that tells the browser: _"Never talk to this domain over plain HTTP — HTTPS only, always."_ Once set, the browser auto-upgrades every request and **blocks users from clicking through certificate warnings.** Goal is to **check if the header exists and is configured properly.**

> 🚨 No HSTS = downgrade attacks, MITM sniffing, and users accidentally leaking data over plain HTTP.

---

## 🧩 The Header

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

### 3 Directives

|Directive|Purpose|
|---|---|
|`max-age`|Seconds the browser should force HTTPS for (e.g. `31536000` = 1 year)|
|`includeSubDomains`|Applies the rule to **all subdomains** too, not just the main domain|
|`preload` _(unofficial)_|Marks domain for browser-baked-in preload lists — HTTPS enforced **before first visit ever happens**|

---

## ⚠️ What Happens Without It

- 🕵️ **Sniffing** — attacker on the network reads traffic sent over unencrypted HTTP
- 🎭 **MITM via cert tricks** — browser lets user click past invalid/untrusted cert warnings
- ⌨️ **Human error** — user types `http://` instead of `https://`, or clicks an old HTTP link → request goes out unencrypted before any redirect can save it

---

## 🕵️ How to Test

### Quick check with curl

```bash
curl -s -D- https://target.com | grep -i strict
```

Expected output:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

### Via Burp Suite / intercepting proxy

1. Browse to the HTTPS site with proxy running
2. Check response headers for `Strict-Transport-Security`
3. Confirm `max-age` value is meaningfully long (not `0` or a few seconds)

---

## 🔍 What to Actually Check

```
✅ Header exists at all
✅ max-age is a strong value (1 year = 31536000 recommended)
✅ includeSubDomains present — protects subdomains too
✅ preload set (bonus) — check hstspreload.org
❌ HTTP (not HTTPS) endpoint — does it redirect to HTTPS at all?
❌ max-age=0 — this actually DISABLES HSTS, not enables it
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Check header presence on HTTPS
curl -s -D- https://target.com | grep -i strict

# 2. Check if HTTP even redirects to HTTPS
curl -s -D- http://target.com | grep -i location

# 3. Check subdomains for HSTS coverage
curl -s -D- https://sub.target.com | grep -i strict

# 4. Verify preload list status
# → visit https://hstspreload.org and search the domain

# 5. Check max-age value isn't trivially small
curl -s -D- https://target.com | grep -i "max-age"
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|No HSTS header at all on HTTPS site|🟠 Medium|
|HSTS present but `max-age` very low (e.g. seconds)|🟡 Low-Medium|
|HSTS present without `includeSubDomains` and subdomains serve sensitive data|🟡 Low-Medium|
|HTTP version doesn't even redirect to HTTPS|🟠 Medium-High|
|Header present, strong `max-age`, `includeSubDomains`, on preload list|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
curl -s -D- https://target.com | grep -i strict
curl -s -D- http://target.com | grep -i location
hstspreload.org  ← check preload status
```

---

_Source: OWASP WSTG v4.2 — WSTG-CONF-07_