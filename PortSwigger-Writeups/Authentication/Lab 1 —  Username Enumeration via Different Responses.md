# Username Enumeration via Different Responses

**Category:** Authentication → Password-based
**Difficulty:** Apprentice
**Lab Link:** [PortSwigger Lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
**Tools:** Burp Suite (Proxy + Intruder)

> **Status:** ✅ Solved

---

## Objective

This lab is vulnerable to username enumeration and password brute-forcing. It has one account whose username and password both exist in PortSwigger's candidate wordlists.

To solve it: enumerate a valid username, brute-force that user's password, then log in and access the account page.

---

## Background

Username enumeration happens when an app behaves differently depending on whether a submitted username actually exists — even if login still fails overall. Tell-tale signs: different error messages, different status codes, or different response lengths/times. A secure login should return one identical generic error no matter what went wrong.

---

## Walkthrough

### 1. Baseline request

With Burp's proxy running, submit a random username/password on the login page and capture the `POST /login` request.

```
POST /login
username=test&password=test
```

The error message is specific: **"Invalid username"** — this alone hints the app leaks whether a username exists.

![Baseline request](screenshots/Pasted%20image%2020260808203450.png)

### 2. Send to Intruder

In **Proxy → HTTP history**, find the `POST /login` request, highlight the `username` value, and send it to **Intruder**.

![Send to Intruder](screenshots/Pasted%20image%2020260808203720.png)

### 3. Set payload position (username)

In **Positions**, click **Clear §** and mark only the `username` parameter:

![Payload position - username](screenshots/Pasted%20image%2020260808203913.png)

Attack type: **Sniper**. Leave the password static for now.

> **Note:** Don't jump to Cluster Bomb here — enumerating the username first is far cheaper than testing every username/password combination.

### 4. Load username wordlist

In **Payloads**, select **Simple list** and paste the [candidate usernames](https://portswigger.net/web-security/authentication/auth-lab-usernames). Click **Start attack**.

![Username wordlist loaded](screenshots/Pasted%20image%2020260808204029.png)

### 5. Find the valid username

Sort the results by the **Length** column. Every failed attempt returns `Invalid username` — except one, which returns `Incorrect password` and has a different length. That's the valid account.

![Valid username found](screenshots/Pasted%20image%2020260808205017.png)

Note the username down. In this case it is "ae"

### 6. Set payload position (password)

Back in **Positions**, clear §, set `username` to the value you just found, and mark `password` instead:

```
username=identified-user&password=§invalid-password§
```

![Payload position - password](screenshots/Pasted%20image%2020260808205143.png)

### 7. Brute-force the password

In **Payloads**, replace the list with the [candidate passwords](https://portswigger.net/web-security/authentication/auth-lab-passwords).

![Password wordlist loaded](screenshots/Pasted%20image%2020260808204744.png)

Start the attack, then check the **Status** column. Almost all requests return `200`; one returns **`302`** — a redirect, meaning login succeeded.

![Correct password found](screenshots/Pasted%20image%2020260808205343.png)

### 8. Log in

Use the identified username and password to log in (or use Burp's "Request in browser"). Open **My Account** — the lab should now show as solved.

![Lab solved](screenshots/Pasted%20image%2020260808205439.png)

---

## Root Cause & Impact

The app returns two distinct error messages — `Invalid username` vs `Incorrect password` — which splits the login into two independently attackable steps instead of one. This lets an attacker first build a list of valid accounts, then brute-force each one's password much more efficiently, leading to account takeover.

---

## Remediation

- Return one identical generic error for both cases: "Invalid username or password."
- Keep the message, status code, and response time consistent regardless of outcome.
- Add rate limiting / account lockout / CAPTCHA after repeated failed attempts.

---

## Takeaways

Always check raw response length, status code, and body in Burp — visible text can be misleading. Enumerate the username first, then brute-force the password; it's far more efficient than a combined attack. Small inconsistencies are often the entire vulnerability.

---

## References

- [PortSwigger Lab: Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
- [PortSwigger: Enumerating usernames with Burp Suite](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/authentication-mechanisms/enumerating-usernames)