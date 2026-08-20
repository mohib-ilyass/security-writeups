## 🎯 What This Test Is For

Most public apps let users **self-register** instead of an admin manually creating every account — Google, WordPress, e-commerce sites, etc. How strict that registration is (just an email? full ID verification?) should match how sensitive the app actually is. Goal is to **check if the registration process is appropriately strict, and whether it can be abused or faked.**

> 🔥 Weak registration = fake accounts, identity spoofing, mass account creation for spam/fraud/abuse, or attackers registering as roles they shouldn't have access to.

---

## ⚖️ Identity Strictness Should Match Risk

```
📝 Low-sensitivity app (blog comments, forums)
   → email only, maybe not even verified

🏦 High-sensitivity app (banking, healthcare, admin portals)
   → name + DOB + phone + email verification + CAPTCHA + possibly govt ID
```

**Example comparison:**

```
WordPress → just needs an accessible email address
Google    → name, DOB, country, phone, email, CAPTCHA (email + phone verified)
```

> Neither is "wrong" by itself — the test is whether the strictness **fits the app's actual risk level.**

---

## 🕵️ Part 1 — Are Identity Requirements Aligned With Risk?

Ask these questions while going through registration:

```
1. Can literally anyone register? (No invite, no approval, no restriction)
2. Is registration reviewed by a human, or auto-approved once fields are filled?
3. Can the same person/identity register multiple times?
4. Can users pick their own role/permission level at signup?
5. What proof of identity is actually required? (email? phone? govt ID? nothing?)
6. Is the identity info actually VERIFIED — or just collected and trusted?
```

> 🚩 Biggest red flag: fields are **collected** (name, phone, etc.) but never actually **verified** — gives a false sense of security.

---

## 🕵️ Part 2 — Validate the Registration Process Itself

```
1. Can identity information be easily forged/faked?
   → fake email via temp-mail services, fake phone via SMS-receive sites,
     obviously fake names accepted without any check

2. Can the exchange of identity data be manipulated mid-registration?
   → intercept the registration request in Burp — can you tamper with
     fields like role, email, or verified=true before it's submitted?
```

---

## 🛠️ How to Test (Practical Steps)

```bash
# 1. Walk through registration normally, capture with Burp Proxy
# → note every field requested and whether each is actually verified

# 2. Try registering the same identity twice
email: test@test.com  → register again with same email
→ does it block, silently overwrite, or allow duplicates?

# 3. Try registering with obviously fake/throwaway info
- disposable email (e.g. from a temp-mail service)
- fake/invalid phone number
- fake name / DOB
→ does the app catch any of it, or accept everything blindly?

# 4. Intercept the registration request in Burp Repeater
# Look for tamperable fields:
role=user        → try role=admin
isVerified=false → try isVerified=true
accountType=free → try accountType=premium

# 5. Check if email/phone "verification" is actually enforced
# → can you access restricted features BEFORE clicking the verify link?
# → does the verify link use a predictable/guessable token?

# 6. Check for rate limiting / CAPTCHA on registration
# → script rapid repeated registrations, see if it's throttled at all
```

---

## 🔎 Common Weaknesses to Flag

```
❌ No CAPTCHA / rate limiting → mass account creation (bot abuse)
❌ Email "verified" flag trusted from client-side request, not server check
❌ Role/permission selectable and trusted from client input at registration
❌ No duplicate-identity check → same person makes unlimited accounts
❌ Verification token predictable/guessable (sequential IDs, weak randomness)
❌ Full account access granted BEFORE email/phone verification completes
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Can register as elevated role (admin/premium) via param tampering|🔴 Critical|
|Full account functionality usable before verification completes|🟠 High|
|Predictable/guessable email verification token|🟠 High|
|No rate limiting/CAPTCHA — mass fake account creation possible|🟡 Medium|
|Duplicate registration allowed with same identity, no real-world impact|🟢 Low / informational|
|Requirements properly match risk level, verification enforced server-side|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Register twice with the same email → check behavior
- Intercept registration request → tamper role/isVerified/accountType fields
- Try accessing protected pages before completing email verification
- Script 10-20 rapid registrations → check for rate limiting/CAPTCHA
- Use a disposable email/fake phone → see if it's accepted without any check
```

---

## 🔧 Remediation

- Match identity/verification requirements to the actual sensitivity of the app
- Always verify identity fields server-side — never trust client-submitted "verified" flags
- Never let the client choose its own role/permission level during registration
- Enforce CAPTCHA + rate limiting to prevent automated mass registration

---

_Source: OWASP WSTG v4.2 — WSTG-IDNT-02_