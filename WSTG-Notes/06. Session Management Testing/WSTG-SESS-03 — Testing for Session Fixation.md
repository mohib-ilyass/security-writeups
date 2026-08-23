## 🎯 What This Test Is For

Some apps issue a session cookie **before** login (e.g. to track a shopping cart) — then never issue a NEW one after login succeeds. If the same session ID stays valid across the login boundary, an attacker can **hand a victim a pre-known session ID**, wait for them to log in, and then use that same ID themselves to hijack the now-authenticated session.

> 🔥 The attacker never needs to steal a cookie — they GIVE the victim a cookie in advance, then just wait.

---

## 🧩 The Attack Flow (Conceptually)

```
1. Attacker visits the site, gets a fresh (unauthenticated) session ID
2. Attacker forces that SAME session ID into the victim's browser
   (via a crafted link, XSS, social engineering, etc.)
3. Victim logs in — but the app KEEPS the same session ID instead of
   issuing a new one
4. Attacker now uses that same session ID → inherits the victim's
   authenticated session
```

## The vulnerability is simple: **the session ID doesn't change at the moment of privilege change (login).**

## 🕵️ How to Test — Basic Detection

### Step 1 — Request the site pre-login, note the session cookie

```
GET / HTTP/1.1
Host: www.example.com
```

```
HTTP/1.1 200 OK
Set-Cookie: JSESSIONID=0000d8eyYq3L0z2fgq10m4v-rt4:-1; Path=/; secure
```

### Step 2 — Log in, using that SAME session cookie

```
POST /authentication.php HTTP/1.1
Host: www.example.com
Cookie: JSESSIONID=0000d8eyYq3L0z2fgq10m4v-rt4:-1

Name=Meucci&wpPassword=secret!&wpLoginattempt=Log+in
```

### Step 3 — Check the response for a NEW Set-Cookie

```
HTTP/1.1 200 OK
... (no Set-Cookie header issuing a new JSESSIONID) ...
```

> 🚩 **No new cookie issued after successful auth = session fixation vulnerability.** The pre-login session ID simply "became" the authenticated session.

---

## 🕵️ Full Test with Forced Cookies (Confirming Real Impact)

> This test targets **network attackers** — only relevant for sites WITHOUT full HSTS adoption (full HSTS across all subdomains = cookies already have integrity protection against this). **Setup:** 2 test accounts — one plays "victim," one plays "attacker." Ideally use 2 separate machines/browsers to avoid false positives from fingerprinting.

```
1. Go to the login page
2. Save a snapshot of the cookie jar BEFORE logging in
   (exclude any cookie using __Host- or __Secure- prefix — those
   already have guaranteed integrity)
3. Log in as the VICTIM, navigate to a page requiring authentication
   (a "secure function")
4. Restore the cookie jar to the PRE-login snapshot from step 2
5. Trigger that same secure function again
6. Does it still work, even with the "old" pre-login cookies restored?
   → if YES, session fixation is confirmed at a basic level

7. Clear cookies, log in as the ATTACKER, reach the same secure page
8. Manually write in the cookies saved in step 2 (one by one)
9. Trigger the secure function AGAIN (as "attacker," using victim's
   pre-login cookie values)
10. Clear cookies, log in again as the VICTIM
11. Check if the operation from step 9 shows up as having happened
    in the VICTIM's account
    → if YES, full session fixation confirmed — the attacker
      successfully acted as the victim using pre-known cookies
```

> 💡 Shorter/less precise variant: only need ONE test account, same steps, but stop after step 6.

---

## 🔬 Why This Matters More With Network Attackers

```
If the site lacks FULL HSTS (across ALL subdomains):
→ a network-position attacker (e.g. on public WiFi, MITM) can
  inject/force cookies into the victim's browser even without XSS

If the site HAS full HSTS + __Host-/__Secure- prefixed cookies:
→ cookie integrity is much harder to tamper with over the network
→ this specific attack vector becomes largely mitigated
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Get a fresh unauthenticated session cookie
curl -i https://target.com/

# 2. Reuse that exact cookie value in the login request
curl -i -X POST https://target.com/authentication.php \
  -H "Cookie: JSESSIONID=<captured_value>" \
  -d "username=test&password=test"

# 3. Check response headers — was a NEW Set-Cookie issued?
# grep for Set-Cookie in the login response

# 4. If no new cookie — confirm real impact with the two-account
#    forced-cookie test described above

# 5. Check if session cookie has __Host- or __Secure- prefix
#    (these get excluded from the "forced cookie" attack scenario,
#    since the browser enforces their integrity requirements)

# 6. Check if the site has full HSTS (including subdomains)
curl -I https://target.com/ | grep -i strict-transport-security
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Session ID unchanged after login — confirmed session hijack via forced cookie|🔴 Critical|
|Session ID unchanged after login, but real-world exploitability unconfirmed|🟠 High|
|Site lacks HSTS, making forced-cookie delivery easier over network|🟡 Medium (contributing factor)|
|Session cookie renewed on login, old cookie explicitly invalidated|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Grab a pre-login session cookie, log in using it, check for a NEW
  Set-Cookie in the login response
- If no new cookie: try reusing the OLD cookie post-login — does it
  still authenticate as the logged-in user?
- Check for HSTS + __Host-/__Secure- prefix usage as mitigating factors
```

---

## 🔧 Remediation

- **Always issue a brand-new session ID immediately after successful authentication** — never reuse the pre-login session
- Explicitly **invalidate the old (pre-login) session ID** server-side before issuing the new one
- Adopt full HSTS (covering all subdomains) to reduce network-attacker cookie injection risk
- Use `__Host-` / `__Secure-` cookie prefixes to add browser-enforced integrity guarantees

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-03_