---

## title: Password Reset Broken Logic tags: [portswigger, web-security, authentication, password-reset, idor, burp-suite] category: Authentication difficulty: Practitioner lab-link: https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic status: ✅ Solved date:
---
# PortSwigger Lab: Password Reset Broken Logic


> [!info] Lab Category **Authentication → Other Mechanisms → Password Reset Broken Logic**

## 🎯 Objective

The lab's password-reset functionality is vulnerable to broken logic. The goal is to exploit this flaw to reset the password of the victim user **`carlos`** and log into their account.

**Test Credentials:** `wiener:peter` **Target Account:** `carlos`

---

## 🧠 Root Cause

The `POST /forgot-password?temp-forgot-password-token=...` request relies on a hidden `username` parameter in the request body to determine **whose password gets changed** — but the server **never validates the `temp-forgot-password-token`** against that username during this step.

> [!bug] The Flaw The token is only used to grant access to the _reset form itself_. Once on that form, the actual password-change request trusts a **client-controlled `username` field**, completely decoupled from the token that proves email ownership.

This is a classic case of **broken binding between authentication proof and the object being acted upon** — the server checks "is there a valid session for _a_ reset flow?" but not "does this token actually belong to the user named in this request?"

---

## 🛠️ Prerequisites

- Burp Suite (Community or Pro) with **Intercept/Proxy** running
- Browser configured to route traffic through Burp
- Lab instance credentials: `wiener:peter`

---

## 🧩 Step-by-Step Walkthrough (Official Solution)

### Step 1 — Trigger a Password Reset

With Burp running, click **Forgot your password?** and enter your own username (`wiener`).

![](screenshots/Pasted%20image%2020260812235452.png)

![](screenshots/Pasted%20image%2020260812235617.png)

You can find the email just by logging into your account with the provided credentials `(wiener:peter)`

---

### Step 2 — Access the Reset Email

Click the **Email client** button to view the password reset email.

![](screenshots/Pasted%20image%2020260813000152.png)

![](screenshots/Pasted%20image%2020260813000407.png)

Open the reset link and land on the reset-password form. Reset your password to any value to establish a baseline.

![](screenshots/Pasted%20image%2020260813002142.png)

---

### Step 3 — Analyze the Request in Burp

Go to **Proxy → HTTP History** and locate the requests/responses for the reset flow.

Key observations:

- The reset token is passed as a **URL query parameter**: `?temp-forgot-password-token=...`
- The `POST /forgot-password?temp-forgot-password-token=...` request body contains a **hidden `username` input**

Send this request to **Burp Repeater**.

![](screenshots/Pasted%20image%2020260813002511.png)

---

### Step 4 — Test Whether the Token Is Actually Validated

In Repeater, **delete the value** of `temp-forgot-password-token` in both:

- The URL query string
- The request body

Send the request.

> [!success] Result The password reset **still succeeds** — even with a blank token. This confirms the token is **not being checked** at this stage.

![](screenshots/Pasted%20image%2020260813002700.png)

You will need to send the request to the repeater and than repeat the request.

---

### Step 5 — Request a Fresh Reset

Back in the browser, trigger another password reset for `wiener` and open the new email link. Capture the `POST /forgot-password?temp-forgot-password-token=...` request again and send it to Repeater.

![](screenshots/Pasted%20image%2020260813003600.png)

---

### Step 6 — Exploit: Swap the Username

In Burp Repeater:

1. Delete the `temp-forgot-password-token` value (URL **and** body) — as before
2. Change the `username` parameter from `wiener` → `carlos`
3. Set `new-password` and `confirm-password` to any value of your choice
4. Send the request

> [!danger] Vulnerability Confirmed The application blindly accepts the request and resets **carlos's** password — with no token validation and no ownership check on the username field.

![](screenshots/Pasted%20image%2020260813010313.png)

---

### Step 7 — Log In as Carlos

In the browser, log in using:

- **Username:** `carlos`
- **Password:** _(the value you set in Step 6)_

Click **My account** to confirm access and solve the lab.

![](screenshots/Pasted%20image%2020260813214428.png)

---

## 🔄 Alternate Approach (My Solution)

I arrived at the same vulnerability via a slightly different path — without stripping the token first.

1. Used my own account (`wiener:peter`) and requested a password reset.
2. Opened the reset link from the email client and reached the reset-password form.
3. Filled in a new password and confirmation, but **intercepted the request before sending**.
4. In the intercepted request, kept the **valid, unexpired `temp-forgot-password-token`** intact — did _not_ strip it.
5. Changed only the `username` parameter: `wiener` → `carlos`.
6. Forwarded the request — the app accepted it and reset **carlos's** password, despite the token belonging to `wiener`'s reset session.
7. Logged into `carlos`'s account with the newly set password → **lab solved**.

![](screenshots/Pasted%20image%2020260813214325.png)

![](screenshots/Pasted%20image%2020260813214424.png)

### 🆚 Key Difference from the Official Solution

|Aspect|Official Solution|My Solution|
|---|---|---|
|Token handling|Stripped/blanked entirely|Left intact (valid, but for wrong user)|
|Proves|Token is **never validated**, period|Token is **not cross-checked against username**|
|Steps required|Extra verification step (blank token test)|Skips directly to the username swap|
|Outcome|Same — carlos's password reset|Same — carlos's password reset|

Both paths exploit the same underlying flaw: **the server trusts the `username` parameter instead of deriving the target account from the validated token.** The official walkthrough is more rigorous because it isolates _why_ the bug exists (token = completely unchecked), while my approach shows the _minimum_ tampering needed to exploit it (token can be valid-but-mismatched and the app still won't notice).

---

## 🩹 Remediation

- Never trust a client-supplied `username` (or any identity parameter) during a sensitive state-changing action like a password reset.
- The server should resolve the target account **server-side**, strictly from the token/reset-request record — the token should be the _single source of truth_ for identity in this flow.
- Reset tokens should be:
    - Single-use
    - Time-bound (short expiry)
    - Cryptographically random and unguessable
    - Invalidated immediately after use
- Reject any reset request where the token is missing, malformed, expired, or doesn't match a stored server-side record.

---

## 📌 Key Takeaways

> [!tip] Lessons Learned
> 
> - Broken authentication logic often hides in **secondary parameters** riding alongside a "secure" token — always inspect the _full_ request body, not just the obvious token field.
> - A security control that exists (the token) is meaningless if it isn't actually **enforced** at the point of impact.
> - Always test edge cases: what happens if you strip, blank, or swap individual parameters while keeping others valid?
> - This vulnerability class generalizes well beyond password resets — look for it anywhere an "identity-proving" token exists alongside a separately editable identity field (email change, MFA reset, account recovery, etc.)

---

## 🔗 References

- [PortSwigger Lab: Password reset broken logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)
- [PortSwigger Web Security Academy — Authentication](https://portswigger.net/web-security/authentication)

---

#writeup #ctf #burpsuite #idor #authbypass