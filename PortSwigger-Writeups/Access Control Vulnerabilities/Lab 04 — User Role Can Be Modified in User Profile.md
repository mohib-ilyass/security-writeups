# PortSwigger Lab: User Role Can Be Modified in User Profile

|Field|Details|
|---|---|
|**Category**|Access Control|
|**Difficulty**|Apprentice|
|**Tools**|Burp Suite (Proxy, Repeater)|
|**Objective**|Delete the user `carlos` via the admin panel|
|**Test Credentials**|`wiener:peter`|
|**Admin Panel Path**|`/admin`|

---

## Overview

The admin panel at `/admin` restricts access to users whose `roleid` equals `2`. The account's email-update feature returns the full user object, including the `roleid` field, in its JSON response, revealing exactly how the application identifies administrators. Because the endpoint that handles the email update accepts a JSON body and does not restrict which fields it will process, it is vulnerable to mass assignment: an attacker can simply add a `"roleid":2` field to the request body being used to update their email address, and the server updates that field too, alongside the email, with no check that the user is allowed to change their own role.

The attack has three steps:

1. **Trigger the profile-update response and inspect it:** Update the account email and observe that the response includes a `roleid` field.
2. **Inject the privileged field into the request:** Resend the email-update request with `"roleid":2` added to the JSON body.
3. **Access the panel and delete the user:** Load `/admin` with the elevated role and delete `carlos`.

---

## Step 1: Log In and Locate the Email Update Feature

1. Log in with the test credentials:

```
Username: wiener
Password: peter
```

2. Go to **My account**.
3. With Burp running, locate the form or field used to update the account's email address.

> **Screenshot 1:** My account page with the email field highlighted

![](screenshots/Pasted%20image%2020261227215906.png)

---

## Step 2: Observe the roleid in the Response

1. Submit an email address update, for example `wiener@example.com`.
2. In **Proxy > HTTP history**, locate the request and its response. The response body contains the full user object as JSON, including the `roleid` field, for example:

```json
{
  "username": "wiener",
  "email": "wiener@example.com",
  "roleid": 1
}
```

3. This confirms that `roleid` is the field the application uses to decide admin access, and that a `roleid` of `2` is required to reach `/admin`.

> **Screenshot 2:** Response showing the `roleid` field with its current value

![](screenshots/Pasted%20image%2020261227220131.png)

---

## Step 3: Inject roleid into the Request

1. Send the email-update request to **Repeater**.
2. Add `"roleid":2` into the JSON body of the request, alongside the email field:

```http
PUT /my-account/change-email HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/json
Cookie: session=<session-cookie>

{"email":"wiener@example.com","roleid":2}
```

3. Send the request.

---

## Step 4: Confirm the Role Change

The response reflects the updated user object, now showing `roleid` set to `2`:

```json
{
  "username": "wiener",
  "email": "wiener@example.com",
  "roleid": 2
}
```

This confirms the server accepted the unexpected field and updated the role alongside the email, with no validation that a regular user is permitted to change it.

> **Screenshot 3:** Response confirming `roleid` has changed to `2`

![](screenshots/Pasted%20image%2020261227220513.png)

---

## Step 5: Access the Admin Panel and Delete carlos

1. Browse to:

```
https://<lab-id>.web-security-academy.net/admin
```

2. The admin panel now loads, since the account's `roleid` is `2`.

> **Screenshot 4:** Admin panel loaded after the role change

![](screenshots/Pasted%20image%2020261227220625.png)

3. Locate the user `carlos` in the list of accounts and click **Delete**.
4. Confirm the deletion completes and the lab is marked as solved.

> **Screenshot 5:** Lab solved banner

![](screenshots/Pasted%20image%2020261227220659.png)

---

## Key Takeaways

- This is a mass assignment (over-posting) vulnerability: an endpoint built to update one field (email) blindly accepts and applies any field present in the request body, including sensitive ones like `roleid` that were never meant to be client-editable.
- A response that echoes back internal fields such as `roleid` is a strong signal during testing: it tells an attacker exactly which field controls privilege, even before they try to modify it.
- Binding an incoming request body directly onto an internal data model (common in frameworks that auto-map JSON to objects) without an explicit allowlist of permitted fields is what makes mass assignment possible.
- As with the previous access control labs, the underlying issue is that an authorization decision (`roleid == 2`) is made from data that a normal, non-privileged user was able to set themselves.

---

## Remediation

- Explicitly define and enforce an allowlist of fields that a given endpoint is permitted to update (for example, only `email`), and ignore or reject any other field present in the request body, rather than binding the whole request directly onto the internal data model.
- Never allow privilege-related fields (roles, permissions, account flags) to be set or changed through user-facing update endpoints; changes to such fields should require a separate, properly authorized administrative action.
- Avoid returning internal or sensitive fields (such as `roleid`) in API responses unless the client genuinely needs them, to reduce the information available to an attacker probing the application.
- Review all endpoints that perform object binding from client-supplied JSON or form data for unintended mass assignment, especially where frameworks automatically map request bodies onto database models.

---

## References

- [PortSwigger: User role can be modified in user profile](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile)
- [PortSwigger: Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [OWASP: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP: Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)