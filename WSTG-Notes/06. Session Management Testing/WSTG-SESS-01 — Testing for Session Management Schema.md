## 🎯 What This Test Is For

HTTP is stateless — so apps use **cookies/session tokens** to remember who you are across requests. If those tokens are predictable, tamperable, or leak in plaintext, an attacker can **forge or hijack a session** without ever knowing the password. Goal is to **analyze how session tokens are built, and try to forge one that the app accepts as valid.**

> 🔥 If you can predict or forge someone's session token, you don't need their password — you just BECOME them.

---

## 🧩 The General Attack Pattern

```
1️⃣ Cookie Collection      → gather lots of cookie samples
2️⃣ Cookie Reverse Engineering → figure out HOW the cookie is generated
3️⃣ Cookie Manipulation      → forge a valid one (may need brute-forcing)
```

Plus a separate, different attack:

```
🧨 Cookie Overflow → not forging, but overflowing a memory buffer to
                       crash/exploit the app (a totally different bug class)
```

---

## 🕵️ Phase 1 — Cookie Collection

Map out how the app uses cookies before attacking anything:

```
1. How many cookies does the app use?
   → surf the app, log every Set-Cookie: which page set it, domain,
     value, attributes

2. Which parts of the app CREATE or MODIFY a cookie?
   → note which cookies stay constant vs which change, and WHAT
     triggered the change

3. Which parts of the app REQUIRE a given cookie?
   → try accessing a page without the cookie, or with a modified
     value — what breaks?
```

> 💡 Build a spreadsheet: cookie name → set by which page → required by which pages → observed values/attributes. Tedious but pays off fast once you start reverse engineering.

---

## 🔎 Black-Box Baseline Checks (Always Ask These)

```
✅ Are all Set-Cookie directives tagged Secure?
✅ Does any cookie operation happen over unencrypted HTTP?
✅ Can the cookie be forced over unencrypted transport?
✅ Are any cookies persistent (stored to disk, not just RAM)?
✅ What Expires time is used — is it reasonable?
✅ Are session-only cookies actually configured as transient (no Expires)?
✅ What Cache-Control settings protect the cookie (HTTP/1.1 and HTTP/1.0)?
```

---

## 🕵️ Phase 2 — Session Token Structure & Info Leakage

### Look for cleartext or lightly-obfuscated data inside the token

```
Cleartext example:
192.168.100.1:owaspuser:password:15:58

Same data, different encodings — recognize these patterns:
Hex:     3139322E3136382E3130302E313A6F776173...
Base64:  MTkyLjE2OC4xMDAuMTpvd2FzcHVzZXI6cGFz...
MD5:     01c2fc4f0a817afd8366689bd29dd40a
```

```
Hybrid example (partially readable, partially encoded):
owaspuser:192.168.100.1:a7656fafe94dae72b1e1487670148412
```

**What to check:**

```
- Are parts of the token static across sessions? (username? IP?)
- Is confidential info stored in clear text OR easily-decoded form?
- What can you DEDUCE just from the token's structure/length/charset?
- Does changing ONE input (e.g. login from a different IP) change
  ONLY the corresponding portion of the token? → confirms what that
  segment represents
```

---

## 🕵️ Phase 3 — Predictability & Randomness Analysis

```
1. Get many session tokens under the SAME conditions
   (same username/password/IP) at roughly the SAME TIME
   → isolates whether time is a hidden seed

2. Check: do identical login conditions produce IDENTICAL tokens?
   → if yes, that's a MASSIVE red flag (fully deterministic)

3. Check variable portions for incremental patterns
   → sequential counters? timestamp-based?

4. Watch for hash-like variable segments
   → may indicate time or another variable is being HASHED as a seed
   → still potentially crackable if the seed space is small
```

**Key questions:**

```
- Are session IDs provably random, or reproducible given the same inputs?
- Are they resistant to statistical/cryptanalytic attack?
- Which parts are time-linked?
- Can you predict the NEXT ID if you know the algorithm + prior IDs?
```

---

## 🕵️ Phase 4 — Cookie Reverse Engineering (4 Properties a Good Cookie Needs)

```
1️⃣ Unpredictability  → enough randomness that forging is infeasible
2️⃣ Tamper resistance → app validates integrity (not just IsAdmin=No→Yes)
3️⃣ Expiration        → critical cookies expire and get deleted, not replayable forever
4️⃣ Secure flag        → transmitted only over HTTPS
```

### Breaking Down a Structured Cookie

```
ID=5a0acfc7ffeb919:CR=1:TM=1120514521:LM=1120514521:S=j3am5KzC4v01ba3q

ID → hex value
CR → small integer
TM/LM → large integers (interesting: they're IDENTICAL — try modifying
         one and see what happens!)
S → alphanumeric
```

**Checks to run:**

```
- What character set is used? Numeric? Hex? Alphanumeric?
- What happens if you insert OUT-OF-CHARSET characters?
- Is the cookie made of sub-parts? What delimiters separate them?
- Even with NO visible delimiters, comparing many samples can reveal
  structure (fixed-length segments, repeating patterns)
```

> ⏱️ Always record the EXACT time a cookie was captured — if the server uses a timestamp as part of the value, you'll need this to correlate.

---

## 🕵️ Phase 5 — Brute Force Feasibility

```
Ask:
- How long would brute-forcing ALL possible session IDs actually take?
- Is the ID space (length × charset) large enough vs the session's valid lifespan?
- Are there rate limits/delays between connection attempts using
  different session IDs?
```

> 🔑 Short session ID + long validity window = brute force is realistic. Long/high-entropy session ID + short validity window = brute force is impractical.

---

## ⚪ Gray-Box Testing (Source/Config Access)

```
✅ Session ID NOT derived from predictable data (IP, username, linear counter)
✅ Uses strong crypto (e.g. AES-256 or equivalent) for generation
✅ Token length ≥ 50 characters
✅ Defined session timeout appropriate to app sensitivity
✅ Cookie configured as:
   - non-persistent (RAM only, no disk storage)
   - Secure    → Set-Cookie: cookie=data; path=/; domain=.aaa.it; secure
   - HttpOnly  → Set-Cookie: cookie=data; path=/; domain=.aaa.it; HttpOnly
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Collect cookies across the whole app, log Set-Cookie details
curl -I https://target.com/login

# 2. Check for Secure / HttpOnly flags
curl -I https://target.com/ | grep -i "set-cookie"

# 3. Force cookie transmission over HTTP — does the app still accept it?
curl -I http://target.com/ -b "session=<captured_value>"

# 4. Collect many tokens under identical login conditions, diff them
for i in {1..20}; do
  curl -s -c - https://target.com/login -d "user=test&pass=test" | grep session
done

# 5. Try decoding suspicious token segments
echo "<token_segment>" | base64 -d
echo "<token_segment>" | xxd -r -p

# 6. Tamper an unsigned-looking value (e.g. IsAdmin=No → IsAdmin=Yes)
curl -H "Cookie: IsAdmin=Yes; session=<token>" https://target.com/admin

# 7. Use Burp Sequencer to statistically analyze session token randomness
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Session token predictable/reproducible from known inputs (login hijack)|🔴 Critical|
|Unsigned cookie value tamperable to escalate privilege (IsAdmin=Yes)|🔴 Critical|
|Session cookie missing Secure flag, transmittable over HTTP|🟠 High|
|Session cookie missing HttpOnly, readable via JS (XSS-chainable)|🟠 High|
|Session token contains cleartext/lightly-encoded sensitive data|🟡 Medium|
|Long session validity with small ID space (brute-forceable)|🟠 High|
|Token is high-entropy, signed/tamper-resistant, properly flagged|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Check Set-Cookie headers for Secure and HttpOnly flags
- Log in multiple times under identical conditions, diff the tokens
- Try decoding token segments as Base64/Hex/MD5
- Tamper any obviously unsigned value (IsAdmin, role, etc.)
- Force the cookie over HTTP — does the app still accept it?
- Feed the token through Burp Sequencer for a quick randomness check
```

---

## 🔧 Remediation

- Generate session tokens using a cryptographically secure random generator (not linear/predictable algorithms)
- Never embed sensitive data directly in the token — reference it server-side instead
- Always set `Secure` and `HttpOnly` flags on session cookies
- Enforce reasonable session length + timeout combination to make brute force infeasible
- Sign/HMAC any cookie values that must remain tamper-proof
- Use token length ≥ 50 characters with strong entropy (e.g. AES-256-based generation)

---

_Source: OWASP WSTG v4.2 — WSTG-SESS-01_