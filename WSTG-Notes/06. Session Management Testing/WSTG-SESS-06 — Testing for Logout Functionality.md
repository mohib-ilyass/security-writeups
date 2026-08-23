## 🎯 What This Test Is For

Logging out should mean the session is genuinely DEAD — not just hidden from the UI. Weak logout implementations let a session keep working after the user thinks they've logged out, which extends the window for XSS/CSRF/session-hijacking attacks to still succeed. Goal is to **confirm logout actually kills the session, both client-side AND server-side, and that timeout/SSO edge cases are handled too.**

> 🔥 A logout button that only clears the cookie client-side, while the server still honors the OLD cookie, is basically decorative — the "old" session is still fully alive for anyone who captured it.

---

## 🧩 3 Required Components of Secure Logout

```
1️⃣ Visible, accessible UI control to manually log out
2️⃣ Automatic session timeout after inactivity
3️⃣ Proper SERVER-SIDE invalidation of session state (not just client-side)
```

## Missing #3 is the most common and most dangerous mistake.

## 🕵️ Test 1 — Logout UI Quality

Just walk through the app like a real user trying to log out:

```
✅ Is a logout button present on EVERY page (not just the dashboard)?
✅ Is it quickly/easily identifiable, not buried in a menu?
✅ Is it visible WITHOUT scrolling after page load?
✅ Ideally fixed in the viewport (doesn't disappear when scrolling content)
```

> Not a security bug in the strict sense, but a real usability/security finding — users who can't find logout won't use it, leaving sessions alive longer than intended (especially on shared/public computers).

---

## 🕵️ Test 2 — Server-Side Session Termination (the real test)

```
1. Log in, capture/note the current session cookie value

2. Click logout, observe what happens to the cookie:
   - Is it cleared? Set to a new/blank value? Left unchanged?

3. Try navigating to an authenticated-only page:
   - Use the browser's Back button
   - If a CACHED version loads, force a RELOAD (not just back)
   - Does authenticated content still render?

4. THE KEY TEST — restore the OLD (pre-logout) cookie value manually
   (via Burp/proxy or browser devtools), then reload an authenticated page
   → Does the OLD session still work, even though you "logged out"?
```

> 🚩 If restoring the old cookie value still grants access to authenticated pages, **the server never actually invalidated the session** — logout only cleared the client-side value, which is trivially bypassed by anyone who captured the cookie beforehand (XSS, MITM, shared device, etc.)

```
5. Repeat this test on MULTIPLE security-critical pages, not just one
   → session termination enforcement can be inconsistent across
     different parts of the same app
```

**Expected secure behavior:**

```
✅ NO authenticated data should be visible after logout, under ANY
   cookie-restoration trick
✅ Ideally: app redirects to login/public page automatically when the
   (now-invalid) session is used
✅ Good practice (not strictly required): logout also issues a
   completely NEW session cookie value for any subsequent activity
```

---

## 🕵️ Test 3 — Session Timeout (Inactivity)

```
1. Log in, then wait — perform a request at increasing delay intervals
   (e.g. try again after 5 min, 10 min, 15 min, 30 min...)

2. Find the point where the session is no longer accepted
   → that delay ≈ the actual session timeout value

3. Apply the SAME server-side termination tests from Test 2 here too:
   → does an inactivity-triggered logout ALSO properly invalidate the
     session server-side? Or does restoring the old cookie still work?
```

**What's a "reasonable" timeout?** Depends entirely on context:

```
🏦 Banking app        → 15 minutes or less is reasonable
📖 Wiki/forum/blog     → 1+ hour is acceptable (frequent re-login = annoying UX)
```

> Flag EITHER extreme: excessively long timeouts on sensitive apps, or ridiculously short ones that suggest a coding mistake rather than a deliberate security choice.

---

## 🕵️ Test 4 — Single Sign-On (SSO) / Single Sign-Off

Logout gets more complicated when a Single Sign-On system is involved — logging out of ONE place doesn't always log out of everything.

```
1. Log out of the TESTED APPLICATION specifically
2. Check: is there a central SSO portal/directory the user could use
   to silently log back in WITHOUT re-entering credentials?
3. Try re-visiting an entry-point URL for the app after logout
   → does it require fresh authentication, or does SSO silently
     re-authenticate you?

4. Now test it the OTHER direction:
   Stay logged into the tested app, but log OUT of the SSO system itself
5. Try accessing an authenticated area of the tested app
   → does the app's session ALSO die, or does it keep working
     independently of the SSO logout?
```

**Expected secure behavior — "Single Sign-Off":**

```
✅ Logging out ANYWHERE in the SSO ecosystem (the app OR the SSO
   portal itself) should terminate ALL connected sessions globally
✅ Any subsequent access attempt (app or portal) should require a
   fresh, full authentication
```

> 🚩 A very common real-world gap: individual apps behind SSO log out locally, but never actually notify/sync with the SSO system, leaving a live authenticated session sitting there.

---

## 🛠️ Full Test Checklist

```bash
# 1. Capture session cookie before logout
curl -c cookies.txt -X POST https://target.com/login -d "user=test&pass=test"

# 2. Trigger logout
curl -b cookies.txt https://target.com/logout

# 3. Try authenticated page with the OLD cookie value restored
curl -b cookies.txt https://target.com/account/dashboard
# → does this STILL return authenticated content?

# 4. Test session timeout at increasing delays
sleep 900  # 15 min
curl -b cookies.txt https://target.com/account/dashboard

# 5. SSO-specific: log out of app, try re-entering via SSO portal URL
curl -b sso_cookies.txt https://target.com/app-entry-point

# 6. SSO-specific: log out of SSO ONLY, try app's authenticated page
curl -b app_cookies.txt https://target.com/account/dashboard
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Old session cookie still valid/usable after logout (no server-side invalidation)|🔴 Critical|
|Session remains active indefinitely — no timeout enforced at all|🟠 High|
|SSO logout doesn't terminate individual connected app sessions|🟠 High|
|App logout doesn't terminate the SSO-level session (silent re-login possible)|🟠 High|
|Logout button hard to find / inconsistent across pages (UX issue)|🟢 Low / informational|
|Session properly invalidated server-side, reasonable timeout, full SSO sign-off|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Log out, then restore the OLD session cookie manually — does it still work?
- Check every page for a visible, working logout button
- Wait varying amounts of time, test if session times out appropriately
- If SSO is involved: log out of app only, try silent re-login via SSO portal
- If SSO is involved: log out of SSO only, check if app session still works
```

---

## 🔧 Remediation

- Invalidate the session **server-side** on logout — don't just clear the client-side cookie
- Redirect to a public/login page automatically when an invalidated session is reused
- Issue a completely new session identifier for any future activity after logout (best practice)
- Implement a reasonable, context-appropriate inactivity timeout with proper server-side enforcement
- In SSO environments, implement true Single Sign-Off — logout at any point should propagate and terminate all connected sessions

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-06_