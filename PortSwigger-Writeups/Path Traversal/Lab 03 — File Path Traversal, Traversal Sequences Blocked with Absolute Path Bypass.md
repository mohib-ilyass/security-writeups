# PortSwigger Lab: File Path Traversal, Traversal Sequences Blocked with Absolute Path Bypass

|Field|Details|
|---|---|
|**Category**|File Path Traversal|
|**Difficulty**|Practitioner|
|**Tools**|Burp Suite (Proxy, Repeater)|
|**Objective**|Retrieve the contents of `/etc/passwd`|
|**Payload Used**|`....//....//....//etc/passwd`|

---

## Overview

The product image display functionality strips `../` sequences from the user-supplied `filename` parameter before using it to build a file path. However, the stripping is done only once, non-recursively, rather than being applied repeatedly until no traversal sequences remain. This means an attacker can nest the traversal sequence inside itself: if the string `../` is removed from the middle of `....//`, what remains is `../`. The filter effectively "unwraps" the attacker's crafted input into a working traversal sequence, because it never re-checks its own output.

The attack is a single step:

1. **Nest the traversal sequence:** Intercept a request that fetches a product image and replace the filename with a payload built from nested traversal sequences that survive a single, non-recursive strip.

---

## Step 1: Intercept an Image Request

1. With Burp running, browse the shop and open any product page.
2. In **Proxy > HTTP history**, locate the request that fetches the product image, for example:

```http
GET /image?filename=60.jpg HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

3. Send this request to **Repeater**.

> **Screenshot 1:** Request sent to Repeater with the `filename` parameter highlighted

![](screenshots/Pasted%20image%2020261227201910.png)

---

## Step 2: Confirm Traversal Sequences Are Stripped

1. Try the simple traversal payload from a previous lab:

```
../../../etc/passwd
```

2. Observe that the request either fails or returns an unexpected file, because the application strips every `../` sequence it finds, leaving behind a path like `etc/passwd` that does not escape the base directory.

> **Screenshot 2:** Response showing the traversal sequence was stripped and the attack failed

![](screenshots/Pasted%20image%2020261227202022.png)

---

## Step 3: Bypass the Non-Recursive Filter

1. Replace the value of the `filename` parameter with a payload that nests one traversal sequence inside another, so that removing the inner `../` once leaves a working `../` behind:

```
....//....//....//etc/passwd
```

Full request:

```http
GET /image?filename=....//....//....//etc/passwd HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

2. Send the request. The filter strips each `../` substring it finds inside `....//` exactly once, which collapses each segment down to `../`, reconstructing a valid traversal sequence that the single-pass filter never re-examines.

---

## Step 4: Confirm the File Contents

The response body contains the contents of `/etc/passwd`, confirming the nested payload survived the non-recursive strip and successfully traversed out of the images directory.

> **Screenshot 3:** Response body showing the contents of `/etc/passwd`

![](screenshots/Pasted%20image%2020261227202215.png)

> **Screenshot 4:** Lab solved banner

![](screenshots/Pasted%20image%2020261227202327.png)

---

## Key Takeaways

- Stripping a malicious substring only once, rather than recursively until no instances remain, can be bypassed by nesting the substring inside itself so that removing the inner copy reconstructs the outer attack string.
- This class of bypass applies broadly to any blocklist-based sanitization, not just path traversal: any single-pass "remove bad pattern X" filter is vulnerable if an attacker can craft input where removing X once still leaves X behind.
- Testing a filter by first confirming the simple payload is blocked, then working out exactly how the filter processes input, is a useful general approach for finding bypasses.
- As in the earlier traversal labs, `/etc/passwd` remains a reliable target for confirming a Linux-based path traversal bypass has succeeded.

---

## Remediation

- Avoid sanitizing input by stripping known-bad patterns; this approach is fundamentally fragile because it can always be bypassed by input crafted with the filter's own behavior in mind.
- If traversal sequences must be removed, apply the removal recursively (in a loop) until no more changes occur, or better, validate the final canonicalized path instead of trying to sanitize the raw string.
- Resolve the supplied filename against the base directory, canonicalize the result, and explicitly verify the canonical path still starts with the expected base directory before using it, rejecting the request if it does not.
- Use an allowlist of permitted filenames, or an indirect reference such as a database ID mapped to a filename server-side, rather than accepting a user-supplied path at all.

---

## References

- [PortSwigger: File path traversal, traversal sequences stripped non-recursively](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively)
- [PortSwigger: Directory traversal](https://portswigger.net/web-security/file-path-traversal)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)