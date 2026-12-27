# PortSwigger Lab: User Role Controlled by Request Parameter

|Field|Details|
|---|---|
|**Category**|Access Control|
|**Difficulty**|Apprentice|
|**Tools**|Burp Suite (Proxy with response interception)|
|**Objective**|Delete the user `carlos` via the admin panel|
|**Test Credentials**|`wiener:peter`|
|**Admin Panel Path**|`/admin`|

---

## Overview

The admin panel at `/admin` determines whether a user is an administrator using an `Admin` cookie that is set on login. Because this value is sent to the client and trusted on subsequent requests without any server-side verification against the actual user's role, it is a forgeable client-side control. An attacker only needs to intercept the login response and flip `Admin=false` to `Admin=true` before it reaches the browser; the server then treats the forged cookie as authoritative for every later request, including the one that loads the admin panel.

The attack has three steps:

1. **Confirm access is denied:** Browse to `/admin` as a normal user and verify it is inaccessible.
2. **Intercept the login response and modify the cookie:** Use Burp's response interception to catch the `Admin=false` cookie being set and change it to `Admin=true`.
3. **Access the panel and delete the user:** Load `/admin` with the forged cookie and delete `carlos`.

---

## Step 1: Confirm the Admin Panel Is Inaccessible

1. Open the lab and browse directly to:

```
https://<lab-id>.web-security-academy.net/admin
```

2. Observe that access is denied, since no `Admin=true` cookie is present yet.

> **Screenshot 1:** Access denied response at `/admin`

![](screenshots/Pasted%20image%2020261227213723.png)

---

## Step 2: Intercept the Login Response

1. With Burp running, go to the login page.
2. In **Proxy**, turn on **Intercept** and additionally enable **response interception** (Proxy > Options, or the toggle for intercepting server responses).
3. Log in with the test credentials:

```
Username: wiener
Password: peter
```

4. Submit the login form, then forward the intercepted **request** in Burp as usual.

> **Screenshot 2:** Burp Proxy showing the login request being forwarded

![](screenshots/Pasted%20image%2020261227214238.png)

5. With response interception active, Burp now pauses the **response** before it reaches the browser. Observe that it sets the cookie:

```http
Set-Cookie: Admin=false
```

> **Screenshot 3:** Intercepted response showing `Set-Cookie: Admin=false`

![](screenshots/Pasted%20image%2020261227214318.png)

---

## Step 3: Modify the Cookie and Forward the Response

1. In the intercepted response, change the cookie value:

```http
Set-Cookie: Admin=true
```

2. Forward the modified response so the browser receives `Admin=true` instead of `Admin=false`.

> **Screenshot 4:** Modified response with `Set-Cookie: Admin=true` before forwarding

![](screenshots/Pasted%20image%2020261227214357.png)

---

## Step 4: Access the Admin Panel and Delete carlos

1. Turn off Burp's intercept so the browser can load normally.
2. Browse to `/admin` again:

```
https://<lab-id>.web-security-academy.net/admin
```

3. The admin panel now loads, since the browser holds the forged `Admin=true` cookie and the server trusts it without re-verifying the user's actual role.

> **Screenshot 5:** Admin panel loaded with the forged `Admin=true` cookie

![](screenshots/Pasted%20image%2020261227215256.png)

4. Locate the user `carlos` in the list of accounts and click **Delete**.
5. Confirm the deletion completes and the lab is marked as solved.

> **Screenshot 6:** Lab solved banner

![](screenshots/Pasted%20image%2020261227215406.png)

---

## Key Takeaways

- A role or permission value that is stored in a client-controlled cookie (or any other client-supplied value) can be modified by the client, since the browser has no reason to treat it as tamper-proof and the server in this case does not either.
- Intercepting and modifying the server's **response**, not just the request, is sometimes necessary when the value to forge is set by the server itself rather than supplied by the client in the first place.
- The presence of a cookie named `Admin` is itself a strong signal that the application is making an authorization decision based on client-supplied state, which should always be treated as a candidate for tampering during testing.
- As with the other access control labs, the underlying flaw is that privilege is decided from data the client can alter, rather than being re-derived from the authenticated user's actual stored role on each request.

---

## Remediation

- Never use a client-controlled cookie, parameter, or header as the basis for an authorization decision. Store the user's role server-side, associated with their authenticated session, and look it up fresh on every request.
- Treat every value received from the client, including cookies the server itself previously set, as untrusted on receipt, and re-validate the user's actual permissions against a trusted, server-side source for every privileged action.
- Use signed or encrypted session tokens (opaque session identifiers backed by server-side state) rather than storing role information directly in a cookie that could be read or modified.
- Enforce server-side authorization checks on every request to privileged functionality, independent of anything the client claims about its own role.

---

## References

- [PortSwigger: User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)
- [PortSwigger: Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [OWASP: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)