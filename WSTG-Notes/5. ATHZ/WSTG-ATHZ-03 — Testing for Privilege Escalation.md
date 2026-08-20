## 🎯 What This Test Is For

Checks whether a user can **modify their own privileges/role** within the app — not just accessing something they shouldn't (that's ATHZ-02), but actually **becoming** something they shouldn't be. The degree of danger scales with the jump: a low-priv user grabbing slightly more access is bad, but an unauthenticated attacker grabbing superuser is catastrophic.

> 🔥 ATHZ-02 tests "can I reach that door" — this test asks "can I forge the KEY that opens it."

---

## 🧩 Vertical vs Horizontal Escalation (same concept as ATHZ-02, applied to privilege manipulation specifically)

```
↕️ VERTICAL   → gaining a HIGHER privilege level (user → admin)
↔️ HORIZONTAL → gaining access to a peer account's resources (user A → user B)
```

---

## 🕵️ Method — Record Every State-Changing Function First

Before attacking anything, map every place the app **creates, reads, or deletes** data:

```
📝 Creates: making a payment, adding a contact, sending a message
📖 Reads:    statement of account, order details
🗑️ Deletes:   dropping users, deleting messages
```

## For each one — try triggering it **as a different user/role** than intended.

## 🎯 6 Specific Attack Patterns

---

### 1️⃣ Manipulation of User Group

```
POST /user/viewOrder.jsp HTTP/1.1
groupID=grp001&orderID=0001
```

**Test:** as a user NOT in `grp001`, tamper the `groupID` and/or `orderID` values.

```
→ does changing groupID=grp001 to a different group grant access to that group's data?
→ does changing orderID alone (regardless of group) leak someone else's order?
```

---

### 2️⃣ Manipulation of User Profile (Hidden Form Fields)

```html
<form name="autoriz" method="POST" action="visual.jsp">
<input type="hidden" name="profile" value="SysAdmin">
```

**Test:** intercept the response/form, look for a hidden field like `profile`, `role`, `accountType`.

```
→ change value="SysAdmin" (or similar) and resubmit
→ does the app now treat you as that elevated profile?
```

> 🚩 Huge red flag: if the CLIENT is trusted to tell the server what role it has, instead of the server enforcing it independently.

---

### 3️⃣ Manipulation of Condition/Status Values

Some legacy/custom protocols return status as an encoded value in the response:

```
...`SEC`5`1`0`ResultSet`0`PVValid`-1`0`0`...
```

**Test:** identify fields that represent internal state/validity (like `PVValid`), and try flipping them:

```
PVValid=-1  (error state)  →  PVValid=0  (no error / success state)
```

> If the server implicitly trusts a value the client can influence to represent "was this valid?" — you may be able to force a success/authenticated state without ever passing the real check.

---

### 4️⃣ Manipulation of IP Address (via Headers)

Some apps use IP for access control or lockout tracking — but if they trust a spoofable header:

```
X-Forwarded-For: 8.1.1.1
```

**Test:** change the value of `X-Forwarded-For` (or similar headers) to:

```
- bypass IP-based lockout/rate-limiting
- bypass IP-restricted access (e.g. "admin only from office IP")
- reset failed-attempt counters that are tracked per apparent IP
```

> See also ATHZ-02 notes for the fuller header list (`X-Client-IP`, `X-Real-IP`, etc.)

---

### 5️⃣ URL Traversal to Skip Authorization Checks

Some pages check authorization based on the EXACT URL path — traverse around it:

```
/../.././userInfo.html
```

## **Test:** try relative path tricks to reach the same resource via a DIFFERENT literal path string, hoping the authz check (which matched the original string) gets skipped while the underlying resource still resolves.

### 6️⃣ White-Box: Partial URL Match Authorization

If source is available, check HOW the authorization check matches URLs:

```
startswith()
endswith()
contains()
indexOf()
```

**Why this matters:** these are all **substring/prefix/suffix** checks, not exact matches. If auth logic uses `startswith("/user/")` to decide "this needs auth," an attacker might find a URL variant (extra slashes, encoding, case differences) that resolves to the same resource on the server but DOESN'T match the string pattern the authz check is looking for.

```
Example bypass ideas to try:
/user//profile
/User/profile        (case sensitivity)
/user/profile/        (trailing slash)
/user/./profile
/user%2Fprofile        (encoded slash)
```

---

### 7️⃣ Weak Session ID Algorithm

If the session ID is generated from a **predictable/guessable formula**, an attacker can compute another user's session ID directly — no privilege bug needed, just crypto weakness.

```
Example: sessionID = MD5(Password + UserID)
```

**Test:** if you can learn or guess the algorithm (e.g. via source review), and you know or can guess a target's UserID and a weak/common password, you can compute their valid session ID.

> Overlaps with WSTG-ATHN-04 (Session ID Prediction) — same root issue, different entry point.

---

## 🛠️ Full Test Checklist

```bash
# 1. Map every create/read/delete function in the app first

# 2. Tamper group/order/resource ID parameters
curl -X POST https://target.com/user/viewOrder.jsp \
  -d "groupID=grp001&orderID=0001"   # try as a user outside grp001

# 3. Inspect responses for hidden fields revealing role/profile
curl -s https://target.com/dashboard | grep -i "hidden.*profile\|hidden.*role"

# 4. Try flipping suspicious status/validity fields in custom protocols
# (identify via proxy — look for anything resembling a success/error flag)

# 5. Spoof IP-related headers
curl -H "X-Forwarded-For: 127.0.0.1" https://target.com/admin
curl -H "X-Forwarded-For: 10.0.0.1" https://target.com/login  # reset lockout?

# 6. Try relative path traversal tricks on protected pages
curl https://target.com/../.././userInfo.html

# 7. Try case/encoding variants if authz logic looks like partial string match
curl https://target.com/User/profile
curl https://target.com/user//profile
curl https://target.com/user%2Fprofile

# 8. If session ID algorithm is known/guessable, attempt to compute
#    another user's session ID directly
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Hidden form field lets user set their own role/profile to admin|🔴 Critical|
|Parameter tampering grants access to another group's/user's resource|🔴 Critical|
|Predictable session ID algorithm allows computing valid sessions for others|🔴 Critical|
|Partial-match URL authorization bypassed via encoding/case tricks|🟠 High|
|IP-spoofing header bypasses lockout or IP-restricted access|🟠 High|
|Condition/status value manipulation forces a success state|🟠 High|
|All role/privilege state enforced server-side, no client-trusted flags|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Look for hidden form fields named role/profile/accountType — tamper them
- Tamper groupID/orderID/resourceID params as a different user
- Spoof X-Forwarded-For to bypass IP-based restrictions/lockouts
- Try /../.././protectedpage.html style traversal
- Try case variants and encoded slashes on protected URLs
- Check if session ID looks derived from a predictable formula
```

---

## 🔧 Remediation

- Never trust client-supplied role/profile/privilege values — always derive and verify server-side
- Validate resource ownership on every request, not just presence of a valid session
- Use exact-match, canonicalized URL comparisons for authorization — never partial string matching
- Never trust client-supplied headers (`X-Forwarded-For`, etc.) for security-critical decisions
- Generate session IDs with a cryptographically secure random generator — never derive them from guessable user data

---

_Source: OWASP WSTG v4.2 — WSTG-ATHZ-03_