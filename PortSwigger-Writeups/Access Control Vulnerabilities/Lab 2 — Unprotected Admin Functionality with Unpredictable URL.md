# PortSwigger Lab: Unprotected Admin Functionality with Unpredictable URL

|Field|Details|
|---|---|
|**Category**|Access Control|
|**Difficulty**|Apprentice|
|**Tools**|Browser DevTools (View Source) or Burp Suite|
|**Objective**|Delete the user `carlos` via the admin panel|
|**Admin Panel Path**|`/admin-<random-string>`|

---

## Overview

As in the previous lab, the admin panel enforces no authentication or authorization checks at all. This time the application attempts to compensate by placing the panel at an unpredictable, randomly generated URL rather than a guessable fixed path. However, the location still needs to be known by legitimate administrators somehow, and the application discloses it client-side: the home page's HTML source includes a JavaScript snippet that references the admin panel's actual URL, for example to conditionally show an admin link. Because this script ships to every visitor's browser regardless of their privileges, anyone who views the page source can read the "unpredictable" URL directly out of it.

The attack has two steps:

1. **Discover the hidden path:** View the lab home page's source and locate the JavaScript that discloses the admin panel's URL.
2. **Access the panel and delete the user:** Navigate directly to that path and use the admin panel's delete function on `carlos`.

> **Screenshot 1:** Lab home page before viewing source

![](screenshots/Pasted%20image%2020261227212949.png)

---

## Step 1: Discover the Admin Panel Path in the Page Source

1. Open the lab's home page in the browser.
2. Right-click the page and select **View Page Source** (or open DevTools and inspect the raw HTML/JavaScript), or review the response in Burp's **Proxy > HTTP history**.
3. Locate a JavaScript snippet that references the admin panel, for example:

```html
<script>
  var isAdmin = false;
  if (isAdmin) {
    var adminPanelUrl = "/admin-a1b2c3d4";
    // ... link or redirect logic using adminPanelUrl
  }
</script>
```

The script discloses the admin panel's full path even though the conditional logic around it is only meant to show a link to actual administrators.

> **Screenshot 2:** Page source showing the JavaScript that discloses the admin panel URL

![](screenshots/Pasted%20image%2020261227213022.png)

---

## Step 2: Access the Admin Panel

1. In the address bar, navigate directly to the disclosed path:

```
https://<lab-id>.web-security-academy.net/admin-a1b2c3d4
```

2. The admin panel loads directly, with no login prompt or access-control check of any kind, confirming the randomized URL was the only barrier.

> **Screenshot 3:** Admin panel loaded without authentication

![](screenshots/Pasted%20image%2020261227213119.png)

---

## Step 3: Delete the User carlos

1. In the admin panel, locate the user `carlos` in the list of accounts.
2. Click **Delete** next to `carlos`.
3. Confirm the deletion completes and the lab is marked as solved.

> **Screenshot 5:** Lab solved banner

![](screenshots/Pasted%20image%2020261227213150.png)

---

## Key Takeaways

- Making a sensitive URL unpredictable does not provide real access control; it only raises the effort needed to discover it, and the discovery effort can be trivial if the URL is disclosed anywhere the attacker can reach, including client-side code.
- Client-side logic (such as `if (isAdmin) { ... }`) that conditionally displays a link is not a security boundary. The underlying data or URL is typically still present in the HTML or JavaScript delivered to every user, whether or not the condition evaluates to true in their browser.
- Reviewing page source and client-side JavaScript is a standard reconnaissance step for access control testing, since applications frequently leak more information to the client than the UI visibly exposes.
- As with the previous lab, the only real fix is enforcing authorization server-side; no amount of URL obfuscation is a substitute for that.

---

## Remediation

- Enforce authentication and role-based authorization checks on every request to administrative functionality, on the server side, regardless of how unpredictable or unlinked its URL is.
- Never use client-side logic as the basis for deciding whether to reveal a sensitive URL, resource, or feature; assume that any value present in client-side code, HTML, or JavaScript is visible to every user.
- Do not rely on an unguessable URL as a substitute for authorization; treat "security through obscurity" techniques as providing no real protection.
- Audit client-side code and page responses for any data (URLs, IDs, flags) that could reveal the location or existence of privileged functionality to unauthorized users.

---

## References

- [PortSwigger: Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)
- [PortSwigger: Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [OWASP: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)