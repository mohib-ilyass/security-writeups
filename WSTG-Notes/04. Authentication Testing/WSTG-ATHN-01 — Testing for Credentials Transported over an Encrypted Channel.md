## 🎯 What This Test Is For

Checks that **every** exchange of credentials (login, session tokens, password resets, account edits) actually travels over **HTTPS**, never plain HTTP. If any of it leaks over HTTP, anyone sniffing the network can grab it in plaintext.

> 🔥 A site being "HTTPS" overall doesn't mean it's safe — one forgotten HTTP endpoint that still accepts a login POST is enough to leak every credential sent to it.

---

## 🔑 4 Moments Where Credentials Travel

```
1️⃣ Client → Server   : login credentials sent to authenticate
2️⃣ Server → Client   : session token issued after successful login
3️⃣ Client → Server   : session token sent on every subsequent request
4️⃣ Client → Server   : password reset / forgot-password token
```

### Each one needs to be checked separately — a site can get login right but leak the session token later.

## ⚠️ Important Caveat

### Encrypted ≠ automatically safe. HTTPS being present doesn't mean the **strength** of the encryption is good — that's a separate check (see WSTG-CRYP: _Testing for Weak Transport Layer Security_). This test only confirms **whether** encryption is used at all, not how strong it is.

## 🕵️ How to Test

### Setup

```
1. Start a traffic capture tool:
   - Browser DevTools (Network tab)
   - Burp Suite / OWASP ZAP proxy

2. DISABLE "force HTTPS" browser features/extensions
   (e.g. HTTPS Everywhere) — they'll silently redirect your HTTP
   test attempts to HTTPS, hiding the real vulnerability
```

### Test 1 — Login Page

```
1. Find the login URL, try forcing it to HTTP:
   https://target.com/login  →  http://target.com/login

2. Attempt to log in while forcing HTTP

3. Check the actual request that fires:
```

✅ **Pass** — request goes out as HTTPS regardless:

```
Request URL: https://www.example.org/j_acegi_security_check
Method: POST
POST data: j_username=userabc&j_password=My-Password
Set-Cookie: JSESSIONID=...; Secure; HttpOnly
```

❌ **Fail** — credentials sent in plaintext over HTTP:

```
Request URL: http://www.example.org/j_acegi_security_check
POST data: j_username=userabc&j_password=My-Password
```

> Also check: does the session cookie have the **`Secure`** attribute? Without it, the cookie can still be sent over HTTP later even if login itself was HTTPS.

---

### Test 2 — Account Creation

```
Force browse: http://target.com/createAccount
Submit the registration form while forced to HTTP
```

✅ Pass — form still submits via HTTPS even after forcing HTTP navigation ❌ Fail — POST data exposes new account details in plaintext:

```
Request URL: http://www.example.org/securityRealm/createAccount
POST data: username=user456&password1=My-Password&password2=My-Password
```

> Real example from WSTG: a Jenkins install exposed **username, full name, and password** in plaintext POST data on the HTTP version of its account creation page.

---

### Test 3 — Password Reset / Change Password / Third-Party Auth

Check every credential-related flow, not just login:

```
🔁 Forgot password form
🔁 Change password / edit credentials form
🔁 Third-party auth handoffs (e.g. payment provider login)
```

## Same method: force HTTP, submit, inspect the actual request that fires.

### Test 4 — Session Token Exposure While Browsing (Logged In)

After logging in, browse the ENTIRE app — including public pages that don't require login — and force-browse the HTTP versions too. ✅ Pass — session cookie only ever sent over HTTPS:

```
Request URL: https://www.example.org/
Cookie: JSESSIONID=...
```

❌ Fail — session token leaks over an HTTP request anywhere on the site:

```
Request URL: http://www.example.org/
Cookie: JSESSIONID.c1e7b45b=node01warjbpki6...
```

> This is sneaky — even if login is perfectly secured, a single forgotten HTTP page elsewhere on the site can leak the live session cookie to anyone sniffing traffic.

---

## 🔎 What to Look for in Captured Traffic

```
🔑 Passwords/passphrases  → usually in POST body
🔑 Session tokens          → usually in Set-Cookie / Cookie headers
🔑 Password reset codes    → usually in URL params or POST body
```

## For each one found → confirm: **was this request HTTPS or HTTP?**

## 🛠️ Full Test Checklist

```bash
# 1. Capture traffic with Burp/ZAP or browser DevTools

# 2. Try forcing HTTP on each sensitive flow:
http://target.com/login
http://target.com/register  (or /createAccount)
http://target.com/forgot-password
http://target.com/change-password

# 3. For each, check the ACTUAL request fired (not just the URL bar):
#    - Is it https:// or http://?
#    - Does POST data contain plaintext credentials?
#    - Does Set-Cookie include the Secure attribute?

# 4. Browse the whole site while logged in, forcing HTTP versions
#    of pages — check if Cookie header (session token) still gets sent

# 5. Disable "HTTPS Everywhere" / browser auto-upgrade features first,
#    or you'll get false negatives (browser silently fixes it for you)
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Login credentials sent in plaintext over HTTP|🔴 Critical|
|Session token transmitted over HTTP anywhere on the site|🔴 Critical|
|Password reset token/code sent over HTTP|🔴 Critical|
|Account creation exposes credentials over HTTP|🟠 High|
|Session cookie missing `Secure` attribute (even if login itself is HTTPS)|🟠 High|
|Everything correctly enforced as HTTPS, HSTS in place|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Force http:// on login, register, forgot-password, change-password
- Check Set-Cookie headers for the Secure attribute
- Browse while logged in, force-browsing HTTP pages — watch if Cookie leaks
- Turn OFF HTTPS-forcing browser extensions before testing
```

---

## 🔧 Remediation

- Serve the **entire site** over HTTPS, not just login/checkout pages
- Implement **HSTS** and redirect all HTTP → HTTPS automatically
- Always set the `Secure` attribute on session cookies
- If full HTTPS migration is difficult short-term, prioritize it for all credential-handling flows first, then expand site-wide
- Use Let's Encrypt or another free CA if certificate cost is a blocker

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-01_