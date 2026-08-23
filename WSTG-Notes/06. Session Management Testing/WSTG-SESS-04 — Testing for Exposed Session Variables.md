## 🎯 What This Test Is For

Session tokens are the "keys" to a user's identity — if they leak ANYWHERE in transit (unencrypted request, browser/proxy cache, a GET URL logged somewhere), an attacker can grab and reuse them to fully impersonate the victim. This test focuses specifically on **transport security of the session token itself** — separate from whether the token's VALUE is cryptographically strong (that's WSTG-SESS-01).

> 🔥 A perfectly random, unforgeable session token is still worthless if it leaks in a proxy log, browser cache, or plaintext HTTP request.

---

## 🧩 3 Angles of This Test

```
1️⃣ Encryption & Reuse — is the token ALWAYS sent over HTTPS? Does login issue a fresh one?
2️⃣ Proxies & Caching — can the token get cached/stored anywhere it shouldn't?
3️⃣ GET vs POST — does the token leak into logs via URL parameters?
```

---

## 🕵️ Test 1 — Encryption & Token Reuse

```
1. Interact with the app normally, watch every request/response
   carrying the session token (cookie, hidden field, URL param)

2. Force the protocol to HTTP where possible:
   https://target.com/page  →  http://target.com/page
   → does the token still get sent, now unencrypted?

3. Modify form POST targets from https:// to http:// manually
   → does the app still submit the token over the insecure version?

4. Check: does the app use a DIFFERENT session ID for any
   "unauthenticated but tracked" areas vs the secure/authenticated area?
   (e.g. tracking anonymous downloads vs a logged-in session)
   → mixing these is dangerous: the "weak" tracking ID and the "strong"
     authenticated ID should NEVER be the same value
```

**What a properly secured app does on every successful login:**

```
✅ Issues a DIFFERENT session token (see also: Session Fixation, SESS-03)
✅ Sends that token ONLY over an encrypted channel, every single request
```

---

## 🕵️ Test 2 — Proxy & Caching Exposure

Corporate/ISP proxies, shared computers, and local disk caches can all retain a session ID if the app doesn't explicitly forbid it.

### Headers to check on EVERY request/response carrying a session ID

```
✅ Cache-Control: no-cache          → proxy must not reuse the data
⚠️ Cache-Control: private            → NOT good enough alone — a
    non-shared proxy can still cache it (risky on shared/public machines)
✅ Cache-Control: max-age=0
✅ Expires: 0
```

> ⚠️ HTTP/1.0 caches **don't understand** `Cache-Control: no-cache` at all — that's why `Expires: 0` and `max-age=0` are needed as a legacy fallback too.

```
Test: for every request/response where the session token is present,
check ALL of the above directives are consistently applied — not just
on the login page, but on every subsequent authenticated request.
```

---

## 🕵️ Test 3 — GET vs POST Exposure

Session IDs should never travel via GET — GET requests get logged everywhere:

```
🚩 Proxy logs
🚩 Firewall logs
🚩 Browser history
🚩 Referer headers sent to third-party sites
🚩 Trivially shareable/craftable as a malicious link (great for XSS delivery)
```

### The Login-via-GET Test

Take a normal login POST:

```
POST /login.asp HTTP/1.1
Host: owaspapp.com
Cookie: ASPSESSIONIDABCDEFG=ASKLJDLKJRELKHJG

Login=Username&password=Password&SessionID=12345678
```

Try submitting the SAME data as a GET instead:

```
http://owaspapp.com/login.asp?Login=Username&password=Password&SessionID=12345678
```

> 🚩 If this GET request ALSO works and logs you in — the server-side code isn't actually restricting itself to POST-only handling. This is a real, testable server-side flaw, not just a theoretical risk.

```
Test: for EVERY POST endpoint that carries a session ID or credentials,
try replaying the exact same parameters as a GET request.
→ does the server accept it anyway?
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Force HTTPS pages to HTTP, check if session token still transmits
curl -i http://target.com/dashboard -b "session=<captured_token>"

# 2. Check cache-control headers on every response carrying the token
curl -i https://target.com/dashboard -b "session=<token>" | grep -i "cache-control\|expires\|pragma"

# 3. Try converting a login POST into an equivalent GET request
curl -i "https://target.com/login.asp?Login=user&password=pass&SessionID=12345678"

# 4. Check if session token appears in the URL anywhere in the app
# (bookmarks, shared links, redirect chains)
grep -i "sessionid=\|sid=\|token=" <(curl -s https://target.com/)

# 5. Confirm a NEW session token is issued after login (ties to SESS-03)
# capture token before login, compare to token after login — must differ

# 6. Check if unauthenticated tracking uses a SEPARATE token from the
#    authenticated session token (should never be shared/identical)
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Session token accepted via GET request (loggable, shareable via link)|🟠 High|
|Session token still transmitted after forcing HTTP downgrade|🔴 Critical|
|Session token cacheable due to missing/weak Cache-Control directives|🟠 High|
|Same session token used for both anonymous tracking and authenticated session|🟠 High|
|No new token issued after login (ties to Session Fixation)|🔴 Critical|
|Token always encrypted, never via GET, strict no-cache directives enforced|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Force http:// on an authenticated page — does the token still get sent?
- Check Cache-Control/Expires/Pragma headers on authenticated responses
- Convert a login POST request into a GET — does the server still accept it?
- Search app URLs/redirects for a leaked session ID parameter
- Compare pre-login vs post-login session token values — should differ
```

---

## 🔧 Remediation

- Enforce HTTPS for EVERY request/response carrying a session token — no exceptions, no fallback to HTTP
- Never accept session tokens or credentials via GET — POST only, and reject GET-equivalent requests server-side
- Apply strict caching directives on every response carrying a session ID:

```
Cache-Control: no-cache, no-store, max-age=0
Expires: 0
Pragma: no-cache
```

- Use separate token spaces for anonymous/tracking purposes vs authenticated sessions — never reuse the same identifier across both
- Issue a fresh session token immediately upon successful authentication

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-04_