## 🎯 What This Test Is For

Off-the-shelf apps, routers, and admin panels often ship with **default logins** (`admin/admin`, `root/root`) that never get changed after install. Same problem applies to **new user accounts** — if the system auto-generates a predictable password and never forces a change, that's just as exploitable. Goal is to **find these unchanged/predictable credentials and confirm they still work.**

> 🔥 One of the oldest, laziest, and STILL most common ways into a system — no exploit needed, just someone who forgot to change `admin/admin`.

---

## 🧩 Two Angles of This Test

```
1️⃣ Default creds on known software/hardware
   → routers, admin portals, popular CMS/frameworks (WebLogic, Tomcat, etc.)

2️⃣ Default/predictable passwords on NEWLY created accounts
   → auto-generated passwords that follow a guessable pattern
```

---

## 🕵️ Part 1 — Testing Default Creds on Known Applications

### Step 1 — Identify the software/device

Use info-gathering techniques (banners, headers, error pages, favicon hashes) to fingerprint what you're looking at — e.g. "this is a Cisco router login" or "this is a WebLogic admin console."

### Step 2 — Check known default creds

```
- Search: "[product name] default credentials"
- Check vendor documentation
- Use reference sites (cirt.net, default-password databases)
```

### Step 3 — Try common admin usernames

```
admin
administrator
root
system
guest
operator
super
qa / test / test1 / testing
```

Try each as **both username AND password** in different combos.

### Step 4 — Try common weak/blank passwords

```
(blank/empty)
password
pass123
password123
admin
guest
```

### Step 5 — App-name-based guessing

If the app is called "Obscurity" → try:

```
obscurity / obscurity
```

Admin accounts are often named after the app or org itself.

### Step 6 — Use known contact/employee names

```
If email = jdoe@example.com
→ try username: jdoe
→ combine with common passwords above
→ check LinkedIn/social media for admin/IT staff names to guess usernames
```

### Step 7 — Check source code / JS for hardcoded hints

```
Look for logic like:
  if username == 'admin' → redirect /admin.asp
  else → redirect /index.asp

Also check:
- HTML comments
- JS files
- Backup directories (/backup, /old, /.git) for leftover source w/ creds
```

### ⚠️ Watch for Account Lockout

Repeated guesses on a known username (like `admin`) can **trigger a lockout** — which might be a real headache for the actual sysadmin. Be deliberate, not spray-and-pray, when testing named accounts like `admin`.

---

## 🕵️ Part 2 — Testing Default Passwords on New Accounts

### Step 1 — Learn the username/password format

```
Check the registration page for:
- min/max length rules
- expected username format (email-based? generated?)
```

### Step 2 — Figure out how usernames are generated

```
- User-chosen? → not predictable this way
- System-generated sequentially? (e.g. user7811, user7812...)
  → these CAN be fuzzed/enumerated
```

### Step 3 — Test if passwords are predictable

```
1. Create several new test accounts back-to-back
2. Compare the auto-generated passwords
3. Look for a pattern:
   - based on username?
   - based on timestamp/sequence?
   - same static default for everyone?
```

### Step 4 — Correlate & brute force

```
If pattern found → combine with enumerated usernames
→ attempt brute force using the predictable pattern
→ also try: username == password, or DOB-based guesses
```

---

## ⚪ Gray-Box Testing (if you have some access)

```
- Ask IT/devs what admin credentials are used & how they're managed
- Ask if default accounts were changed/disabled
- Check the user database directly for default/empty password fields
- Review source code for hardcoded credentials
- Check config files for stored usernames/passwords
- Review the password-generation policy for new accounts
```

---

## 🛠️ Full Test Checklist

```bash
# 1. Fingerprint the target application/device (info gathering phase)

# 2. Check known default creds from vendor docs / CIRT.net

# 3. Try common admin usernames × common passwords manually first
admin:admin
admin:password
root:root
admin: (blank)

# 4. If no lockout risk, script it with a wordlist
hydra -L usernames.txt -P passwords.txt target.com http-post-form \
  "/login:user=^USER^&pass=^PASS^:Invalid"

# 5. Use Burp Intruder for more controlled, rate-limited attempts
# (Sniper/Cluster bomb attack type on login form)

# 6. Check source, JS files, and backup dirs for hardcoded creds
curl https://target.com/app.js | grep -i "pass\|admin\|token"

# 7. Test new-account password predictability
# → create 3-5 accounts rapidly, compare generated passwords

# 8. Run Nikto for known default-credential findings on common software
nikto -h target.com
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Admin panel accessible with default/vendor credentials|🔴 Critical|
|Hardcoded credentials found in JS/source/backup files|🔴 Critical|
|New accounts get predictable auto-generated passwords, no forced change|🟠 High|
|Sequential/enumerable usernames combined with weak default passwords|🟠 High|
|Default account exists but properly disabled/requires forced reset|🟢 Low / informational|
|No default creds work, new-account passwords random & forced to change|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
admin:admin
admin:password
root:root
admin: (blank password)
<appname>:<appname>
Check /backup, /.git, JS files for leftover hardcoded creds
Create 2-3 test accounts back to back — compare generated passwords
```

---

## 🔧 Remediation

- Force a password change on first login for all default/new accounts
- Disable or rename built-in default accounts wherever possible
- Never hardcode credentials in source, comments, or config files left accessible
- If auto-generating passwords, ensure they're cryptographically random, not pattern-based
- Implement rate limiting / lockout policy on login attempts (balanced to avoid easy DoS of legit users)

---

_Source: OWASP WSTG v4.2 — WSTG-ATHN-02_