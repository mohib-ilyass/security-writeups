# PortSwigger Lab: DOM XSS in document.write Sink Using Source location.search

| Field            | Details                                                        |
| ---------------- | -------------------------------------------------------------- |
| **Category**     | Cross-Site Scripting (XSS)                                     |
| **Difficulty**   | Apprentice                                                     |
| **Tools**        | Browser DevTools (Inspect Element)                             |
| **Objective**    | Perform a DOM-based XSS attack that calls the `alert` function |
| **Payload Used** | `"><svg onload=alert(1)>`                                      |

---

## Overview

The lab's search query tracking script reads the search term straight from `location.search` and passes it to `document.write`, which writes that data directly into the page's HTML. Because the value is written into an `img` element's `src` attribute, submitting ordinary text just becomes part of the attribute's value and has no effect. The attacker first needs to inspect where the input lands in the DOM, then craft a payload that closes the `img` tag's attribute and element before introducing a new tag with its own event handler.

This is a DOM-based vulnerability: the unsafe flow (source `location.search` to sink `document.write`) happens entirely in client-side JavaScript, with no server-side involvement in the injection itself.

The attack has three steps:

1. **Probe the sink:** Submit a random string in the search box and inspect where it lands in the DOM.
2. **Identify the context:** Confirm the input is reflected inside an `img` tag's `src` attribute.
3. **Break out and inject:** Craft a payload that closes the attribute and `img` tag, then introduces a new element with an `onload` handler.

> **Screenshot 1:** Search page before submitting any payload

![](screenshots/Pasted%20image%2020261227182746.png)

---

## Step 1: Probe the Sink with a Random String

1. Open the lab and locate the search box.
2. Enter a random alphanumeric string, for example `test`, and submit the search.

> **Screenshot 2:** Random string entered into the search box

![](screenshots/Pasted%20image%2020261227182834.png)

---

## Step 2: Inspect the Element

1. Right-click the page and select **Inspect** (or open DevTools).
2. Locate where the random string was written into the DOM. It appears inside an `img` element's `src` attribute, for example:

```html
<img src="/resources/images/tracker.gif?searchTerm=abc123xyz">
```

3. This confirms the sink is `document.write`, writing the search term into an attribute value with no encoding, and that the injection point is inside an attribute, not the HTML body.

---

## Step 3: Break Out of the Attribute and Inject the Payload

1. Return to the search box and submit the following payload, which closes the `src` attribute's quote, closes the `img` tag, and introduces a new `svg` element whose `onload` handler fires immediately:

```html
"><svg onload=alert(1)>
```

2. Click **Search**.

> **Screenshot 3:** Payload entered into the search box

![](screenshots/Pasted%20image%2020261227184119.png)

---

## Step 4: Confirm Execution

The payload closes the original `img` tag and injects a new `<svg>` element. Because the SVG element's `onload` event fires as soon as it is parsed, the browser executes `alert(1)` without needing a user interaction, and an `alert` dialog displaying `1` appears.

> **Screenshot 4:** `alert(1)` dialog box triggered in the browser

![](screenshots/Pasted%20image%2020261227184153.png)

> **Screenshot 5:** Lab solved banner

![](screenshots/Pasted%20image%2020261227184213.png)

---

## Key Takeaways

- DOM XSS flows entirely within client-side JavaScript: the source (`location.search`) and the sink (`document.write`) are both reached without the payload ever being processed or reflected by the server.
- The injection context matters: a plain `<script>` tag does nothing here because the input lands inside an attribute value, not the HTML body. The payload must first close that attribute and tag before introducing executable markup.
- Inspecting the rendered DOM (not just the page source or the raw HTTP response) is essential for finding where and how user input is placed, especially for DOM-based sinks that manipulate the page after it loads.
- `document.write` is a dangerous sink: any attacker-controlled data reaching it without encoding can lead to XSS, regardless of which attribute or element it is written into.

---

## Remediation

- Avoid writing user-controllable data into the DOM using `document.write` or similar unsafe sinks entirely; use safe DOM APIs such as `textContent` or `setAttribute` with proper validation instead.
- If dynamic HTML generation is unavoidable, HTML-encode and attribute-encode data according to the specific context it is placed in (attribute value, HTML body, URL, etc.).
- Validate and sanitize data from sources like `location.search`, `location.hash`, and `document.referrer` before using it anywhere in the DOM.
- Deploy a strict Content Security Policy (CSP) that disallows inline event handlers and inline scripts, as defense-in-depth against DOM XSS.

---

## References

- [PortSwigger: DOM XSS in document.write sink using source location.search](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)
- [PortSwigger: DOM-based vulnerabilities](https://portswigger.net/web-security/dom-based)
- [PortSwigger: Cross-site scripting cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- [OWASP: DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)