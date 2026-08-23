## 🎯 What This Test Is For

If a session cookie can be captured by a **network-position attacker** (public WiFi, MITM, compromised router), they can replay it and fully impersonate the victim. This test specifically targets that scenario — cookies that leak over unencrypted HTTP because they're missing the `Secure` attribute, or because HSTS isn't fully covering the domain + subdomains.

> 🔥 Even a site that's "100% HTTPS" can still leak session cookies over HTTP — if the cookie itself isn't marked `Secure`, a network attacker can trick the browser into sending it over an insecure channel anyway.

---

## 🧩 Why "We're All HTTPS" Isn't Enough

If `example.com` is fully deployed over HTTPS but its session cookie ISN'T marked `Secure`:

```
1. Victim (on attacker's network) sends a request to http://another-site.com
2. Attacker (controlling the network) corrupts/injects into that response,
   forcing the browser to request http://example.com
3. Browser dutifully tries http://example.com
4. That HTTP request FAILS (site is HTTPS-only)... but the session
   cookie was ALREADY attached and sent in cleartext before the
   failure — LEAKED over the network
```

> The site never had to actually SERVE anything over HTTP for this to work — the cookie just needs to be attachable to an HTTP request at all.

---

## 🧩 The Subdomain / Domain-Attribute Variant

Even with **partial HSTS** (HSTS on the main domain but not subdomains), a broadly-scoped cookie is still exploitable:

```
Setup: example.com has HSTS WITHOUT includeSubDomains
       Session cookie is set with Domain=example.com (shared across subdomains)

1. Victim requests http://another-site.com
2. Attacker corrupts the response, forcing a request to
   http://fake.example.com  (a subdomain NOT covered by HSTS)
3. Browser allows this — fake.example.com has no HSTS enforcement
4. Since the cookie's Domain=example.com, it gets attached to THIS
   subdomain request too — leaked in cleartext
```

> 🔑 Fix requires **FULL HSTS** (`includeSubDomains`) on the apex domain — partial HSTS leaves this subdomain gap wide open.

---

## 🕵️ How to Test

> This test specifically targets **network attackers** — only relevant for sites WITHOUT full HSTS adoption. If full HSTS is confirmed, this vector is already mitigated (cookies never travel over HTTP at all). **Setup:** 2 test accounts (victim + attacker), ideally on separate machines/browsers to reduce false positives from any fingerprinting checks.

```
1. Log in as the VICTIM, reach a page offering a privileged/secure
   function requiring authentication

2. From the cookie jar, DELETE any cookie that is properly protected:
   - If NO HSTS at all: delete cookies where Secure IS set
     (keep only the vulnerable, non-Secure ones)
   - If PARTIAL HSTS: delete cookies where Secure is set OR
     Domain is NOT set (keep only broadly-scoped, non-Secure ones)

3. Save a snapshot of what's LEFT in the cookie jar (the "vulnerable"
   subset)

4. Trigger the secure function from step 1 using just this
   reduced/vulnerable cookie set
5. Does it still work? → confirms these leftover cookies alone are
   enough to authenticate — i.e., they're the ones actually at risk

6. Clear cookies, log in as the ATTACKER, reach the same page
7. Manually write in the cookies saved in step 3 (the victim's
   "vulnerable" cookie subset)
8. Trigger the secure function again — as "attacker," using
   victim's leaked cookie values
9. Clear cookies, log in again as the VICTIM
10. Check the VICTIM's account — did the action from step 8 show up
    there? → if YES, full session hijacking confirmed
```

> 💡 Shorter variant: only needs ONE test account, same steps, but stop after step 5 (skip the full attacker-impersonation confirmation).

---

## 🔎 What to Check First (Quick Triage)

```
1. Check HSTS status:
   curl -I https://target.com/ | grep -i strict-transport-security
   → is includeSubDomains present? (= full HSTS)

2. Check session cookie attributes:
   curl -I https://target.com/login | grep -i set-cookie
   → is Secure present? Is Domain set broadly (e.g. .example.com)?

3. Cross-reference:
   - Full HSTS present → largely mitigated, lower priority
   - No/partial HSTS + missing Secure → high-risk, proceed with full test
   - No/partial HSTS + Domain set broadly (even with Secure) →
     still worth checking the subdomain variant
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Check HSTS coverage
curl -I https://target.com/ | grep -i strict-transport-security

# 2. Check session cookie attributes
curl -I https://target.com/login | grep -i set-cookie

# 3. Simulate the forced-HTTP-request leak (manually, or via
#    Burp/ZAP intercepting a crafted response)
curl -i http://target.com/ -b "session=<captured_value>"

# 4. If Domain attribute is broad, test the subdomain variant
curl -i http://fake.target.com/ -b "session=<captured_value>"

# 5. Full two-account hijack simulation as described above
#    (manually via browser + proxy, using Burp to write/restore
#    specific cookie subsets)
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Session cookie missing Secure attribute, confirmed hijackable over HTTP|🔴 Critical|
|Partial HSTS + broadly-scoped Domain cookie leaks via subdomain trick|🔴 Critical|
|Session cookie missing Secure but site has full HSTS (harder to exploit, still a gap)|🟠 High|
|Full HSTS (includeSubDomains) + Secure flag on all session cookies|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
curl -I https://target.com/ | grep -i strict-transport-security
curl -I https://target.com/login | grep -i set-cookie
→ missing "includeSubDomains" + missing "Secure" on session cookie
  = immediate red flag, worth the full hijack test
```

---

## 🔧 Remediation

- Mark ALL session cookies with the `Secure` attribute — no exceptions, even on fully-HTTPS sites
- Adopt **full HSTS** (`Strict-Transport-Security: max-age=...; includeSubDomains`) on the apex domain
- Avoid setting a broad `Domain` attribute on session cookies unless subdomain sharing is genuinely required
- Where possible, use the `__Host-` cookie prefix — it forbids the `Domain` attribute entirely, closing this specific attack class by design

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-09_