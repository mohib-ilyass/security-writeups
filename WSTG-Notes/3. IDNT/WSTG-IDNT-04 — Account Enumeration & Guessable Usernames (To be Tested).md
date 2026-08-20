## 🎯 What This Test Is For

Web apps sometimes reveal whether a username exists through different error messages, response times, or URL patterns. This lets attackers build a list of valid usernames — then brute force passwords against them.

> 💡 Key idea: App should return **identical responses** for wrong username AND wrong password. Any difference = username enumeration vulnerability.

---

## 🔥 The Core Vulnerability

**Vulnerable app — different messages:**

```
Valid user + wrong password   → "The password is not correct"
Wrong user + wrong password   → "User not recognized"
```

Attacker now knows which usernames are valid. ✅ Finding.

**Secure app — same message always:**

```
Valid user + wrong password   → "Invalid credentials"
Wrong user + wrong password   → "Invalid credentials"
```

No difference = no enumeration possible. ✅ Correct.

---

## 🕵️ 7 Ways to Enumerate Users

---

### 1️⃣ Login Error Messages

```
# Test 1 — valid user, wrong password
POST /login  →  "The password is not correct"

# Test 2 — invalid user, wrong password  
POST /login  →  "User not recognized"
```

Different messages = username enumeration 🎯

---

### 2️⃣ URL Parameters

```
# Bad user
http://target.com/err.jsp?User=baduser&Error=0

# Good user — different error code
http://target.com/err.jsp?User=gooduser&Error=2
```

Error code changes = user exists 🎯

---

### 3️⃣ URI Probing

```bash
# User exists — 403 Forbidden
curl http://target.com/account1   → 403

# User doesn't exist — 404 Not Found
curl http://target.com/account2   → 404
```

403 = user exists but you can't access it 🎯

---

### 4️⃣ Password Reset / Forgot Password

```
# Valid username
"Your password has been sent to your registered email"

# Invalid username
"Invalid username: email address not found"
```

Different messages on forgot password = enumeration 🎯

---

### 5️⃣ Page Title Analysis

```html
# Valid user wrong password
<title>Invalid password</title>

# Invalid user
<title>Invalid username</title>
```

Different page titles = enumeration 🎯

---

### 6️⃣ Response Time Analysis

Valid username → app checks password → takes longer Invalid username → app stops early → responds faster

```bash
# Measure response time difference
curl -w "%{time_total}" -X POST https://target.com/login \
  -d "user=validuser&pass=wrongpass"

curl -w "%{time_total}" -X POST https://target.com/login \
  -d "user=invaliduser&pass=wrongpass"
```

Significant time difference = valid user confirmed 🎯

---

### 7️⃣ Guessing Username Patterns

Companies often use predictable username formats:

```
Sequential:   CN000100, CN000101, CN000102
Name based:   fmercury → rtaylor, jsmith
Email based:  firstname.lastname@company.com
REALM based:  R1001, R1002, R2001
```

---

## 🛠️ How to Test in Burp Suite

```
1. Go to login page
2. Try valid username + wrong password → note exact response
3. Try invalid username + wrong password → note exact response
4. Compare:
   - Response message text
   - Response length (Content-Length header)
   - HTTP status code
   - Response time
   - Page title
5. Any difference = username enumeration vulnerability

6. Send to Burp Intruder
7. Use username wordlist → find which usernames return different response
```

**Burp Intruder setup:**

```
Attack type: Sniper
Payload: username wordlist
grep match: response difference (e.g. "password incorrect" vs "user not found")
```

---

## 🔍 Also Check Forgot Password

```
1. Go to forgot password page
2. Enter valid username/email → note response
3. Enter invalid username/email → note response
4. Any difference in message = enumeration vulnerability
```

---

## ⚠️ Important Warning

> Enumeration testing can **lock accounts** after too many failed attempts. Also your IP can be banned by WAF/IPS. Always check if account lockout policy exists before running automated tests.

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Different login error messages|🟠 Medium|
|Username enumeration via forgot password|🟠 Medium|
|Response time based enumeration|🟡 Low-Medium|
|Sequential/guessable usernames|🟠 Medium|
|Enumeration + no rate limiting = brute force possible|🔴 High|

---

## ⚡ Quick Test — Always Try on Login Pages

```
1. Try admin/wrongpassword → note message
2. Try xyznotauser123/wrongpassword → note message
3. Compare responses — any difference = report it
4. Try forgot password with both → compare responses
```

---

_Source: OWASP WSTG v4.2 — Section 4.3.4_