# WSTG-ATHN-05 — Testing for Vulnerable Remember Password

**Tags:** #WSTG #Authentication #RememberMe #SessionManagement #BugBounty

---

## 🎯 What This Test Is For

"Remember Me" functionality keeps users logged in for long periods. If implemented incorrectly — credentials or tokens stored insecurely on the client side — attacker who accesses the browser or device can steal credentials without knowing the password.

> 💡 Remember Me = convenience for users, increased attack surface for attackers.

---

## 🔍 What Can Go Wrong

|Issue|Risk|
|---|---|
|Credentials stored in browser storage|Attacker reads localStorage/cookies → gets plain credentials|
|Token never expires|Stolen token valid forever|
|Credentials encoded not encrypted|Base64 decoded easily → plain text credentials|
|Auto-inject credentials|Abused via CSRF or Clickjacking|

---

## 🛠️ How to Test

### Step 1 — Check Browser Storage for Credentials

```
Open DevTools → Application tab → Storage section

Check:
→ localStorage
→ sessionStorage
→ Cookies
→ IndexedDB
→ Cache Storage
```

**What to look for:**

```javascript
// Bad — credentials in localStorage
localStorage.getItem('username')  → "admin"
localStorage.getItem('password')  → "password123"

// Bad — base64 encoded credentials in cookie
Cookie: remember=YWRtaW46cGFzc3dvcmQxMjM=
// Decode: echo "YWRtaW46cGFzc3dvcmQxMjM=" | base64 -d
// Result: admin:password123  ← plain text!

// Good — only server-side token in cookie
Cookie: remember_token=a8f3k2j9x1p0  ← no credentials, just token
```

### Step 2 — Analyze the Remember Me Token

```bash
# Intercept login request with Remember Me checked in Burp
# Find the remember me cookie/token
# Analyze it:

# Is it encoded? → decode it
echo "token_value" | base64 -d

# Is it a JWT? → decode at jwt.io
# Does it contain credentials? → finding

# Check token expiry
# Look for expires= in Set-Cookie header
Set-Cookie: remember=token; expires=Fri, 31 Dec 9999  ← never expires = finding
```

### Step 3 — Check Token Lifetime

```
1. Login with Remember Me checked
2. Note the token/cookie expiry time
3. Wait or manually set date forward
4. Check if token still works after long period

Never expiring token = High severity finding
```

### Step 4 — Test for Clickjacking Abuse

```
If app auto-injects credentials:
→ Check if X-Frame-Options header present
→ If missing → credentials auto-injected in framed page = Clickjacking risk
```

### Step 5 — Test for CSRF Abuse

```
If app auto-injects credentials into forms:
→ Check if CSRF token present on forms
→ If missing → attacker can create malicious page that auto-submits with victim credentials
```

---

## 🔎 What to Check in Burp

```
1. Login with Remember Me → intercept response
2. Find Set-Cookie header → analyze cookie value
3. Decode if base64/encoded
4. Check for credentials in cookie value
5. Check Secure and HttpOnly flags on cookie
6. Check expiry time

Bad cookie:
Set-Cookie: remember=admin:password123; path=/
← credentials in plain text, no Secure, no HttpOnly, no expiry

Good cookie:
Set-Cookie: remember_token=x8k2p9q1; path=/; Secure; HttpOnly; expires=Thu, 01 Jan 2026
← only token, Secure, HttpOnly, has expiry
```

---

## 💡 Bug Bounty Relevance

| Finding                                             | Severity       |
| --------------------------------------------------- | -------------- |
| Credentials stored in plain text in browser storage | 🔴 Critical    |
| Credentials base64 encoded in cookie                | 🔴 Critical    |
| Remember Me token never expires                     | 🟠 High        |
| Token stored without Secure/HttpOnly flags          | 🟠 Medium-High |
| Auto-inject credentials vulnerable to CSRF          | 🟠 Medium-High |
| Auto-inject credentials vulnerable to Clickjacking  | 🟠 Medium      |

---

## ✅ What Secure Implementation Looks Like

```
✅ No credentials stored client-side — server generates token only
✅ Token is random, unpredictable, server-side generated
✅ Token has reasonable expiry — 30 days max
✅ Cookie has Secure + HttpOnly attributes
✅ Token invalidated on logout
✅ CSRF protection on all forms
✅ X-Frame-Options header present
```

---

## ⚡ Quick Test Checklist

```
1. Login with Remember Me → check localStorage, sessionStorage, cookies
2. Decode any encoded values → look for credentials
3. Check cookie expiry → never expiring?
4. Check Secure + HttpOnly on remember me cookie
5. Check X-Frame-Options header
6. Check CSRF token on forms with auto-inject
```

---

_Source: OWASP WSTG v4.2 — Section 4.4.5_