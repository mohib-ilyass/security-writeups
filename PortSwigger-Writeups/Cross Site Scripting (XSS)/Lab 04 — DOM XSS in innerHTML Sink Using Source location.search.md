# PortSwigger Lab: DOM XSS in innerHTML Sink Using Source location.search

| Field            | Details                                                        |
| ---------------- | -------------------------------------------------------------- |
| **Category**     | Cross-Site Scripting (XSS)                                     |
| **Difficulty**   | Apprentice                                                     |
| **Tools**        | Browser (no Burp Suite required)                               |
| **Objective**    | Perform a DOM-based XSS attack that calls the `alert` function |
| **Payload Used** | `<img src=1 onerror=alert(1)>`                                 |

---

## Overview

The lab's search blog functionality reads the search term from `location.search` and assigns it to a `div` element's `innerHTML` property. Unlike `document.write`, which writes raw markup into the page's HTML stream, `innerHTML` parses the assigned string as HTML and inserts the resulting nodes into the DOM. This means a `<script>` tag inserted via `innerHTML` will not execute, since browsers deliberately ignore `<script>` elements created this way. Instead, the payload needs to rely on an HTML element whose event handler fires without user interaction, such as an `img` tag with an invalid `src` and an `onerror` handler.

This is a DOM-based vulnerability: the unsafe flow (source `location.search` to sink `innerHTML`) happens entirely in client-side JavaScript, with no server-side involvement in the injection itself.

The attack is a single step:

1. **Inject the payload:** Submit an `<img>` tag with a broken `src` and an `onerror` handler into the search box.

> **Screenshot 1:** Search page before submitting any payload

![](screenshots/Pasted%20image%2020261227185033.png)

---

## Step 1: Submit the XSS Payload

1. Open the lab and locate the search box.
2. Enter the following payload:

```html
<img src=1 onerror=alert(1)>
```

3. Click **Search**.

> **Screenshot 2:** Payload entered into the search box

![](screenshots/Pasted%20image%2020261227185108.png)

---

## Step 2: Confirm Execution

The search term is assigned to the results `div`'s `innerHTML`, so the browser parses the payload as HTML and inserts an `img` element with `src="1"`. Since `1` is not a valid image URL, the image fails to load, which triggers the `onerror` event handler and calls `alert(1)`. An `alert` dialog displaying `1` appears.

> **Screenshot 3:** `alert(1)` dialog box triggered in the browser

![](screenshots/Pasted%20image%2020261227185130.png)

> **Screenshot 4:** Lab solved banner

![](screenshots/Pasted%20image%2020261227185153.png)

---

## Key Takeaways

- `innerHTML` parses its assigned value as HTML and inserts real DOM nodes, but browsers intentionally do not execute `<script>` tags created this way, so a plain `<script>alert(1)</script>` payload fails silently here, unlike with `document.write`.
- To get code execution through an `innerHTML` sink, the payload needs an element with an event handler that fires automatically, such as `onerror` on a broken `<img>`, `onload` on an `<svg>` or `<body>`, or similar auto-triggering handlers, rather than relying on `<script>` tags.
- The specific DOM sink in use changes which payloads work. Identifying whether the sink is `document.write`, `innerHTML`, `eval`, or something else is a necessary step before picking a payload.
- As with the `document.write` lab, the vulnerability is entirely client-side: the source (`location.search`) and sink (`innerHTML`) are both reached in JavaScript running in the browser, without any server-side reflection.

---

## Remediation

- Avoid assigning attacker-controllable data to `innerHTML`; use safe DOM APIs such as `textContent` or `innerText` when only plain text needs to be displayed.
- If HTML needs to be rendered dynamically, sanitize it first using a well-tested library (for example DOMPurify) rather than assigning raw, unsanitized input.
- Validate and encode data from sources like `location.search`, `location.hash`, and `document.referrer` before it is used anywhere in the DOM, including in sinks that parse HTML.
- Deploy a strict Content Security Policy (CSP) that disallows inline event handlers and inline scripts, as defense-in-depth against DOM XSS.

---

## References

- [PortSwigger: DOM XSS in innerHTML sink using source location.search](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink)
- [PortSwigger: DOM-based vulnerabilities](https://portswigger.net/web-security/dom-based)
- [PortSwigger: Cross-site scripting cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- [OWASP: DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)