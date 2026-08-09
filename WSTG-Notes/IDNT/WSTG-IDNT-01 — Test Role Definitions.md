## 🎯 What This Test Is For

Apps split users into **roles** — admin, auditor, support engineer, customer — each with different permissions (this system is called **RBAC**, Role-Based Access Control). Goal is to **map out every role, try to break into or forge roles you shouldn't have, and check that each role's power actually matches its purpose.**

> 🔥 The 2020 Twitter incident happened because internal roles had too much unchecked power — attackers used compromised support-level access to take over high-profile accounts.

---

## 👥 Typical Roles in Applications

```
🛡️ Administrator    → manages app functionality & configuration
📋 Auditor           → reviews transactions, generates reports
🛠️ Support Engineer  → helps customers debug/fix account issues
🙋 Customer            → normal end user, uses core features
```

> Every app is different — always map the _real_ roles it defines, not just this generic list.

---

## 🔍 How to Find Role Indicators

```bash
# In page source / API responses
curl https://target.com | grep -i "role\|isAdmin\|permission"
# In JavaScript files
curl https://target.com/app.js | grep -i "role\|admin\|permission"
# In cookies (via Burp / browser devtools)
role=user
isAdmin=false
# Application docs, changelogs, or leftover comments in HTML/JS
# Fuzz for hidden role-restricted paths
```

---

## 🛠️ How to Test

### Test 1 — Identify Roles

```
📄 Application documentation
🗣️ Ask developers/admins directly
💬 HTML/JS comments left in source
```

### Test 2 — Fuzz for Role Parameters

```
Cookie variable:
  role=admin
  isAdmin=True

Account/profile variable:
  Role: manager

Hidden directories/files:
  /admin
  /mod
  /backups

Well-known privileged usernames:
  admin
  backups
  support
```

### Test 3 — Attempt to Switch Roles

```bash
# Example: tamper cookie value and resend
Cookie: role=user   →   Cookie: role=admin
Cookie: isAdmin=false  →  Cookie: isAdmin=true
```

```bash
# Try accessing role-restricted paths directly
curl -i https://target.com/admin
curl -i https://target.com/backups
```

> ⚠️ Finding a role parameter ≠ automatic vulnerability. Many apps lock roles down properly — set once at account creation, backend-signed, or strictly validated server-side. The real test is whether the switch **actually works.**

### Test 4 — Review Permissions Per Role

Once inside a role, map exactly what it can do, then compare against what it _should_ be allowed to do:

```
❌ Support engineer performing admin actions
❌ Support engineer managing backups
❌ Support engineer transacting on behalf of a user
❌ Admin having unrestricted power with zero oversight
```

---

## 🔎 What Proper Role Enforcement Looks Like

**Bad — role trusted from client input:**

```
Cookie: role=admin      ← accepted at face value by server
```

**Good — role signed/verified server-side:**

```
JWT token with signed "role" claim, verified against secret key
→ tampering invalidates the signature, request rejected
```

**Sensitive actions properly protected:**

```
✅ Maker-checker principle (one user requests, another approves)
✅ MFA re-confirmation before critical/destructive actions
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Regular user can forge/escalate to admin via cookie/param tampering|🔴 Critical|
|Support/low-priv role can perform admin-level actions|🔴 Critical|
|Admin actions lack MFA/maker-checker on destructive operations|🟠 High|
|Hidden admin/mod paths reachable without proper auth check|🟠 High|
|Role exists in code but is properly signed/validated, no bypass possible|✅ Not vulnerable|

---

## ⚡ Quick Check — Always Run on Any Target

```bash
# Look for role hints in responses
curl -s https://target.com | grep -oiE "role[^\"' ]*|isAdmin[^\"' ]*"

# Try common role-restricted paths
for p in admin mod backups dashboard manage; do
  curl -s -o /dev/null -w "%{http_code} /$p\n" https://target.com/$p
done

# Tamper role cookie/param and re-test access
Cookie: role=admin
```

---

## 🔗 Connection to Other Tests

##### Role bypass often overlaps with **Authorization Testing (OTG-AUTHZ)** — once you find a role you can forge, the next step is testing exactly which authorization checks it slips past. Tools like **Burp Autorize** or **ZAP's Access Control Testing add-on** automate comparing responses across roles to catch these gaps at scale.

_Source: OWASP WSTG v4.2 — WSTG-IDNT-01_