## 🎯 What This Test Is For

Every app should auto-kill a session after a period of INACTIVITY — not just when the user manually logs out. Without this, a session left open (public computer, forgotten tab, stolen device) stays valid forever. Goal is to **confirm a hard inactivity timeout exists, is enforced SERVER-SIDE, and can't be extended by client-side manipulation.**

> 🔥 Classic real-world scenario: someone checks their bank/webmail on a library computer, walks away without logging out — if there's no timeout, the next person just hits Back and they're in.

---

## ⚖️ What's a Reasonable Timeout?

```
🏦 Banking / high-sensitivity apps → 15 minutes MAX recommended
📖 Public forum / low-sensitivity apps → up to 60 minutes acceptable
```

> Any app with NO timeout at all should be considered insecure by default, unless there's a genuine, deliberate functional reason for it.

---

## ⚠️ Important Limitation to Understand

## Idle timeout protects against **session GUESSING/reuse on abandoned sessions** — it does NOT stop an attacker who has ALREADY hijacked an active session, since they can just generate periodic activity to keep it alive indefinitely. This test is about the timeout mechanism itself, not a cure-all for session hijacking.

## 🧩 The Core Requirement: Server-Side Enforcement

```
❌ BAD:  timeout tracked via CLIENT data
   (e.g. cookie stores "login time" or "expires at X", client-controlled)
   → attacker can just edit/extend that value

✅ GOOD: timeout tracked server-side
   (server tracks last-activity timestamp per session ID independently
   of anything the client sends)
```

## If timeout enforcement relies on client-supplied data, an attacker can literally just edit the cookie to a future expiration and keep their session alive forever.

## 🕵️ How to Test

### Step 1 — Confirm a Timeout Actually Exists

```
1. Log in
2. Wait, without any activity, for increasing periods (5, 10, 15, 30, 60 min)
3. After each wait, try an authenticated request
4. Note the point where the session stops working
   → that's the effective timeout duration
```

### Step 2 — Determine WHERE the Timeout Is Enforced (Client vs Server)

```
Inspect the session cookie:
- Is it NON-persistent and contains no visible time-related data?
  → likely enforced server-side (good sign)

- Does it contain time-related fields? (login time, last-access
  time, expiration timestamp)
  → client MAY be involved in enforcement — needs further testing
```

### Step 3 — Try to Tamper the Timeout (if client-side data is involved)

```
1. If the cookie isn't cryptographically signed/protected, try
   modifying any time-related field directly
   e.g. set expiration far into the future
2. Reload an authenticated page after your normal timeout window
   would have expired
3. Did the session still work, thanks to your tampered value?
   → confirms timeout is NOT actually enforced server-side
```

### Step 4 — Confirm Real Server-Side Invalidation (Cookie Replay Test)

```
1. Let the session time out naturally (wait it out)
2. Try reusing the OLD session cookie value (restore it via
   Burp/devtools) on an authenticated page
3. Does it still work, even though the timeout should have expired?
   → if YES, this is a "cookie replay" vulnerability — the server
     never truly invalidated the session, it just stopped honoring
     it in some other client-side-visible way
```

> 🔑 The gold standard: after timeout, resetting the session cookie back to the old value should NEVER regain access — the server must have destroyed that session ID entirely, not just made the client "think" it expired.

---

## ⚪ Gray-Box Testing (Source/Config Review)

```
✅ Logout function actually destroys/invalidates the session token
   (not just clears client-side)
✅ Server properly checks session state — rejects replay of previously
   destroyed session IDs
✅ Timeout enforcement happens server-side
✅ IF a client-supplied expiration token must be used at all (not
   advisable), it MUST be cryptographically signed/protected against
   tampering

Look for proper invalidation calls in code, e.g.:
- Java: HttpSession.invalidate()
- .NET: Session.Abandon()
```

> 💡 Key insight: clearing the browser cookie is a nice-to-have, but NOT strictly necessary for security — if the session is properly invalidated server-side, an attacker holding the old cookie value gains nothing from it anyway. The real fix always lives server-side.

---

## 🛠️ Full Test Checklist

```bash
# 1. Log in, capture session cookie
curl -c cookies.txt -X POST https://target.com/login -d "user=test&pass=test"

# 2. Wait out a suspected timeout window, then retry
sleep 900  # e.g. 15 minutes
curl -b cookies.txt https://target.com/account/dashboard

# 3. Inspect cookie for time-related fields
cat cookies.txt

# 4. If cookie has visible/unsigned time data, tamper it
# (edit expiration/timestamp field directly, replay the modified cookie)

# 5. Cookie replay test — after confirmed timeout, reuse the OLD
#    cookie value again
curl -b cookies.txt https://target.com/account/dashboard
# → should be REJECTED; if it succeeds, timeout isn't truly enforced

# 6. Repeat on multiple sensitive endpoints, not just one
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|No session timeout enforced at all (session lives forever)|🟠 High|
|Timeout enforced client-side only, bypassable by tampering cookie data|🔴 Critical|
|Old session cookie still works after timeout has elapsed (cookie replay)|🔴 Critical|
|Timeout exists and works, but window is excessively long for app sensitivity|🟡 Medium|
|Timeout properly enforced server-side, replay attempts rejected|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Let a session sit idle past a reasonable window, then retry a request
- Inspect the session cookie for visible time/expiration data
- If found and unsigned, tamper it and see if the session persists
- After confirmed timeout, replay the OLD cookie value — should fail
```

---

## 🔧 Remediation

- Track session inactivity **server-side only** — never trust client-supplied timing data for enforcement
- If a client-visible expiration value must exist, cryptographically sign it so it can't be tampered with
- On timeout, properly invalidate the session server-side (e.g. `HttpSession.invalidate()`, `Session.Abandon()`) — not just let the client-side cookie expire
- Choose a timeout duration appropriate to the app's sensitivity (15 min for high-risk apps, up to ~60 min for low-risk ones)
- Ensure replayed/old session tokens are rejected after invalidation, preventing "cookie replay" attacks

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-07_