# PortSwigger Lab: Unprotected Admin Functionality

|Field|Details|
|---|---|
|**Category**|Access Control|
|**Difficulty**|Apprentice|
|**Tools**|Browser (no Burp Suite required)|
|**Objective**|Delete the user `carlos` via the admin panel|
|**Admin Panel Path**|`/administrator-panel`|

---

## Overview

The application exposes an admin panel with no access control at all: it does not check whether the requesting user is logged in, let alone whether they hold an administrator role. The only thing standing between an anonymous visitor and the admin functionality is that its URL is not linked from anywhere in the normal application. However, the path is disclosed in `robots.txt`, a file intended to tell search engine crawlers which paths not to index. Ironically, listing a sensitive path there to keep it out of search results instead reveals its exact location to anyone who checks the file.

The attack has two steps:

1. **Discover the hidden path:** Read `robots.txt` to find the disallowed admin panel path.
2. **Access the panel and delete the user:** Navigate directly to that path and use the admin panel's delete function on `carlos`.

---

## Step 1: Discover the Admin Panel Path via robots.txt

1. Open the lab in the browser.
2. Append `/robots.txt` to the lab's URL, for example:

```
https://<lab-id>.web-security-academy.net/robots.txt
```

3. The file's `Disallow` directive discloses the path to the admin panel, for example:

```
User-agent: *
Disallow: /administrator-panel
```

> **Screenshot 1:** Browser showing the contents of `robots.txt`

![](screenshots/Pasted%20image%2020261227212050.png)

---

## Step 2: Access the Admin Panel

1. In the address bar, replace `/robots.txt` with the disclosed path:

```
https://<lab-id>.web-security-academy.net/administrator-panel
```

2. The admin panel loads directly, with no login prompt or access-control check of any kind.

> **Screenshot 2:** Admin panel loaded without authentication

![](screenshots/Pasted%20image%2020261227212259.png)

---

## Step 3: Delete the User carlos

1. In the admin panel, locate the user `carlos` in the list of accounts.
2. Click **Delete** next to `carlos`.

> **Screenshot 3:** Admin panel with `carlos` selected for deletion

![](screenshots/Pasted%20image%2020261227212355.png)

3. Confirm the deletion completes and the lab is marked as solved.

> **Screenshot 4:** Lab solved banner

![](screenshots/Pasted%20image%2020261227212429.png)

---

## Key Takeaways

- "Security through obscurity," relying on a sensitive URL simply not being linked anywhere, is not an access control mechanism. Anyone who discovers the path by any means can use the functionality freely.
- `robots.txt` is a public file by design; any path listed in it, including paths meant to be hidden from search engines, is visible to any visitor who requests the file, not only to well-behaved crawlers.
- Administrative or privileged functionality must enforce authentication and authorization checks on the server for every request, regardless of whether the client can normally see a link to that functionality.
- This lab represents the simplest possible broken access control scenario: there is no flawed logic to analyze, only a complete absence of any check.

---

## Remediation

- Enforce authentication and role-based authorization checks on every request to administrative functionality, on the server side, independent of whether the URL is publicly linked.
- Do not rely on `robots.txt`, obscure URLs, or the absence of navigation links as a security control; treat any unauthenticated, unauthorized request to sensitive functionality as a security failure regardless of how the attacker found the URL.
- Apply the principle of least privilege: admin functionality should be reachable only by accounts explicitly granted an administrative role, verified on the server for each request.
- Log and monitor access attempts to administrative endpoints so that unauthorized access attempts (such as scans of `robots.txt`-listed paths) can be detected.

---

## References

- [PortSwigger: Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)
- [PortSwigger: Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [OWASP: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)