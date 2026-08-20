## 🎯 What This Test Is For

Browsers store data for two reasons: **caching** (performance) and **history** (convenience, back button). If an app displays sensitive data (address, card number, SSN, username) and doesn't explicitly tell the browser NOT to store it, that data sits on disk or in history — retrievable even **after logout**, or by anyone with physical/local access to that machine. Goal is to **check if sensitive pages properly forbid caching/history retention.**

> 🔥 Log out, hit the Back button — if the last page you saw with your credit card number still renders, the app never told the browser to forget it.

---

## 🧩 Two Separate (but Related) Weaknesses

```
1️⃣ Browser HISTORY  → the Back button — separate mechanism from cache
2️⃣ Browser CACHE     → files actually stored on disk for performance
```

## Both can leak the same sensitive data, but they're controlled differently and need separate checks.

## 🕵️ Test 1 — Browser History (Back Button)

```
1. Log in, navigate to a page showing sensitive info (address, card, SSN, etc.)
2. Log out completely
3. Press the browser's Back button
4. Does the sensitive page render again while unauthenticated?
```

> ⚠️ Important distinction: if Back shows the OLD page but doesn't let you click into NEW pages/actions, that's a **history** issue, not an auth bypass — but it's still a real finding if sensitive data is exposed. **Doesn't require login at all to matter:**

```
Example: a newsletter signup form asks for an email address
→ if that page is cached/history-retrievable, the email is exposed too
```

**Fix for this specific issue:**

```
- Serve the page over HTTPS
- Set: Cache-Control: must-revalidate
```

---

## 🕵️ Test 2 — Browser Cache (Files on Disk)

Use a proxy (ZAP/Burp) to inspect response headers on every page containing sensitive data.

### ✅ Headers that SHOULD be present on sensitive pages

```
Cache-Control: no-cache, no-store
Expires: 0 
Pragma: no-cache
```

**More robust version (also blocks proxy/CDN caching):**

```
Cache-Control: no-cache, no-store, must-revalidate, max-age=0, s-maxage=0
```

**Legacy fallback headers (older HTTP/clients):**

```
HTTP/1.1: Cache-Control: no-cache
HTTP/1.0: Pragma: no-cache
           Expires: 0 (or a clearly past date)
```

### 🚩 What to Flag

```
❌ Page shows credit card / SSN / personal info
❌ Response headers missing no-cache / no-store directives
→ = sensitive data WILL be written to disk cache
```

---

## 🔍 Confirming the Leak — Check Actual Disk Cache

If headers are missing, verify the data is really cached by checking browser cache storage directly:

```
🦊 Firefox:
   Unix/Linux: ~/.cache/mozilla/firefox/
   Windows:    C:\Users\<user>\AppData\Local\Mozilla\Firefox\Profiles\<id>\Cache2\

🌐 Internet Explorer:
   C:\Users\<user>\AppData\Local\Microsoft\Windows\INetCache\

🟢 Chrome:
   Windows:     C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Cache
   Unix/Linux:  ~/.cache/google-chrome
```

**Easier ways to inspect cache:**

```
Firefox → about:cache   (built-in cache viewer)
DevTools → Network tab → check "disable cache" OFF, inspect cached responses
Browser extensions for Chrome/Edge that expose cache contents
```

---

## 📱 Don't Forget Mobile Browsers

Caching behavior can differ completely on mobile browsers vs desktop.

```
1. Start a FRESH session with cleared cache
2. Use Chrome DevTools "Device Mode" or Firefox "Responsive Design Mode"
3. Or set a mobile User-Agent string in Burp/ZAP when spidering
   → compare caching headers returned for mobile UA vs desktop UA
```

---

## ⚪ Gray-Box Testing

## Same method as black-box (headers/HTML are always visible), but with valid credentials you can now reach and test **authenticated, sensitive pages** that a black-box tester might not be able to access at all (account dashboards, payment pages, profile/PII pages).

## 🛠️ Full Test Checklist

```bash
# 1. Identify all pages displaying sensitive data
# → profile, checkout, payment, account settings, PII forms

# 2. Check response headers on each with curl or Burp
curl -I https://target.com/account/profile

# Look specifically for:
Cache-Control: no-cache, no-store
Expires: 0
Pragma: no-cache

# 3. Manual back-button test
# → view sensitive page → log out → press Back → does it render?

# 4. Physically check browser cache directory for leaked content
ls ~/.cache/mozilla/firefox/*/cache2/entries/

# 5. Re-test with a mobile User-Agent (Burp/ZAP UA override)

# 6. Repeat for every distinct sensitive page — headers are often
#    inconsistent across different routes in the same app
```

---

## 💡 Bug Bounty Relevance

| Finding                                                                   | Severity         |
| ------------------------------------------------------------------------- | ---------------- |
| Payment/financial data page missing no-store, retrievable from disk cache | 🟠 High          |
| PII (SSN, address, etc.) accessible via Back button after logout          | 🟠 High          |
| Session/account pages cacheable, retrievable on shared/public computers   | 🟠 High          |
| Low-sensitivity page (e.g. newsletter form) missing cache headers         | 🟡 Low-Medium    |
| Mobile browser leaks cache headers not present on desktop version         | 🟡 Medium        |
| All sensitive pages properly enforce no-cache/no-store, HTTPS-only        | ✅ Not vulnerable |

---

## ⚡ Quick Wins — Always Try First

```
curl -I https://target.com/account    ← check Cache-Control headers
View sensitive page → log out → press Back button
about:cache (Firefox)                   ← check what's actually stored
Re-test key pages with a mobile User-Agent
```

---

## 🔧 Remediation

- On every page displaying sensitive data, set:

```
Cache-Control: no-cache, no-store, must-revalidate, max-age=0, s-maxage=0
Pragma: no-cache
Expires: 0
```

- Always serve sensitive pages over HTTPS
- Test caching behavior separately for desktop AND mobile browsers
- Don't assume "authenticated" pages are automatically excluded from caching — headers must be explicit

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-06_