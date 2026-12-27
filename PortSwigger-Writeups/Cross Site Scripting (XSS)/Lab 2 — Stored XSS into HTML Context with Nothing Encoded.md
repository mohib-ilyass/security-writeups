# PortSwigger Lab: Stored XSS into HTML Context with Nothing Encoded

| Field            | Details                                                          |
| ---------------- | ---------------------------------------------------------------- |
| **Category**     | Cross-Site Scripting (XSS)                                       |
| **Difficulty**   | Apprentice                                                       |
| **Tools**        | Browser (no Burp Suite required)                                 |
| **Objective**    | Submit a comment that calls `alert` when the blog post is viewed |
| **Payload Used** | `<script>alert(1)</script>`                                      |

---

## Overview

The lab's blog comment functionality stores user-submitted comments and renders them, unmodified, every time the blog post is viewed. Because the comment text is inserted directly into the page's HTML with no encoding, a `<script>` tag submitted as a comment is saved to the database and then executed in the browser of every visitor who loads that post, including the attacker's own browser during testing.

This is a stored (persistent) XSS vulnerability: unlike reflected XSS, the payload does not need to be delivered via a crafted link, since it is permanently stored on the server and served to anyone who views the page.

The attack is a single step:

1. **Submit the payload as a comment:** Post a comment containing a `<script>` tag with an `alert` call.

> **Screenshot 1:** Blog post page with the comment form

![](screenshots/Pasted%20image%2020261227182125.png)

---

## Step 1: Submit the XSS Payload as a Comment

1. Open the lab and click into a blog post.
2. Scroll down to the comment form.
3. Enter the following payload into the **Comment** field:

```html
<script>alert(1)</script>
```

4. Fill in the **Name**, **Email**, and **Website** fields with any values.
5. Click **Post comment**.

> **Screenshot 2:** Comment form filled in with the payload in the Comment field

![](screenshots/Pasted%20image%2020261227181942.png)

---

## Step 2: Confirm Execution

1. Return to the blog post page (the comment submission may redirect back automatically, or click **Back to blog** and reopen the post).
2. Because the comment is stored and rendered without encoding, the injected `<script>` tag executes as soon as the page loads. An `alert` dialog displaying `1` appears.

> **Screenshot 3:** `alert(1)` dialog box triggered when the blog post is reloaded

![](screenshots/Pasted%20image%2020261227182157.png)

> **Screenshot 4:** Lab solved banner

![](screenshots/Pasted%20image%2020261227182314.png)

---

## Key Takeaways

- Stored XSS persists the payload on the server, so it executes for every user who views the affected page, not only for a victim who clicks a crafted link.
- When comment or user-generated content is rendered without output encoding, submitting a `<script>` tag is enough, no filter evasion needed.
- Stored XSS is generally more severe than reflected XSS because it requires no social engineering to deliver, and it can affect every visitor to the page, including administrators.

---

## Remediation

- HTML-encode all user-controlled data before it is inserted into the page (for example, encode `<`, `>`, `&`, `"`, and `'`), including data that originates from stored content such as comments.
- Apply context-aware output encoding every time stored content is rendered, not only at the point where it is submitted.
- Deploy a strict Content Security Policy (CSP) that disallows inline scripts, as defense-in-depth.
- Consider sanitizing or stripping HTML tags from free-text fields like comments if rich formatting is not required, using a well-tested library rather than a custom filter.

---

## References

- [PortSwigger: Stored XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)
- [PortSwigger: Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)
- [PortSwigger: Cross-site scripting cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)