# PortSwigger Lab: User ID Controlled by Request Parameter

| Field                | Details                                  |
| -------------------- | ---------------------------------------- |
| **Category**         | Access Control                           |
| **Difficulty**       | Apprentice                               |
| **Tools**            | Burp Suite (Proxy, Repeater)             |
| **Objective**        | Obtain the API key for the user `carlos` |
| **Test Credentials** | `wiener:peter`                           |
| **Victim Username**  | `carlos`                                 |

---

## Overview

The account page identifies which user's data to display using an `id` parameter taken directly from the request, rather than deriving it from the authenticated session. This is a horizontal privilege escalation vulnerability: the application correctly verifies that a user is logged in, but it does not verify that the `id` being requested actually belongs to that logged-in user. Because of this, simply changing the `id` parameter to another user's username is enough to view that user's own account page, including any sensitive data it displays, such as their API key.

The attack has two steps:

1. **Identify the parameter:** Log in and observe that the account page URL contains the logged-in user's own username in an `id` parameter.
2. **Swap the parameter for the victim's username:** Change `id` to `carlos` and retrieve his API key from the resulting page.

---

## Step 1: Log In and Locate the id Parameter

1. Log in with the test credentials:

```
Username: wiener
Password: peter
```

2. Go to **My account**. Note that the URL (or the underlying request) includes an `id` parameter set to the logged-in user's own username, for example:

```
GET /my-account?id=wiener HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

3. The page displays `wiener`'s account details, including his API key, confirming this parameter controls whose data is shown.

> **Screenshot 1:** Account page showing `wiener`'s details and API key

![](screenshots/Pasted%20image%2020261227223810.png)

---

## Step 2: Send the Request to Repeater and Swap the id

1. Send the `GET /my-account?id=wiener` request to **Repeater**.
2. Change the `id` parameter's value from `wiener` to `carlos`:

```http
GET /my-account?id=carlos HTTP/1.1
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
```

3. Send the request.

---

## Step 3: Retrieve carlos's API Key

The response displays `carlos`'s account page, including his API key, even though the request was made using `wiener`'s own authenticated session. This confirms the server never checked that the `id` parameter matched the logged-in user.

> **Screenshot 2:** Response showing `carlos`'s account details and API key

![](screenshots/Pasted%20image%2020261227224015.png)

**Identified API key:** `<carlos-api-key>`

---

## Step 4: Submit the API Key to Solve the Lab

1. Go back to the lab's account page (or the designated submission field) and submit the recovered API key.
2. Confirm the lab is marked as solved.

> **Screenshot 3:** Lab solved banner

![](screenshots/Pasted%20image%2020261227224145.png)

---

## Key Takeaways

- Horizontal privilege escalation occurs when a user can access another user's data at the same privilege level, as opposed to vertical privilege escalation, which involves gaining a higher privilege level (such as admin rights).
- Trusting a client-supplied identifier (`id=wiener`) to decide whose data to return, instead of deriving the identity from the authenticated session, is a common root cause of this class of vulnerability, often called an Insecure Direct Object Reference (IDOR).
- Any parameter in a URL or request body that resembles a username, user ID, or account reference should be tested by substituting another user's identifier while authenticated as a different, lower-privileged account.
- The impact here is data exposure, retrieving another user's API key, rather than account takeover or functionality abuse, but a leaked API key can often be used to perform further actions on the victim's behalf depending on what the key grants access to.

---

## Remediation

- Never trust a client-supplied identifier to determine whose data to return or modify; derive the subject of the request from the authenticated session on the server, and ignore or validate any `id`-style parameter against that session's own identity.
- If an endpoint genuinely needs to accept a target identifier (for example, an admin viewing other users' data), explicitly verify that the authenticated user is authorized to access the specified resource before returning it.
- Apply this same server-side ownership check consistently across every endpoint that accepts an identifier, not just the most obviously sensitive ones.
- Avoid using predictable identifiers (such as usernames) as direct lookup keys for sensitive data where possible, and treat any identifier as potentially guessable or enumerable by an attacker.

---

## References

- [PortSwigger: User ID controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter)
- [PortSwigger: Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [OWASP: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP: Insecure Direct Object References](https://owasp.org/www-community/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet)