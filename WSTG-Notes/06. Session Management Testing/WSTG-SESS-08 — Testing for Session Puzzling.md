## 🎯 What This Test Is For

**Session Puzzling** (a.k.a. Session Variable Overloading) happens when an app reuses the SAME session variable for MULTIPLE different purposes across different parts of the code. If an attacker can set that variable in one context (an unrelated, unprotected page) and the app later trusts it in a totally different context (an authenticated/privileged check), they can trick the app into thinking they're authenticated — without ever logging in.

> 🔥 No password guessing, no token theft — just abusing sloppy variable reuse to trick the app into a state it never meant to allow.

---

## 🧩 What This Can Lead To

```
🔓 Bypass authentication entirely — impersonate a legitimate user
⬆️ Privilege escalation — even in an otherwise "solid" access control setup
⏭️ Skip steps in a multi-phase process (e.g. checkout, verification wizard)
🎯 Indirectly manipulate server-side values in unpredictable ways
🗝️ Reach code paths/attacks that seemed unreachable from normal navigation
```

---

## 🧠 The Core Bug Pattern

```
Page A (public, unprotected):
  sets session["identity"] = <some value, often user-controlled>

Page B (meant to be protected):
  checks: if session["identity"] exists → treat user as authenticated
```

## The developer assumed `session["identity"]` could ONLY be set through the real login flow. But if it's ALSO set by some other, unrelated, publicly-reachable page — that assumption breaks completely.

## 🎯 Classic Example — Password Reset Bypass

```
1. Attacker visits the PUBLIC password reset page
2. That page asks for username/email, and — as part of its own logic —
   populates a session variable with identity-related info
   (e.g. session["username"] = <submitted value>)
3. Attacker does NOT complete the reset flow — just walks away
4. Attacker now navigates to a PRIVILEGED page
5. That page's authentication check just looks for:
   "does session['username'] exist?" → YES → grants access
6. Attacker is now treated as that user, without ever passing a
   real login check
```

## The vulnerability isn't in either page in isolation — it's in the fact that **both pages trust and manipulate the same session variable for different reasons.**

## 🕵️ How to Test (Black-Box)

This is one of the trickier tests to do black-box, because it requires exploring unusual PAGE SEQUENCES, not just individual pages in isolation.

```
1. Enumerate ALL session variables the app sets
   → use a proxy (Burp/ZAP), watch cookies/session state changes
     as you navigate every part of the app

2. For each session variable, map:
   - WHERE is it SET? (which pages/actions populate it?)
   - WHERE is it READ/TRUSTED? (which pages/checks rely on it?)

3. Look for variables that are:
   - Set by MULTIPLE different, unrelated pages
   - Set by a PUBLIC/unauthenticated entry point
   - Later trusted by a PRIVILEGED/authenticated check

4. Try accessing pages in an UNEXPECTED ORDER:
   - Visit public/unrelated pages first that might set session state
   - THEN jump directly to a privileged page
   - See if the "leftover" session state from step 1 grants
     unintended access
```

> ⚠️ Honest caveat: black-box testing for this is genuinely difficult and a bit "lucky guess"-driven, since you're testing unusual SEQUENCES of pages, not a single request. Cast a wide net — try password reset flows, multi-step wizards, "remember me" flows, and any page that sets session data based on user input BEFORE full authentication.

---

## ⚪ Gray-Box Testing (Much More Effective)

If you have source code access, this becomes far easier — **the recommended approach whenever possible.**

```
1. Search the codebase for every place session variables are SET
   grep -rn "session\[" ./src
   grep -rn "session\.set\|Session\[\|HttpSession" ./src

2. Search for every place they are READ/TRUSTED for security decisions
   grep -rn "session\[.*\].*==\|if.*session\[" ./src

3. For each variable name, check: is it set in MORE than one
   distinct logical context/purpose?
   → e.g. "userID" set both after real login AND during a
     password-reset lookup = red flag

4. Trace whether an unauthenticated code path can populate a
   variable that an authenticated code path later trusts
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Map session variables via proxy while browsing normally
# → Burp: watch Set-Cookie / session state changes per page

# 2. Specifically test flows that touch identity BEFORE full auth:
#    - password reset / forgot password
#    - "remember me" / stay logged in flows
#    - multi-step registration wizards
#    - email verification flows
#    - guest checkout → account creation transitions

# 3. After partially completing one of these flows (without finishing
#    it), try jumping DIRECTLY to a privileged/authenticated page
curl -b cookies.txt https://target.com/account/dashboard

# 4. If source is available, grep for session variable reuse patterns
grep -rn "session\[" ./src | sort | uniq -c | sort -rn
# → variables appearing across many different files/contexts are
#   worth manually reviewing first

# 5. Try multi-step processes out of order — jump to step 3 of a
#    wizard without completing steps 1-2, see what session state
#    is assumed to already be present
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Authentication bypass via session variable set by an unrelated public page|🔴 Critical|
|Privilege escalation via reused session variable across different roles/contexts|🔴 Critical|
|Multi-step process (checkout, verification) skippable via session state reuse|🟠 High|
|Session variable reused for multiple purposes, but no exploitable impact found|🟡 Low / informational|
|Every session variable scoped to a single, consistent purpose|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Partially interact with password reset / forgot password flow, then
  jump straight to an authenticated page
- Map every point a session variable gets set — look for reuse across
  unrelated pages
- Try accessing multi-step wizards out of order
- If source is available: grep for session variable names appearing
  in more than one unrelated file/module
```

---

## 🔧 Remediation

- Each session variable should be used for **ONE consistent, well-defined purpose** — never reused across unrelated features
- Use clearly distinct variable names per context (e.g. `reset_username` vs `authenticated_userID`) instead of a shared generic one
- Authenticated/privileged checks should verify a DEDICATED, explicitly-set "is authenticated" flag/session state — never infer authentication from the mere presence of an identity-related variable that could be set elsewhere
- Perform source code review specifically looking for this pattern — it's very hard to catch via black-box testing alone

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-08_