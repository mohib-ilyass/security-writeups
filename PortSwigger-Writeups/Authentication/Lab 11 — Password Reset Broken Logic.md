# PortSwigger Lab: Password Reset Broken Logic

| Field                | Details                                                               |
| -------------------- | --------------------------------------------------------------------- |
| **Category**         | Authentication                                                        |
| **Difficulty**       | Apprentice                                                            |
| **Tools**            | Burp Suite (Proxy, Repeater)                                          |
| **Objective**        | Reset Carlos's password, then log in and access his "My account" page |
| **Test Credentials** | `wiener:peter`                                                        |
| **Victim Username**  | `carlos`                                                              |

---

## Overview

The password reset feature sends a reset link containing a token to the user's email address. The application should verify that token when the new password is submitted. In this lab, it does not. The reset request accepts a `username` parameter, and the server applies the new password to that account without checking the token.

Because the token is never validated, an attacker can request a reset for their own account, remove the token from the submitted request, and change the `username` to `carlos`.

The attack has three steps:

1. **Trigger a reset for your own account:** Observe how the reset flow works and where the token appears.
2. **Test token validation:** Remove the token and confirm that the password change still succeeds.
3. **Reset Carlos's password:** Submit a reset request with no token and `username=carlos`, then log in as Carlos.

> **Screenshot 1:** Burp Proxy showing the `POST /forgot-password` request with the hidden `username` field
>![](screenshots/Pasted%20image%2020261217185144.png)

---

## Step 1: Trigger a Reset for Your Own Account

1. With Burp running, click **Forgot your password?** and enter `wiener`.
2. Click **Email client** to open the reset email.
3. Click the reset link and set a new password for `wiener`.
4. In **Proxy > HTTP history**, review the requests for the reset flow. Note that:
   - The reset link contains the token as a URL query parameter, such as `temp-forgot-password-token=<token>`.
   - The request that submits the new password includes a hidden `username` field.
5. Send the `POST /forgot-password?temp-forgot-password-token=<token>` request to **Repeater**.

> **Screenshot 2:** HTTP history showing the password submission request with the hidden `username` field
>
> ![](screenshots/Pasted%20image%2020261217185200.png)

---

## Step 2: Confirm the Token Is Not Checked

1. In Repeater, delete the value of `temp-forgot-password-token` from the URL and from the request body.
2. Send the request and confirm that the password change still succeeds.

This shows that the server does not verify the token when the new password is submitted.

> **Screenshot 3:** Repeater request with the token removed and a successful response
>
> ![](screenshots/Pasted%20image%2020261217185424.png)

---

## Step 3: Reset Carlos's Password

1. In the browser, request another password reset for `wiener`. Send the new `POST /forgot-password` request to **Repeater**, so the attack uses a fresh request.
2. In Repeater, remove the token from the URL and the request body.
3. Change the `username` parameter from `wiener` to `carlos`.
4. Set the new password to a value you control, then send the request.

```http
POST /forgot-password HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=carlos&temp-forgot-password-token=&new-password-1=<new-password>&new-password-2=<new-password>
```

> **Screenshot 4:** Repeater request with `username=carlos`, no token, and the new password
>![](screenshots/Pasted%20image%2020261217185508.png)

> **Screenshot 5:** Response confirming the password change
>![](screenshots/Pasted%20image%2020261217185558.png)

---

## Step 4: Log In as Carlos and Solve the Lab

1. In the browser, log in with `carlos` and the new password.
2. Click **My account** to complete the lab.

> **Screenshot 6:** Carlos's account page after login & Lab Solved banner
>![](screenshots/Pasted%20image%2020261217185653.png)
> 
---

## Key Takeaways

- A password reset token is only useful if the server verifies it on submission. Checking it only when the link is opened is not enough.
- Hidden form fields such as `username` are controlled by the client. The server must tie the reset to the account that owns the verified token, not to a value the user can change.
- Testing each parameter in Repeater, including removing values entirely, quickly reveals missing checks.

---

## Remediation

- Verify the reset token on every request that changes the password, and reject requests where the token is missing or invalid.
- Bind the token to a specific account on the server, and do not accept the account identifier from the client at the reset step.
- Expire tokens after a short time and invalidate them after a single use.
- Do not reveal whether an account exists through the reset flow, and send a notification to the account owner when the password changes.

---

## References

- [PortSwigger: Password reset broken logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)
- [PortSwigger: Authentication](https://portswigger.net/web-security/authentication)
- [OWASP: Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)