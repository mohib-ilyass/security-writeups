## 🎯 What This Test Is For

**Provisioning** = creating accounts. **De-provisioning** = removing/disabling them. If this process isn't controlled properly, an attacker could create accounts they shouldn't be able to — or create accounts _with more power_ than they should have. Goal is to **map who can provision/de-provision accounts, of what type, and whether it's properly checked.**

> 🔥 Broken provisioning = privilege escalation at the account-creation level — an attacker skips the "become admin" step entirely by just _creating_ an admin account.

---

## 🧩 Provisioning vs De-provisioning

```
➕ Provisioning    → creating a new user account
➖ De-provisioning  → removing/disabling an existing account
```

## Both need proper **authorization checks** — not just "is this endpoint reachable" but "should THIS user be allowed to do THIS action to THAT account."

## 🕵️ Key Questions to Test

```
1. Which roles can provision users at all? (admin only? support too? anyone?)
2. What TYPE of accounts can each role provision?
   → can a "support" role create an "admin" account?
3. Is there any vetting/approval step for provisioning requests?
   → or is it instant, no review needed?
4. Is there any vetting/approval step for de-provisioning requests?
5. Can an admin provision OTHER admins? Or only regular users?
6. Can a user/admin provision an account with MORE privileges than their own?
   → this is the big one — privilege escalation via account creation
7. Can a user/admin de-provision THEMSELVES?
   → could this be abused (e.g. to dodge an audit trail)?
8. When a user is de-provisioned, what happens to their data/resources?
   → deleted? transferred to someone else? left orphaned/accessible?
```

---

## 🛠️ How to Test (Practical Steps)

```bash
# 1. Map who has provisioning access
# → check the "Add User" / "Create Account" functionality per role
# → try accessing user-creation endpoints as a low-priv user

# 2. Try creating a HIGHER-privileged account than your own
# Logged in as: support / editor / regular admin
# Try creating: super-admin / root / owner role
POST /api/users
{ "email": "test@test.com", "role": "superadmin" }
→ does the server reject this, or silently accept it?

# 3. Intercept the account creation request in Burp
# Look for a tamperable role/permission field:
role=user     → try role=admin
isAdmin=false → try isAdmin=true
accountType=basic → try accountType=admin

# 4. Test de-provisioning authorization
# → can a lower-priv role delete/disable OTHER users' accounts?
# → can you de-provision an account that outranks you?
DELETE /api/users/<higher-priv-user-id>

# 5. Test self-de-provisioning
# → can a user delete their own account?
# → does deleting yourself remove audit logs / evidence of prior actions?

# 6. Check what happens to de-provisioned users' data
# → are their files/posts/resources deleted, transferred, or left dangling?
# → can YOU (attacker) still access resources previously owned by a
#   deleted user (orphaned access / broken ownership checks)?

# 7. Check if provisioning requests go through any approval workflow
# → or is a new account instantly active with full access, no review?
```

---

## 🔎 What Proper Provisioning Looks Like

```
✅ Only specific, limited roles can provision accounts
✅ A role can NEVER provision an account with privileges higher than its own
✅ Sensitive provisioning (e.g. new admin) requires approval / maker-checker
✅ De-provisioning requires proper authorization, not self-service abuse
✅ De-provisioned user's data has a clear, deliberate policy (delete or transfer)
✅ Server-side role validation — client can never dictate its own new role
```

**WordPress example (from WSTG):**

```
Provisioning: just needs name + email — quick, low-friction
De-provisioning: admin selects user → Delete → prompted:
  "Delete their posts, or transfer to another user?"
  → explicit decision required, nothing silently orphaned
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Low-priv role can provision an account with HIGHER privileges (e.g. admin)|🔴 Critical|
|Role/permission field tamperable client-side during account creation|🔴 Critical|
|Any authenticated user can de-provision arbitrary/higher-priv accounts|🔴 Critical|
|De-provisioned user's data/resources remain accessible (orphaned access)|🟠 High|
|No approval workflow for sensitive account creation (e.g. new admins)|🟡 Medium|
|Self-de-provisioning allowed but properly scoped, no side effects|🟢 Low / informational|
|Provisioning strictly scoped, server-validated, no escalation possible|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Intercept "create user" request → tamper role/isAdmin/accountType fields
- As a low-priv role, try creating an account with a HIGHER role
- Try deleting/de-provisioning a user account that outranks your own
- Check if de-provisioned users' old data/resources are still reachable
- Check if account creation requires any approval, or is instantly active
```

---

## 🔧 Remediation

- Enforce server-side role checks — never trust client-submitted role/permission fields
- A role should only ever be able to provision accounts at or below its own privilege level
- Require approval/maker-checker for provisioning sensitive roles (e.g. admins)
- Have a clear, enforced policy for de-provisioned users' data (delete or transfer — never left dangling)

---

_Source: OWASP WSTG v4.2 — WSTG-IDNT-03_