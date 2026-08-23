## 🎯 What This Test Is For

Lockout mechanisms exist to stop **brute force attacks** — repeated guessing of passwords, 2FA codes, or security question answers. Too weak (no lockout, or CAPTCHA that's easily bypassed) → brute force works. Too strict (locks forever, no self-recovery) → legit users get denied access or the app becomes DoS-able. Goal is to **test if lockout actually triggers correctly, and whether the unlock process itself can be abused.**

> 🔥 A successful brute force = full account takeover, with all the access and functionality that account has.

---

## ⚖️ The Balance This Test Is Really About

```
🔓 Too weak    → unlimited guesses → brute force succeeds
🔒 Too strict  → locks forever / hard to recover → legit users locked out,
                 or attacker weaponizes lockout as a DoS against real users
```

## Typical healthy range: **5–10 failed attempts** before lockout, **5–30 min** lockout duration (or self-service/admin unlock).

## 🕵️ Part 1 — Testing the Lockout Trigger

> ⚠️ Only do this on an account you're OK losing access to — save it for the end of your test plan if you only have one account. **Step-by-step approach (find the actual threshold):**

```
1. Fail login 3x → then log in correctly → succeeds?
   → lockout does NOT trigger at 3 attempts

2. Fail login 4x → then log in correctly → succeeds?
   → lockout does NOT trigger at 4 attempts

3. Fail login 5x → then try correct password
   → "Your account is locked out" → confirms trigger = 5 attempts

4. Wait 5 min → try correct password → still locked?
5. Wait 10 min → try correct password → still locked?
6. Wait 15 min → try correct password → succeeds?
   → confirms auto-unlock window = 10–15 minutes
```

> This binary-search-style approach pins down BOTH the failure threshold AND the unlock duration precisely.

---

## 🕵️ Part 2 — Testing CAPTCHA (if used instead of / alongside lockout)

CAPTCHA is often used as a brute-force mitigation — but it's frequently implemented badly. **CAPTCHA should never fully replace a lockout mechanism.**

### Common CAPTCHA Flaws

```
❌ Trivially easy challenge (basic arithmetic, tiny question pool)
❌ Server checks HTTP response code, not actual solve success
❌ Server-side logic defaults to "success" on error/edge cases
❌ CAPTCHA result never actually validated server-side
❌ Input field processed/validated improperly (injectable)
```

### How to Test CAPTCHA

```
1. Try to automate/solve the CAPTCHA (assess real difficulty)
2. Submit the form WITHOUT solving CAPTCHA via the normal UI
3. Deliberately fail the CAPTCHA on purpose — does it still proceed?
4. Replay/submit directly via proxy (Burp) skipping client-side CAPTCHA entirely
   → does server-side actually enforce it, or just trust the client?
5. Fuzz the CAPTCHA input field with injection payloads/special chars
6. Check image alt-text, filename, or hidden fields for the CAPTCHA answer
7. Re-submit a PREVIOUSLY solved/known-good CAPTCHA response
8. Clear cookies — does that reset/bypass the CAPTCHA trigger?
   (relevant if CAPTCHA only appears after N failures)
9. If CAPTCHA is step 1 of a multi-step login, try jumping straight to step 2
   (submit username/password directly, skip the CAPTCHA step entirely)
10. Check alternate endpoints (e.g. mobile API) that might skip CAPTCHA
    entirely while the web UI enforces it
```

> 🔁 Repeat this whole CAPTCHA/lockout test against EVERY function that should have it: login, 2FA code entry, security questions, password reset, etc. — not just the main login form.

---

## 🕵️ Part 3 — Testing the Unlock Mechanism

Once an account is locked, HOW it gets unlocked matters just as much as the lockout itself.

```
Common unlock methods:
- Secret/security questions
- Emailed unlock link
- Time-based auto-unlock
- Manual admin unlock
```

**What to check:**

```
✅ Is the unlock link unique and one-time-use?
   → if guessable/reusable/predictable → attacker can brute-force
     the unlock mechanism itself, or replay it in batches

✅ Does unlocking require actual identity verification?
   → or can anyone who knows the username trigger/complete it?

⚠️ Unlock ≠ password recovery — don't confuse the two, but they
   SHOULD follow similarly strict security practices
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Binary-search the lockout threshold (3, 4, 5 failed attempts...)
# → confirm exact trigger point

# 2. Time the auto-unlock window (5 min, 10 min, 15 min checks)

# 3. Test CAPTCHA bypass via direct proxy submission (skip client-side JS)
curl -X POST https://target.com/login \
  -d "username=test&password=wrong&captcha="   # omit captcha entirely

# 4. Check if client-side JS lockout can just be disabled
# → Burp: intercept and strip any client-side lockout logic/flags

# 5. Test unlock link — is it guessable/sequential/reusable?
# Try reusing an old unlock link after account is unlocked again

# 6. Repeat entire lockout+CAPTCHA test against:
- Login
- 2FA code entry
- Security question flow
- Password reset flow
```

---

## 💡 Bug Bounty Relevance

| Finding                                                                      | Severity         |
| ---------------------------------------------------------------------------- | ---------------- |
| No lockout mechanism at all — unlimited login attempts                       | 🔴 Critical      |
| CAPTCHA bypassable via direct request (server never validates it)            | 🔴 Critical      |
| Unlock link guessable, reusable, or missing identity verification            | 🟠 High          |
| Client-side-only lockout (JS), bypassable by disabling JS / direct requests  | 🟠 High          |
| Lockout threshold present but very high (50+ attempts) — weak but functional | 🟡 Medium        |
| Lockout mechanism cannot be weaponized to DoS other users' accounts          | ✅ Good sign      |
| Reasonable threshold (5-10), proper server-side CAPTCHA, secure unlock flow  | ✅ Not vulnerable |

---

## ⚡ Quick Wins — Always Try First

```
- Fail login 5-10x, check if/when lockout triggers
- Submit login request via Burp WITHOUT solving CAPTCHA at all
- Check CAPTCHA image alt-text / hidden fields for the answer
- Try jumping straight past a multi-step CAPTCHA flow
- Check if unlock email link is sequential/guessable/reusable
- Check mobile API endpoints for missing CAPTCHA enforcement
```

---

## 🔧 Remediation

**Unlock method — lowest to highest assurance:**

```
1. Time-based lockout/unlock
2. Self-service unlock (emailed link to registered address)
3. Manual admin unlock
4. Manual admin unlock + positive identity verification
```

**Design considerations:**

- Lockout threshold: **5–10** failed attempts is typical (too low = annoys real users, too high = helps attackers)
- Lockout duration: **5–30 minutes** is a reasonable compromise
- CAPTCHA should **supplement**, never **replace**, lockout
- Always validate CAPTCHA server-side — never trust client-side success flags
- Ensure admin-unlock flows can't be weaponized into a mass-lockout DoS against all users
- Admins should have their own recovery path in case their account gets locked too

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-03_