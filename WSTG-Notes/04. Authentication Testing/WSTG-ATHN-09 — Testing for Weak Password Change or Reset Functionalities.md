## 🎯 What This Test Is For

Checks whether the **self-service password change/reset** flow can be subverted to take over an account that isn't yours. These flows are supposed to reduce admin overhead for users — but a weak one is basically an unauthenticated account-takeover button.

> 🔥 If a reset flow ever emails you your OLD password, or shows the password back to you on screen, that's not just a broken flow — it's proof the app is storing passwords in plaintext (or a decryptable format), which is its own critical finding.

---

## 🔑 3 Baseline Checks (Change AND Reset)

```
1️⃣ Scope     : can a user change/reset a password for an account that ISN'T theirs?
2️⃣ Subversion : can the process be manipulated (parameter tampering, IDOR)
                to target another user or an admin?
3️⃣ CSRF      : can the change/reset be triggered cross-site without consent?
```

### Test both flows separately — an app can lock down "change password" while leaving "forgot password" wide open.

## ⚠️ Important Caveat

### Where the reset info goes matters as much as what it is. Sending a reset link straight to a fixed, previously-registered email is strong. Anything that reveals the password directly in the app, or relies solely on a "secret question," pushes security back onto a weaker link in the chain — see **WSTG-ATHN-08** for scoring the security-question side of this.

## 🕵️ How to Test

### Setup

```
1. Create 2+ test accounts (User A, User B) if possible
2. Have a proxy (Burp/ZAP) ready to tamper with parameters
   (user IDs, emails, tokens) in the reset/change requests
```

---

### Test 1 — Account Scope & Subversion (Both Flows)

```
1. Trigger password change as User A — inspect the request
2. Try swapping the user identifier / email / token in the request
   to point at User B's account
3. Repeat targeting a known admin account if identifiable
```

✅ **Pass** — server-side ownership check rejects any mismatched target:

```
POST /change-password
{ "userId": "userA_id", "newPassword": "..." }
→ Server ignores/validates userId against the authenticated session
```

❌ **Fail** — request succeeds against another account:

```
POST /change-password
{ "userId": "userB_id", "newPassword": "Hacked123!" }
→ 200 OK — User B's password is now changed by User A
```

---

### Test 2 — CSRF on Change/Reset

```
1. Capture the password change request
2. Build a proof-of-concept auto-submitting form/page hosted off-site
3. Visit it while logged in as the victim (in a real test, simulate this yourself)
```

✅ Pass — request requires a valid, unpredictable **anti-CSRF token** tied to the session ❌ Fail — request succeeds with no token, or a token that's static/predictable/not validated server-side

---

### Test 3 — Password Reset: What's Required to Reset?

```
1. Start the "forgot password" flow
2. Note exactly what's asked for: email only? security question? both?
```

✅ Pass — reset requires something only the account owner has access to (verified email inbox), ideally alongside other layered checks for high-security apps ❌ Fail — reset relies on a single weak factor:

```
Reset requires: registered email address only
  → 100% of security rests on that email account
Reset requires: a weak "favorite color" security question
  → see WSTG-ATHN-08
```

---

### Test 4 — Password Reset: How Is the New/Reset Password Delivered?

```
1. Complete a password reset and observe EXACTLY what happens next
```

✅ **Best** — reset link/token is emailed to the on-file address, current password stays valid until the link is used:

```
Email: "Click here to reset your password: https://app.com/reset?token=<random>"
Old password still works until the link is clicked and confirmed
```

⚠️ **Weaker** — app forces an immediate password change after reset (attacker gets in, but locks the real user out — at least it's noisy)

❌ **Fail** — the reset tool displays or emails the actual (new or old) password in plaintext:

```
"Your password has been reset. Your new password is: Xk9#mP2q"
```

> Worst case: the OLD password is shown/emailed back — this proves passwords aren't stored hashed, which is a critical issue independent of the reset flow itself.

---

### Test 5 — Password Reset: Is the New Password Randomly Generated?

```
1. Trigger multiple resets on the same test account (or across accounts if possible)
2. Compare the generated passwords/tokens for patterns
```

✅ Pass — reset password/token is generated with a **cryptographically secure**, unpredictable algorithm ❌ Fail — generated values are short, sequential, timestamp-based, or otherwise guessable:

```
Reset #1: token=1000234
Reset #2: token=1000235
```

---

### Test 6 — Password Reset: Confirmation Before Committing

```
1. Trigger a password reset but DON'T click the emailed link
2. Try logging in with the OLD password
```

✅ Pass — old password still works; the reset only takes effect once the emailed link is visited/confirmed ❌ Fail — the password is reset immediately on request, before any confirmation step:

```
Just requesting a reset (no link click) already invalidates the current password
→ trivial DoS: anyone can lock out any user by email address alone
```

---

### Test 7 — Password Change: Is the Old Password Required?

```
1. Log in as a test user, go to "change password"
2. Check whether the current/old password must be re-entered
```

✅ Pass — old password is required to set a new one ❌ Fail — new password can be set with no verification of the old one:

```
POST /change-password
{ "newPassword": "Hacked123!" }
→ 200 OK — no oldPassword field required at all
```

> This is especially dangerous combined with session hijacking/fixation — an attacker who steals a live session can permanently lock the real owner out just by setting a new password, no old-password knowledge needed.

---

## 🔎 What to Look for While Testing

```
🔑 Request parameters → any user/account identifier that could be tampered with?
🔑 Anti-CSRF tokens    → present? validated server-side? tied to session?
🔑 Reset delivery      → shown on screen, emailed as plaintext, or a confirmable link?
🔑 Token randomness    → sequential, timestamp-based, or truly random?
🔑 Old password check  → required on the "change password" (logged-in) flow?
```

## For each issue found → confirm: does it apply to **change** (logged-in), **reset** (forgot password), or both flows?

## 🛠️ Full Test Checklist

```bash
# 1. Try changing/resetting ANOTHER user's password by tampering with
#    userId / email / token parameters in the request

# 2. Test CSRF: does change-password require an unpredictable, validated token?

# 3. Map the reset flow: what's required (email only? security Q? both?)

# 4. Observe reset delivery: shown in-app, emailed in plaintext, or a
#    confirmable emailed link with the old password still valid until clicked?

# 5. Trigger multiple resets, compare tokens/passwords for predictability

# 6. Request a reset but don't confirm it — check if the old password still works

# 7. On "change password" (logged in), confirm the OLD password is required
```

---

## 💡 Bug Bounty Relevance

| Finding                                                                      | Severity         |
| ---------------------------------------------------------------------------- | ---------------- |
| Can change/reset ANOTHER user's password (IDOR/parameter tampering)          | 🔴 Critical      |
| Reset tool displays/emails the password (old or new) in plaintext            | 🔴 Critical      |
| No CSRF protection on password change                                        | 🔴 Critical      |
| Password change doesn't require the old/current password                     | 🟠 High          |
| Reset token/password is predictable (sequential, timestamp-based)            | 🟠 High          |
| Password reset takes effect immediately without link-confirmation (DoS risk) | 🟡 Medium        |
| Reset relies solely on email with no other verification for a high-value app | 🔵 Low / Info    |
| Old-password required, CSRF protected, random tokens, confirm-before-reset   | ✅ Not vulnerable |

---

## ⚡ Quick Wins — Always Try First

```
- Tamper with the userId/email param in a change-password request to
  target a different account
- Check if change-password works with NO old-password field submitted
- Strip/remove the CSRF token from a change-password request and resend
- Request several password resets back-to-back, compare tokens for patterns
- Request a reset, then try logging in with the OLD password before
  clicking the emailed link
```

---

## 🔧 Remediation

- Always require the **current password** to complete a logged-in password change
- Enforce **server-side ownership checks** — never trust a client-supplied user/account identifier
- Protect change/reset endpoints with **anti-CSRF tokens**, validated server-side and bound to the session
- Deliver resets via a **confirmable emailed link with a cryptographically random token**, never by displaying/emailing the password itself
- Keep the **current password valid** until the reset link is actually used, to avoid trivial DoS via unsolicited reset requests
- Store passwords **hashed** (never plaintext/reversibly encrypted) — the reset flow should never be _capable_ of showing an old password back to anyone
- Consider requiring **re-authentication** or step-up verification before allowing sensitive account changes

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-09_