## 🎯 What This Test Is For

Cookies are the most common way apps track session state — but by default they're wide open. **Attributes** and **prefixes** are how you lock a cookie down (limit who can read it, where it's sent, and over what channel). Goal is to **check that every sensitive cookie has the right attributes set — not just Secure, but the full set.**

> 🔥 A missing HttpOnly flag turns a simple XSS into full session hijacking. A missing SameSite turns it into a CSRF gift.

---

## 🧩 5 Cookie Attributes to Check

---

### 1️⃣ Secure Attribute

```
Set-Cookie: session=abc123; Secure
```

```
✅ Cookie ONLY sent over HTTPS
❌ Missing → cookie can leak if attacker forces/tricks a plain HTTP request
   (e.g. via a mixed-content page or forced downgrade)
```

---

### 2️⃣ HttpOnly Attribute

```
Set-Cookie: session=abc123; HttpOnly
```

```
✅ Cookie NOT accessible via JavaScript (document.cookie)
❌ Missing → an XSS bug can directly STEAL the session cookie
```

> ⚠️ Doesn't stop XSS entirely — attacker can still fire requests AS the user via the browser — but it stops the cookie itself from being exfiltrated/read.

---

### 3️⃣ Domain Attribute

Controls WHICH domains/subdomains the cookie gets sent to.

```
No domain set → defaults to the exact host that issued it
  app.mydomain.com → cookie only sent back to app.mydomain.com
                       (and ITS subdomains, e.g. hacker.app.mydomain.com)

Domain=mydomain.com (loosened) → cookie sent to:
  app.mydomain.com
  bank.mydomain.com
  hacker.app.mydomain.com   ← any subdomain, including attacker-controlled ones!
```

> 🚩 **Too-loose domain scope + a vulnerable subdomain anywhere** = that subdomain can harvest session cookies for the WHOLE domain, including sensitive apps like `bank.mydomain.com`.

```
Test: check the Domain value in Set-Cookie
→ is it broader than it needs to be?
→ is there a known weak/forgotten subdomain in scope? (ties into
  Subdomain Takeover, WSTG-CONF-10)
```

---

### 4️⃣ Path Attribute

Controls WHICH paths on the domain the cookie is sent to.

```
Path=/            → cookie sent to EVERY app under this domain
Path=/bank          → only sent to /bank/*
Path=/docs/admin      → only sent to /docs/admin/*
```

> 🚩 If multiple apps share one server (`/bank`, `/private`, `/docs`) and Path is left as `/`, a bug in ANY one of them can leak cookies meant for the others.

```
Test: check the Path value
→ is it scoped as tightly as the app's actual structure allows?
```

---

### 5️⃣ Expires Attribute

```
No Expires → session cookie, deleted when browser closes
Expires=<future date> → persistent cookie, survives browser restarts
Expires=<past date> → forces the browser to delete the cookie NOW
```

```
Test: for session/auth cookies —
→ are they persistent when they SHOULD be session-only (transient)?
→ is the expiry window unreasonably long for a sensitive cookie?
```

---

### 6️⃣ SameSite Attribute

Controls whether the cookie is sent on CROSS-SITE requests — big factor in CSRF risk.

```
Strict → cookie NEVER sent on cross-site requests, not even top-level nav
         (most secure, but can force re-login when arriving via an
          external link/email — UX tradeoff)

Lax   → cookie sent on top-level navigation from another site (e.g.
         clicking a link), but NOT on background/cross-site POSTs
         (most browsers' DEFAULT — balances security + usability)

None  → cookie sent on ALL cross-site requests — MUST be paired with
         Secure, or the browser will reject it
         (SameSite=None; Secure — normal legacy behavior, explicitly
          opted into)
```

```
Test: check SameSite value on session/auth cookies
→ is it missing entirely? (relies on browser default = risky to assume)
→ is None used WITHOUT Secure? (browser should reject it, verify it does)
→ for CSRF-sensitive actions, is Strict/Lax actually appropriate here?
```

---

## 🧩 Cookie Prefixes (Extra Integrity Guarantee)

Cookies can't natively prove their own attributes were set correctly — prefixes fix this by baking a guarantee INTO the cookie name itself.

### `__Host-` Prefix (strictest)

Requires ALL of:

```
1. Secure attribute set
2. Set from a secure origin (HTTPS)
3. NO Domain attribute at all (locked to the exact host)
4. Path=/ required
```

```
✅ Accepted: Set-Cookie: __Host-SID=12345; Secure; Path=/
❌ Rejected: Set-Cookie: __Host-SID=12345
❌ Rejected: Set-Cookie: __Host-SID=12345; Secure
❌ Rejected: Set-Cookie: __Host-SID=12345; Domain=site.example
❌ Rejected: Set-Cookie: __Host-SID=12345; Domain=site.example; Path=/
```

> If a cookie's name starts with `__Host-` but any of the above rules are violated, the browser **REJECTS the cookie outright** — a nice built-in enforcement mechanism to test against.

### `__Secure-` Prefix (less strict)

Requires:

```
1. Secure attribute set
2. Set from a secure origin (HTTPS)
```

## (No Domain/Path restriction, unlike `__Host-`)

## 🕵️ How to Test

```
1. Use an intercepting proxy (Burp/ZAP) or check the browser's cookie jar
2. For EVERY cookie the app sets, note:
   - Secure?    Y/N
   - HttpOnly?  Y/N
   - Domain     (how broad?)
   - Path        (how broad?)
   - Expires     (session or persistent? how long?)
   - SameSite    (Strict / Lax / None+Secure / missing?)
   - Prefix      (__Host- / __Secure- / none?)

3. Flag any SENSITIVE cookie (session, auth token) missing:
   - Secure
   - HttpOnly
   - Reasonable SameSite value
   - Tightly scoped Domain/Path

4. Try setting __Host- or __Secure- prefixed cookies WITHOUT meeting
   the requirements — confirm the browser rejects them (sanity check
   the app isn't relying on a broken/non-compliant implementation)
```

---

## 🏆 The "Gold Standard" Cookie

```
Set-Cookie: __Host-SID=<session token>; path=/; Secure; HttpOnly; SameSite=Strict
```

This combo:

- Locks the cookie to the exact host (no subdomain leakage)
- HTTPS-only
- Invisible to JS
- Never sent cross-site

---

## 🛠️ Full Test Checklist

```bash
# 1. Capture all Set-Cookie headers across the app
curl -I https://target.com/login

# 2. Check attributes on every cookie
curl -I https://target.com/ | grep -i "set-cookie"

# 3. Check if Domain is scoped broader than necessary
# → look for Domain=.example.com instead of exact host

# 4. Check if Path=/ is used when the app is one of several under the domain

# 5. Check SameSite value — flag missing or None without Secure

# 6. Check for __Host-/__Secure- prefix usage on session cookies

# 7. Confirm cookie isn't sent over a forced HTTP downgrade
curl -I http://target.com/ -b "session=<captured_value>"

# 8. Confirm cookie isn't readable via JS (if HttpOnly claimed)
# → in browser console: document.cookie
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Session cookie missing HttpOnly (XSS → cookie theft)|🟠 High|
|Session cookie missing Secure (leak over HTTP)|🟠 High|
|SameSite=None without Secure on session cookie|🟠 High|
|Session cookie missing SameSite entirely on a CSRF-sensitive app|🟡 Medium|
|Domain attribute overly broad, vulnerable subdomain in scope|🟠 High|
|Path=/ shared across multiple sensitive apps on same server|🟡 Medium|
|Persistent cookie used for session token with excessive Expires window|🟡 Medium|
|Full "gold standard" config used (__Host-, Secure, HttpOnly, SameSite=Strict)|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
curl -I https://target.com/login | grep -i set-cookie
→ check for: Secure, HttpOnly, SameSite, Domain scope, Path scope

document.cookie   (in browser console — should NOT show HttpOnly cookies)

Check if session cookie survives being sent over http:// manually
```

---

## 🔧 Remediation

- Use the full secure combo for session/auth cookies: `__Host-<name>=<value>; Path=/; Secure; HttpOnly; SameSite=Strict`
- Scope Domain and Path as tightly as the app's actual architecture allows
- Never rely on browser SameSite defaults — set it explicitly
- If `SameSite=None` is required (cross-site use case), always pair it with `Secure`
- Use `__Host-` prefix wherever possible for maximum built-in enforcement

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-02_