# PortSwigger Lab: DOM XSS in jQuery Anchor href Attribute Sink Using location.search Source

| Field            | Details                                            |
| ---------------- | -------------------------------------------------- |
| **Category**     | Cross-Site Scripting (XSS)                         |
| **Difficulty**   | Apprentice                                         |
| **Tools**        | Browser DevTools (Inspect Element)                 |
| **Objective**    | Make the "back" link call `alert(document.cookie)` |
| **Payload Used** | `javascript:alert(document.cookie)`                |
|                  |                                                    |

---

## Overview

The lab's Submit feedback page uses jQuery's `$` selector to find a "back" anchor element and sets its `href` attribute using a `returnPath` value taken from `location.search`. Because the value is placed directly into the `href` attribute with no validation, an attacker can set `returnPath` to a `javascript:` URI. Clicking the link then executes the attacker's JavaScript instead of navigating anywhere, since the browser treats `javascript:` as a pseudo-protocol that runs code rather than loading a page.

This is a DOM-based vulnerability: the unsafe flow (source `location.search` to sink the anchor's `href` attribute, set via jQuery) happens entirely in client-side JavaScript, with no server-side involvement in the injection itself.

The attack has three steps:

1. **Probe the sink:** Set `returnPath` to a random string and inspect where it lands in the DOM.
2. **Identify the context:** Confirm the input is written into the "back" link's `href` attribute.
3. **Inject a `javascript:` URI:** Set `returnPath` to a payload that calls `alert(document.cookie)`, then click the link.

> **Screenshot 1:** Submit feedback page before modifying the URL

![](screenshots/Pasted%20image%2020261227193327.png)

---

## Step 1: Probe the Sink with a Random String

1. Open the lab and navigate to the **Submit feedback** page.
2. In the address bar, change the `returnPath` query parameter to `/` followed by a random alphanumeric string, for example:

```
https://<lab-id>.web-security-academy.net/feedback?returnPath=/abc123xyz
```

3. Press **Enter** to load the page with the modified parameter.

> **Screenshot 2:** Address bar showing the modified `returnPath` parameter

![](screenshots/Pasted%20image%2020261227193546.png)

---

## Step 2: Inspect the Element

1. Right-click the **back** link and select **Inspect** (or open DevTools).
2. Observe that the random string has been placed inside the anchor element's `href` attribute, for example:

```html
<a id="editorLink" href="/abc123xyz">Back</a>
```

3. This confirms the sink is the anchor's `href` attribute, set via jQuery, and that the value is used as-is with no validation of its scheme.

> **Screenshot 3:** DevTools showing the random string reflected inside the `href` attribute

![](screenshots/Pasted%20image%2020261227194036.png)

---

## Step 3: Inject a javascript: URI Payload

1. Change `returnPath` in the address bar to the following payload:

```
javascript:alert(document.cookie)
```

Full URL:

```
https://<lab-id>.web-security-academy.net/feedback?returnPath=javascript:alert(document.cookie)
```

2. Press **Enter** to load the page.
3. Click the **back** link.

> **Screenshot 4:** Address bar with the `javascript:` payload in `returnPath`

![](screenshots/Pasted%20image%2020261227194300.png)

---

## Step 4: Confirm Execution

Because the `href` attribute now holds a `javascript:` URI, clicking the link does not navigate the browser anywhere. Instead, the browser executes the code in the URI, calling `alert(document.cookie)`. An `alert` dialog displaying the page's cookies appears.

> **Screenshot 5:** `alert(document.cookie)` dialog box triggered after clicking the back link

![](screenshots/Pasted%20image%2020261227194550.png)

> **Screenshot 6:** Lab solved banner

![](screenshots/Pasted%20image%2020261227194617.png)

---

## Key Takeaways

- Setting an attribute like `href` with unvalidated user input is dangerous even without any HTML tags or angle brackets in the payload, because the `javascript:` scheme itself is enough to achieve code execution on click.
- jQuery's `.attr()` (and similar DOM-manipulation helpers) do not sanitize or validate the values they are given; if the source value is attacker-controlled, the resulting attribute is too.
- This technique only requires a user interaction (a click), unlike the `onerror`/`onload` based payloads used in `innerHTML` or `document.write` sinks, which fire automatically. The attacker must induce the victim to click the affected link, for example the "back" or "cancel" link on a page they're likely to use.
- Inspecting the DOM to see exactly how and where the source value lands is essential; the same unsafe `returnPath` value could, depending on the sink, require a completely different payload style.

---

## Remediation

- Validate that any URL used to set an `href` attribute begins with an expected, safe scheme (for example `http:`, `https:`, or a relative path), and reject or strip anything else, including `javascript:`, `data:`, and `vbscript:` URIs.
- Avoid passing attacker-controllable data directly into attribute-setting functions such as jQuery's `.attr('href', ...)`; use an allowlist of permitted destinations where possible.
- Validate and sanitize data from sources like `location.search`, `location.hash`, and `document.referrer` before it is used anywhere in the DOM, including attribute values.
- Deploy a strict Content Security Policy (CSP), which can restrict the execution of inline and `javascript:` URI-based scripts as defense-in-depth.

---

## References

- [PortSwigger: DOM XSS in jQuery anchor href attribute sink using location.search source](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink)
- [PortSwigger: DOM-based vulnerabilities](https://portswigger.net/web-security/dom-based)
- [PortSwigger: Cross-site scripting cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- [OWASP: DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)