## 🎯 What This Test Is For

Checks whether the SAME user accounts can be reached through **other, weaker doors** — a mobile site, a call center, a partner site, an old staging environment — even when the primary website's authentication is rock solid. An attacker doesn't need to break your front door if a side window is left open.

> 🔥 A perfectly secured `https://www.example.com/myaccount/` means nothing if `http://m.example.com/myaccount/` shares the same accounts, skips TLS entirely, and has a weaker password recovery flow.

---

## 🔑 Alternative Channels Come in Two Flavors

```
1️⃣ Other WEBSITES        : mobile-optimized site, accessibility site, alt-language
                            site, partner site sharing accounts, dev/UAT/staging
2️⃣ Non-web CHANNELS      : mobile app, desktop app, call center, IVR / phone tree
```

### Not in scope for THIS test: alternate content on the SAME site (no-JS, no-cookies, no-plugin fallbacks) — those belong to primary-channel testing, not here.

## ⚠️ Important Caveat

### Out of scope ≠ irrelevant. Even if you're not authorized to actively test an alternative channel, its mere **existence** should be documented — it can undermine confidence in the primary  channel's security and may justify follow-up testing once scope is expanded.

## 🕵️ How to Test

### Setup

```
1. Fully complete primary-channel authentication testing FIRST
   (registration, login, logout, password reset/change, elevated-privilege
   auth, lockout, etc.) — you need this as the baseline to compare against
```

### Step 1 — Identify Other Channels

```
Look for mentions/links to alternative channels in:
- Homepage, "Contact Us", Help/FAQ pages, support articles
- Terms & Conditions, Privacy Notice
- robots.txt and sitemap.xml
- HTTP proxy logs from earlier testing — grep for:
  "mobile", "android", "blackberry", "ipad", "iphone",
  "mobile app", "e-reader", "wireless", "auth", "sso", "single sign on"
- Search engines: other domains/sites from the same org with
  similar homepage content or their own login mechanism
```

✅ Useful outcome — you've built a list of candidate channels (mobile subdomain, partner site, call center number, app store listing, etc.) to investigate further

---

### Step 2 — Confirm Shared Accounts / Functionality

```
For EACH candidate channel found, check:
1. Do accounts/credentials work the same across this channel and the primary?
2. Does it expose the same, similar, or extra functionality?
```

✅ Pass — channel is fully separate (different accounts, no shared functionality) — likely out of scope for this test ❌ Relevant — channel shares user accounts or account-related functionality with the primary site:

```
Primary:  https://www.example.com/myaccount/  (TLS, standard auth)
Mobile:   http://m.example.com/myaccount/     (NO TLS, same accounts,
                                                weaker password recovery)
```

---

### Step 3 — Enumerate Authentication Functionality Per Channel

```
Build a comparison grid across every confirmed channel:
```

|Primary|Mobile|Call Center|Partner Site|
|---|---|---|---|---|
|Register|Yes|–|–|–|
|Log in|Yes|Yes|Yes (SSO)|–|
|Log out|–|–|–|–|
|Password reset|Yes|Yes|–|–|
|Change password|–|Yes|–|–|

> Anything a channel offers EXTRA (mobile has "change password" but no "log out" above), or handles differently, is worth digging into — extra functionality on a weaker channel is exactly how these get exploited.

```
Also note SESSION behavior across channels:
- Are cookies scoped to a shared parent domain?
- Are concurrent sessions allowed across different channels
  (but maybe blocked on the SAME channel)?
```

---

### Step 4 — Pay Special Attention to Human-Operated Channels

```
Call centers / IVR / phone trees are especially high-risk because
identity verification is often WEAKER than the website:
- What does the operator ask to verify identity? (DOB, last 4 of SSN,
  address — often guessable/available from breaches)
- Can a password be reset or account details changed over the phone?
- Is there a callback/verification step, or is it a single conversation?
```

❌ Fail — call center will reset a password or reveal account info based on info that's easy for an attacker to obtain elsewhere

---

### Step 5 — Review and Test (Within Scope)

```
1. Document EVERY alternative channel found, even if marked
   "information only" or "out of scope" in the final report
2. If a channel IS in scope (or scope gets expanded after discussion
   with the channel's owners), run the FULL authentication test suite
   against it — same tests as the primary channel — and compare
```

## The deliverable either way: a clear picture of whether every door into the same accounts is equally locked.

---

## 🔎 What to Look for While Testing

```
🔑 Protocol downgrade   → does the alt channel skip TLS entirely?
🔑 Weaker recovery flow → simpler questions, fewer verification steps?
🔑 Extra functions      → does the alt channel expose actions the primary doesn't?
🔑 Shared session scope → cookies/sessions overlapping across channels?
🔑 Human verification   → call center / IVR identity checks weaker than the website?
```

## For each channel found → confirm: does it **share accounts** with the primary site, and if so, how does its auth strength compare?

## 🛠️ Full Test Checklist

```bash
# 1. Fully test primary channel auth first (baseline)

# 2. Search for alternative channels via:
#    - site content (FAQ, T&Cs, privacy notice)
#    - robots.txt / sitemap.xml
#    - proxy log keyword search (mobile, app, sso, auth, wireless, etc.)
#    - search engines for related org domains

# 3. For each candidate channel, confirm shared accounts/functionality

# 4. Build a feature-comparison grid: register / login / logout /
#    reset / change password, per channel

# 5. Check session/cookie scope overlap across channels

# 6. Pay extra attention to call center / IVR identity verification strength

# 7. Document every channel found, in-scope or not

# 8. Where in scope: run the FULL WSTG-ATHN test suite against the
#    alternative channel and compare results to the primary
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Alternative channel shares accounts but transmits credentials without TLS|🔴 Critical|
|Call center resets password/account using easily-obtainable info|🔴 Critical|
|Alternative channel has materially weaker password reset/recovery|🟠 High|
|Alternative channel exposes extra sensitive functionality not on primary|🟠 High|
|Session/cookie scope unexpectedly shared across channels with weaker one|🟡 Medium|
|Alt channel exists and is documented but genuinely equal in security|✅ Not vulnerable|
|Alt channel identified but out of scope — documented as informational only|🔵 Info|

---

## ⚡ Quick Wins — Always Try First

```
- Grep old proxy logs for "mobile", "app", "sso", "auth", "wireless"
- Check robots.txt and sitemap.xml for hidden subdomains/paths
- Search "[company name] mobile login" / "[company name] partner login"
- Check if the mobile/alt site loads over plain HTTP
- Call the support line (if authorized) and ask what's needed to reset
  a password or verify identity
```

---

## 🔧 Remediation

- Apply a **single, consistent authentication policy** across every channel that shares user accounts — mobile, partner sites, call centers, apps — all included
- Enforce **TLS everywhere**, with no alternative channel falling back to plaintext
- Ensure password reset/recovery strength is **identical** across channels, not weakest-link
- Align **available functionality** across channels — don't let a secondary channel expose actions (like "change password") that the primary restricts
- For call centers/IVR, use identity verification **at least as strong** as the web flow — avoid relying on easily-obtained personal details alone
- Periodically **re-discover** alternative channels (new mobile apps, new partner integrations, forgotten staging sites) as part of ongoing security review, not just a one-time audit

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-10_