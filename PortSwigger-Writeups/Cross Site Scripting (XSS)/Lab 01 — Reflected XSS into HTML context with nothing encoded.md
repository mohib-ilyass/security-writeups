# PortSwigger Lab: Reflected XSS into HTML Context with Nothing Encoded

| Field            | Details                                                        |
| ---------------- | -------------------------------------------------------------- |
| **Category**     | Cross-Site Scripting (XSS)                                     |
| **Difficulty**   | Apprentice                                                     |
| **Tools**        | Browser (no Burp Suite required)                               |
| **Objective**    | Perform a reflected XSS attack that calls the `alert` function |
| **Payload Used** | `<script>alert(1)</script>`                                    |

---

## Overview

The lab's search functionality reflects user input directly back into the HTML of the response, with no encoding or sanitization applied. Because the input lands inside the page's HTML body rather than inside an attribute or a script context, a plain `<script>` tag is enough to execute arbitrary JavaScript in the victim's browser.

The attack is a single step:

1. **Inject the payload:** Submit a `<script>` tag containing an `alert` call into the search box.

> **Screenshot 1:** Lab's search page before submitting the payload

![](screenshots/Pasted%20image%2020261227180949.png)

---

## Step 1: Submit the XSS Payload

1. Open the lab and locate the search box.
2. Enter the following payload into the search field:

```html
<script>alert(1)</script>
```

3. Click **Search**.

---

## Step 2: Confirm Execution

The application reflects the search term directly into the page's HTML with no encoding, so the injected `<script>` tag is parsed and executed by the browser. An `alert` dialog displaying `1` appears, and the lab is marked as solved.

> **Screenshot 2:** `alert(1)` dialog box triggered in the browser

![](screenshots/Pasted%20image%2020261227181119.png)

> **Screenshot 3:** Lab solved banner

![](screenshots/Pasted%20image%2020261227181136.png)

---

## Key Takeaways

- Reflected XSS occurs when user-controlled input is echoed back in a response without being sanitized or encoded, and is then rendered by the browser in the same request/response cycle.
- When input is reflected directly into the HTML body (as opposed to inside an attribute, a script block, or a URL), a plain `<script>` tag is often enough with no need to break out of an existing context.
- This is the simplest possible form of XSS: no filter evasion, encoding tricks, or context-breaking characters are required because the application performs no output encoding at all.

---

## Remediation

- HTML-encode all user-controlled data before it is inserted into an HTML response (for example, encode `<`, `>`, `&`, `"`, and `'`).
- Apply context-aware output encoding: HTML encoding for HTML body contexts, attribute encoding for attribute contexts, and JavaScript encoding for script contexts.
- Deploy a strict Content Security Policy (CSP) that disallows inline scripts, as defense-in-depth against any encoding gaps.
- Treat all user input as untrusted, including data from search boxes, URL parameters, and form fields, regardless of whether it appears to be used only for display.

---

## References

- [PortSwigger: Reflected XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)
- [PortSwigger: Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)
- [PortSwigger: Cross-site scripting cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)