# 2FA Simple Bypass

**Category:** Authentication → Multi-factor
**Difficulty:** Apprentice
**Tools:** Burp Suite (Proxy), Browser

> **Status:** ✅ Solved

## 🎯 Objective
This lab's two-factor authentication can be bypassed. We already have a valid username and password for `carlos`, but no access to his 2FA verification code. The goal is to bypass the second factor and reach Carlos's account page.

## 📖 Background
Most 2FA implementations follow this flow: submit credentials → server verifies password → redirect to a code-entry page → server verifies the code → grant access.

The vulnerability appears when the server treats the user as "logged in" after step one, and only relies on the front-end route (the `/login2` page) to gate access to the second factor. If protected pages like `/my-account` don't check whether the 2FA step was actually completed, an attacker can just skip straight to them.

---

## 🚶‍♂️ Walkthrough

### 1. Learn the normal flow with your own account
Log in with your own credentials (`wiener:peter`). After submitting the password you're redirected to `/login2`, which asks for a 4-digit code. Open the built-in email client to grab the code and complete the login — you land on `/my-account`.

Fill the username and password to login to your account:

![Login with own credentials](screenshots/auth-lab1-1.png)

You will directed to the login2. Enter the security code sent to your email client (this is visible when you click `Email Client`):

![Enter security code](screenshots/Pasted%20image%2020260815180132.png)

After Entering the correct security code, you are redirected to `my-account`:

![Redirected to my-account](screenshots/Pasted%20image%2020260815180052.png)

### 2. Start the login as Carlos
Log out, then log in with Carlos's leaked credentials: `carlos:montoya`.

![Login as Carlos](screenshots/Pasted%20image%2020260815180556.png)

The app accepts the password and redirects you to `/login2` — same as before, asking for a verification code.

![Redirected to login2 as Carlos](screenshots/Pasted%20image%2020260815180755.png)

### 3. Skip the OTP page entirely
Instead of hunting for the code, test whether the server actually requires it. While still sitting on the `/login2` page, manually edit the browser's address bar and navigate directly to the account page, e.g.:

`/my-account`

![Navigate directly to my-account](screenshots/Pasted%20image%2020260815180933.png)

> **⚠️ Key Insight**
> The server already considered the session "logged in" the moment the password was accepted. The OTP page is only a UI checkpoint — it isn't re-verified server-side before serving protected pages.

### 4. Access granted
The page loads without ever asking for the code — you're viewing Carlos's account directly.

![Access granted - Carlos's account](screenshots/Pasted%20image%2020260815181054.png)

Lab status flips to Solved. 🎉

---

## 🛑 Root Cause & Impact

> **🚨 Root Cause**
> The server elevates the session to "authenticated" right after the first factor (password) succeeds, and never re-checks a "2FA passed" flag before serving sensitive pages. The second factor is enforced only by the front-end redirect to `/login2`, not by the back end.

**Impact:** Anyone who obtains a valid username/password — via phishing, credential stuffing, or a data breach — can fully bypass 2FA by simply requesting the authenticated URL directly. The second factor provides no real protection.

## 🛡️ Remediation
- Maintain a server-side session flag (e.g. `mfa_verified = false`) that is only flipped to `true` once the OTP is correctly validated.
- Require that flag on every protected endpoint, not just the route that renders the OTP form.
- Treat the pre-2FA session as a distinct, low-privilege state that cannot fetch account data or perform actions.

## 🧠 Takeaways
A working-looking UI flow doesn't guarantee server-side enforcement. Always test what happens when you skip a step in a multi-step process by requesting later pages directly — broken access control is often hiding behind an assumption that *"the user will follow the intended path."*

## 🔗 References
- PortSwigger Lab: 2FA simple bypass
- PortSwigger: Multi-factor authentication vulnerabilities

#Authentication #PortSwigger #2FA #BrokenAccessControl