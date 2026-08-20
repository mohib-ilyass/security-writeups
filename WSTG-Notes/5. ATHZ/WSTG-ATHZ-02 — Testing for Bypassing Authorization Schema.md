## 🎯 What This Test Is For

Once someone IS authenticated, this checks whether they can access things they SHOULDN'T — either another user's data at the same privilege level (**horizontal**), or functions/pages reserved for a higher role entirely (**vertical**). This is essentially the deep-dive version of the "Role Definitions" test — now actually attacking each function/endpoint.

> 🔥 This is exactly what Burp Autorize automates — this note is the manual methodology behind that tool.

---

## 🧩 Horizontal vs Vertical Bypass

```
↔️ HORIZONTAL — same privilege level, different user
   → User A reading/editing User B's data (both are "customer" role)

↕️ VERTICAL — different privilege level entirely
   → Customer performing an Admin-only action
```

---

## 🕵️ Testing Horizontal Bypass (User A vs User B, same role)

```
1. Register/generate TWO users with IDENTICAL privileges
2. Keep both sessions active at the same time
3. For every request/function, swap the session token (User A's → User B's)
   while keeping User A's target data/ID in the request
4. Compare responses
```

**Example — legit request:**

```
POST /account/viewSettings HTTP/1.1
Cookie: SessionID=USER_SESSION
username=example_user

→ 200 OK
{"username":"example_user","email":"...","address":"..."}
```

**Attack — same target, DIFFERENT attacker session:**

```
POST /account/viewSettings HTTP/1.1
Cookie: SessionID=ATTACKER_SESSION
username=example_user
```

> 🚩 If the attacker's session still returns `example_user`'s private data → **vulnerable to lateral movement / IDOR-style horizontal bypass.**

---

## 🕵️ Testing Vertical Bypass (Lower role → Higher role)

```
1. Register a user, and have (or create) a higher-privileged account too
2. Keep sessions for BOTH roles active
3. For sensitive/admin functions, swap the session token to the LOWER-priv one
4. Compare responses
```

**Example — Banking site roles:**

|Role|Permission|
|---|---|
|Administrator|Full Control + Delete|
|Manager|Modify, Add, Read + Add|
|Staff|Read, Modify + Modify|
|Customer|Read Only|

**Vulnerable if:**

```
❌ Customer can operate Admin/Manager/Staff functions
❌ Staff can operate Manager/Admin functions
❌ Manager can operate Admin functions
```

**Legit admin request:**

```
POST /account/deleteEvent HTTP/1.1
Cookie: SessionID=ADMINISTRATOR_SESSION
EventID=1000001

→ 200 OK {"message": "Event was deleted"}
```

**Same request, CUSTOMER session:**

```
POST /account/deleteEvent HTTP/1.1
Cookie: SessionID=CUSTOMER_SESSION
EventID=1000002
```

> 🚩 If the response still shows `"Event was deleted"` → **vertical bypass confirmed.**

---

## 🖥️ Administrator Page / Function Access

```
- Try navigating directly to the admin panel URL as a non-admin
- Many devs only hide the ADMIN LINK in the UI (frontend check),
  but forget to enforce the check on the backend endpoint itself
→ hiding a button ≠ actual authorization
```

**Test administrative functions directly:**

```
POST /admin/addUser HTTP/1.1
userID=fakeuser&role=3&group=grp001
```

Try firing this as a **non-admin** user:

```
- Does the request succeed anyway?
- If a user gets created, can THAT new user actually log in and use their assigned privileges?
```

---

## 📁 Resources Assigned to a Different Role

```
Example: resumes/CVs uploaded via a careers form, stored in an S3 bucket
→ as a normal user, try directly accessing the storage location
→ can you READ, MODIFY, or DELETE files that belong to someone else's role/scope?
```

---

## 🎭 Special Request Header Bypass (Front-End Access Control Evasion)

Some apps sit behind a reverse proxy/WAF that blocks access to `/admin` based on URL — but the BACKEND app itself supports headers that override the effective URL.

### Detect support for X-Original-URL / X-Rewrite-URL

```
1. Normal request (baseline):
GET / HTTP/1.1
Host: target.com

2. Request with X-Original-URL pointing to a fake path:
GET / HTTP/1.1
Host: target.com
X-Original-URL: /donotexist1

3. Request with X-Rewrite-URL pointing to a fake path:
GET / HTTP/1.1
Host: target.com
X-Rewrite-URL: /donotexist2
```

> If either response shows a **404 / "not found"** even though you requested `/` — the app is actually processing the header and treating it as the real target URL. **That confirms the header is supported.**

### Exploit it

```
GET /allowed-public-page HTTP/1.1
Host: target.com
X-Original-URL: /admin
```

## The front-end/WAF sees `/allowed-public-page` (permitted) — but the backend app actually serves `/admin` based on the header. **Access control bypassed.**

## 🌐 IP-Restriction Bypass via Spoofable Headers

Admin panels restricted to "local network only" can sometimes be tricked via forwarding headers:

```
Headers to try:
X-Forwarded-For
X-Forward-For
X-Remote-IP
X-Originating-IP
X-Remote-Addr
X-Client-IP

Values to try:
127.0.0.1                (or any 127.0.0.0/8, ::1/128)
localhost
10.0.0.0/8                 (RFC1918)
172.16.0.0/12               (RFC1918)
192.168.0.0/16               (RFC1918)
169.254.0.0/16                (link-local)
```

> 💡 Tip: appending a port sometimes helps bypass edge protections/WAFs — e.g. `127.0.0.4:80`, `127.0.0.4:43982`

---

## 🛠️ Full Test Checklist

```bash
# 1. Horizontal — swap session tokens on identical-role requests
curl -H "Cookie: SessionID=ATTACKER_SESSION" \
  "https://target.com/account/viewSettings?username=victim_user"

# 2. Vertical — replay an admin action with a lower-priv session
curl -X POST -H "Cookie: SessionID=CUSTOMER_SESSION" \
  "https://target.com/account/deleteEvent" -d "EventID=1000001"

# 3. Try direct admin endpoint access as non-admin
curl -X POST -H "Cookie: SessionID=CUSTOMER_SESSION" \
  "https://target.com/admin/addUser" -d "userID=fake&role=3"

# 4. Test X-Original-URL / X-Rewrite-URL bypass
curl -H "X-Original-URL: /admin" https://target.com/
curl -H "X-Rewrite-URL: /admin" https://target.com/

# 5. Test IP-spoofing headers against IP-restricted panels
curl -H "X-Forwarded-For: 127.0.0.1" https://target.com/admin
curl -H "X-Client-IP: 192.168.1.1" https://target.com/admin

# 6. Automate broadly with Burp Autorize / AuthMatrix, or
#    ZAP's Access Control Testing add-on
```

---

## 💡 Bug Bounty Relevance

| Finding                                                                       | Severity         |
| ----------------------------------------------------------------------------- | ---------------- |
| Vertical bypass — low-priv user performs admin action (delete/modify)         | 🔴 Critical      |
| Horizontal bypass — user reads/edits another user's private data (IDOR)       | 🔴 Critical      |
| X-Original-URL/X-Rewrite-URL bypasses front-end access control to admin panel | 🔴 Critical      |
| IP-spoofing header bypasses local-only admin restriction                      | 🟠 High          |
| UI hides admin functions but backend endpoint still reachable                 | 🟠 High          |
| All access properly enforced server-side regardless of session/headers        | ✅ Not vulnerable |

---

## ⚡ Quick Wins — Always Try First

```
- Swap session cookie between two same-role test accounts on any data-fetching request
- Replay an admin action (delete/edit) using a low-priv session token
- Try X-Original-URL: /admin and X-Rewrite-URL: /admin on any page
- Try X-Forwarded-For: 127.0.0.1 on any panel that seems IP-restricted
- Directly hit admin URLs even if the UI doesn't show a link to them
```

---

## 🔧 Remediation

- Enforce **least privilege** — every role should default to minimum necessary access
- Authorization checks must happen **server-side, on every request**, never just hidden in the UI
- Never trust client-supplied headers (`X-Forwarded-For`, `X-Original-URL`, etc.) for access control decisions
- Validate resource ownership on every request (not just "is logged in" — "is THIS user allowed to touch THIS resource")

---

_Source: OWASP WSTG v4.2 — WSTG-ATHZ-02_