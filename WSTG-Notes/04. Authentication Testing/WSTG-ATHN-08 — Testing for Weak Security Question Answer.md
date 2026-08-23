## 🎯 What This Test Is For

Checks whether **"secret" security questions** (used for password recovery or as a second factor) actually protect the account — or whether the answers are guessable, brute-forcible, or just publicly available on the user's social media.

> 🔥 A security question scheme is only as strong as its **weakest question** — one bad "What's your favorite color?" question can undo an otherwise solid password policy.

---

## 🔑 2 Ways Questions Get Generated (Both Are Risky)

```
1️⃣ Pre-generated  : app picks from a fixed list — often too simple/predictable
2️⃣ Self-generated : user writes their own — often too easy or literally useless
```

### Whichever method is used, the real question is always the same: could someone OTHER than the account holder answer it?

## ⚠️ Important Caveat

### A lockout mechanism isn't automatically a fix. Locking the account after X wrong security-answer attempts _does_ stop brute forcing — but it also hands an attacker a free **Denial of Service** button against a legitimate user. Treat "how it locks out" as its own thing to test, not a free pass.

## 🕵️ How to Test

### Setup

```
1. Create a new test account (or start "I don't remember my password" flow)
2. Try this multiple times / with multiple accounts to collect
   as many DIFFERENT security questions as possible
```

### Test 1 — Weak Pre-Generated Questions

```
1. Walk through account creation / forgot-password flow
2. Collect every question offered from the dropdown/list
3. Classify each one:
```

✅ **Pass** — questions require info that isn't public, guessable, or brute-forcible:

```
"What was the name of your first pet, spelled backwards + your childhood street number?"
```

❌ **Fail** — questions fall into known-weak categories:

```
"What is your mother's maiden name?"     → known to family/friends
"What is your favorite color?"           → easily guessable, small answer set
"Favorite high school teacher's name?"   → brute-forceable via common name lists
"What is your favorite movie?"           → publicly discoverable on social media
```

> Categorize every collected question as: **known-to-others**, **guessable**, **brute-forcible**, or **publicly discoverable**. Flag the app if even one offered question fits any category.

---

### Test 2 — Weak Self-Generated Questions

```
1. During account setup / recovery config, check if the app lets
   the USER write their own question and answer
2. If usernames are enumerable (see WSTG-IDNT-04), try to enumerate
   OTHER users' self-generated questions via the forgot-password flow
```

✅ Pass — app restricts users to a vetted, pre-approved question list only ❌ Fail — arbitrary user-authored questions accepted, including nonsense/self-defeating ones seen in the wild:

```
"What is 1+1?"
"What is your username?"
"My password is S3cur|ty!"
```

> If self-generated questions ARE used in the forgot-password flow and account enumeration is possible, expect to harvest several genuinely broken questions this way with little effort.

---

### Test 3 — Brute-Forcible Answers & Lockout Behavior

```
1. Count how many questions must be answered (1 is common; sensitive
   apps may require 2+)
2. Submit repeated WRONG answers to a single security question
3. Note: does the app allow unlimited attempts, or does it lock out
   after N tries?
```

✅ Pass — reasonable attempt limit enforced (blocks brute force) without creating an easy DoS vector against other users ❌ Fail — unlimited guesses allowed:

```
Attempt 1: "Blue"     → wrong
Attempt 2: "Red"      → wrong
Attempt 3: "Green"    → wrong
... (no lockout, no rate limit, no CAPTCHA)
Attempt 47: "Purple"  → ACCESS GRANTED
```

> Also flag the inverse failure: a lockout so aggressive/easy to trigger that an attacker can lock out legitimate users just by submitting a handful of wrong answers on their account.

---

### Test 4 — Exploiting the Scheme (Attacker Walkthrough)

```
1. If the user CAN choose their own question, pick the one with:
   - A publicly searchable answer (search engine / social media)
   - A factual, look-up-able answer (first school, birth city, etc.)
   - A SMALL possible-answer set (e.g. "first car model" → rankable
     by statistical likelihood/popularity)
2. Determine your guess budget (unlimited? lockout after N?)
3. Rank likely answers by frequency/statistics and attempt in that order
```

## The goal: prove that with public info + a bit of research, the "secret" answer isn't secret at all.

---

## 🔎 What to Look for While Testing

```
🔑 Question source     → is it pre-generated, self-generated, or a mix?
🔑 Answer space size   → how many realistic answers exist for this question?
🔑 Public discoverability → can Google / social media surface the answer?
🔑 Attempt limiting    → is there a lockout, rate limit, or CAPTCHA on answer attempts?
🔑 Number required     → 1 question, or 2+ for higher-value accounts?
```

## For each weak question found → confirm: is it used for **password reset**, **step-up/2FA verification**, or both?

## 🛠️ Full Test Checklist

```bash
# 1. Create multiple test accounts / run forgot-password flow repeatedly
#    to collect the full list of available security questions

# 2. Classify every question:
#    - Known to family/friends?
#    - Guessable (small answer set)?
#    - Brute-forcible (common-name/word lists exist)?
#    - Publicly discoverable (social media, public records)?

# 3. Check if self-generated questions are allowed
#    - If yes, and usernames are enumerable, harvest real user questions

# 4. Test attempt limiting on answer submission
#    - Unlimited guesses? Lockout after N? Lockout too aggressive (DoS risk)?

# 5. Count how many questions are required to complete recovery/verification
```

---

## 💡 Bug Bounty Relevance

| Finding                                                                 | Severity         |
| ----------------------------------------------------------------------- | ---------------- |
| Unlimited attempts on security question answers (no lockout/rate limit) | 🔴 Critical      |
| Only 1 weak, publicly-discoverable question gates account recovery      | 🟠 High          |
| Self-generated questions allowed + usernames enumerable                 | 🟠 High          |
| Pre-generated question list includes guessable/small-answer-set items   | 🟡 Medium        |
| Lockout mechanism trivially triggerable against other users (DoS)       | 🟡 Medium        |
| Only common/pop-culture questions offered, no genuinely private options | 🔵 Low / Info    |
| Multiple strong questions required, sane rate-limiting, no DoS vector   | ✅ Not vulnerable |

---

## ⚡ Quick Wins — Always Try First

```
- Walk the forgot-password flow and list every question offered
- Check if any question matches: mother's maiden name, favorite color,
  favorite team/movie, first pet, first school
- Try to self-generate a throwaway question like "What is 1+1?"
- Submit 10-20 wrong answers in a row and see if anything stops you
- Search your own test answers on Google/social media to see how findable they are
```

---

## 🔧 Remediation

- Avoid security questions as a **sole** recovery/verification mechanism — pair with email/SMS verification or MFA
- If used, restrict to a **vetted list** of genuinely low-discoverability questions — no favorite colors, teams, movies, or maiden names
- **Disallow self-generated** questions, or heavily validate them against trivial/short/keyword-based answers
- Require **multiple questions** answered correctly for sensitive account actions, not just one
- Implement **rate limiting / progressive delays** on answer attempts — but calibrate lockout thresholds so they can't be weaponized as a DoS against other users
- Consider treating security questions as **defense-in-depth only**, never as a standalone authentication factor

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-08_