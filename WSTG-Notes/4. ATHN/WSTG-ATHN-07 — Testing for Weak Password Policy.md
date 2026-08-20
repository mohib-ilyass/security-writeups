## 🎯 What This Test Is For

Checks whether the app's **password policy** is actually strong enough to resist brute force / dictionary attacks — length, complexity, reuse, and aging rules. Passwords are still the most common auth mechanism, and users will always pick the weakest thing the policy allows.

> 🔥 Every major credential-leak headline has the same footnote: `123456`, `password`, `qwerty` were still valid passwords on the breached system.

---

## 🔑 5 Things a Password Policy Must Control

```
1️⃣ Complexity  : which character sets are required (upper/lower/digit/symbol)
2️⃣ Length      : minimum AND maximum allowed length
3️⃣ Reuse       : how many previous passwords are remembered/blocked
4️⃣ Aging       : how often a password must (or can) be changed
5️⃣ Content     : whether username/name/common passwords are blocked
```

### A policy that nails complexity but ignores reuse is still weak — check all five independently.

## ⚠️ Important Caveat

### Forced expiry ≠ good security. Both **NIST** and **NCSC** recommend _against_ mandatory periodic password rotation — it tends to make users pick weaker, more predictable passwords (`Summer2024!` → `Summer2025!`). Only flag missing expiry as an issue if a standard the client is bound by (e.g. **PCI DSS**) actually requires it.

## 🕵️ How to Test

### Setup

```
1. Get a test account (or use registration/change-password flow)
2. Have a few password dictionaries ready:
   - rockyou.txt / SecLists common passwords
   - Common patterns: Password1, Welcome123, Qwerty123!
```

### Test 1 — Character Set & Complexity

```
1. Try a password using ONLY lowercase letters
2. Try a password using ONLY digits
3. Try mixing upper+lower+digit+symbol
4. Note which combos are accepted / rejected
```

✅ **Pass** — policy enforces at least 3 of 4 character classes:

```
Rejected: "password"
Rejected: "12345678"
Accepted: "P@ssw0rd!23"
```

❌ **Fail** — single character class accepted:

```
Accepted: "password"
Accepted: "aaaaaaaa"
```

---

### Test 2 — Length Boundaries

```
1. Try progressively shorter passwords (8, 6, 4, 1 chars) — find the real minimum
2. Try a very long password (64, 128, 256 chars) — find the real maximum
```

✅ Pass — minimum ≥ 8 chars (NIST recommends 8+, ideally passphrase-length), no unreasonably low max ❌ Fail — minimum accepts short passwords, or max is suspiciously low (e.g. capped at 12–16, hinting at unsalted/truncated hashing):

```
Accepted: "abc123" (6 chars)
Rejected: anything over 16 chars
```

> A low max length is itself a finding — it can indicate the backend is silently truncating input before hashing.

---

### Test 3 — Password Reuse / History

```
1. Change password to a NEW value
2. Immediately try to change it BACK to the original
3. Cycle through several passwords, then try re-using password #1
```

✅ Pass — app rejects reuse of the last **N** passwords (commonly last 8, per test objective) ❌ Fail — old password accepted again immediately, or after only 1–2 changes:

```
Change #1: P@ssword1 → P@ssword2   ✅ accepted
Change #2: P@ssword2 → P@ssword1   ❌ should be rejected — accepted instead
```

> Also try the bypass trick: change the password **5 times in a row** back-to-back, ending on the original value — many history checks only compare against the _immediately previous_ password, not the full history.

---

### Test 4 — Password Aging

```
1. Check if there's a forced expiry — does the app prompt a change after N days?
2. Immediately after a forced/voluntary change, try to change the password AGAIN
```

✅ Pass — no unnecessary forced rotation (unless required by compliance like PCI DSS), and no restriction preventing a legitimate quick re-change when needed ❌ Fail — forced expiry exists purely by policy with no compliance driver (flag as a **usability/security tradeoff**, not a hard vulnerability)

---

### Test 5 — Personal Info & Common Passwords

```
1. Try setting password = username
2. Try setting password = first/last name from the account profile
3. Try known weak/common passwords: Password1, Welcome123, Qwerty123!, Company2025!
```

✅ Pass — all of the above rejected ❌ Fail — any of the above accepted:

```
Username: jsmith
Accepted password: "jsmith123"   ❌
Accepted password: "Password1"   ❌
```

---

## 🔎 What to Look for While Testing

```
🔑 Client-side only validation → check if the SAME weak password succeeds when sent directly via Burp/ZAP (bypassing JS checks)
🔑 Inconsistent policy → registration page enforces complexity but "forgot password" reset page doesn't
🔑 Error messages → do they reveal exactly which rule failed, aiding an attacker in reverse-engineering the policy?
```

## For each weak spot found → confirm: does it apply to **registration**, **password change**, AND **password reset** flows equally?

## 🛠️ Full Test Checklist

```bash
# 1. Map every place a password can be SET: register, change password, reset password

# 2. For each flow, test:
#    - Character set requirements (try single-class passwords)
#    - Min/max length boundaries
#    - Reuse of last N passwords (including the "5 changes back to original" bypass)
#    - Forced aging/expiry behavior
#    - Username/name embedded in password
#    - Common passwords: 123456, password, qwerty, Password1, Welcome123

# 3. Re-test every weak password directly via proxy (Burp/ZAP)
#    to rule out client-side-only enforcement

# 4. Compare policy consistency across register / change / reset flows
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Common passwords (`123456`, `password`, `Password1`) accepted|🟠 High|
|No minimum length enforcement (or minimum < 8)|🟠 High|
|Password = username or account name accepted|🟠 High|
|Policy enforced client-side only (bypassable via proxy)|🔴 Critical|
|No password history — instant reuse of previous password allowed|🟡 Medium|
|Inconsistent policy across register/change/reset flows|🟡 Medium|
|Forced expiry with no compliance justification|🔵 Low / Info|
|Strong length, complexity, history, and consistent enforcement|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Try "password", "123456", "qwerty", "Password1" on registration
- Try setting password = the account's own username
- Change password twice, then try reusing the original
- Submit a weak password directly through Burp, bypassing the UI/JS
- Check min length by trying a 1-character password
```

---

## 🔧 Remediation

- Enforce a **minimum length of 8+ characters** (favor length/passphrases over forced complexity)
- Require at least **3 of 4 character classes** (upper, lower, digit, symbol) — or better, screen against breach-password lists instead of rigid complexity rules
- Block **common/breached passwords** (check against a list like Have I Been Pwned's Pwned Passwords)
- Reject passwords containing the **username, first name, or last name**
- Maintain a **password history** (e.g. last 8) and reject reuse
- Avoid **mandatory periodic expiry** unless required by a compliance standard (PCI DSS, etc.) — per NIST/NCSC guidance
- Enforce all rules **server-side**, never rely on client-side JS validation alone
- Combine with **MFA** for the strongest overall defense — a password policy alone is not a complete control

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-07_