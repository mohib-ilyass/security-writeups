# PortSwigger Lab: File Path Traversal, Traversal Sequences Blocked with Absolute Path Bypass

|Field|Details|
|---|---|
|**Category**|File Path Traversal|
|**Difficulty**|Practitioner|
|**Tools**|Burp Suite (Proxy, Repeater)|
|**Objective**|Retrieve the contents of `/etc/passwd`|
|**Payload Used**|`/etc/passwd`|

---

## Overview

The product image display functionality blocks `../` traversal sequences in the `filename` parameter, but it still resolves the supplied filename relative to a default working directory rather than requiring it to stay within that directory. Because the input filtering only looks for relative traversal sequences, it does not account for the case where the attacker supplies an absolute path. Most filesystem APIs, when given an absolute path, ignore the base directory entirely and resolve the path from the filesystem root instead, which lets the traversal filter be bypassed without using a single `../`.

The attack is a single step:

1. **Supply an absolute path:** Intercept a request that fetches a product image and replace the filename with the absolute path `/etc/passwd`.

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

![](screenshots/Pasted%20image%2020261227201035.png)

---

## Step 2: Confirm Traversal Sequences Are Blocked

1. Try the simple traversal payload from a previous lab:

```
../../../etc/passwd
```

2. Observe that the application detects the `../` sequences and returns an error or blocks the request, confirming that relative traversal is filtered.

> **Screenshot 2:** Blocked response when using `../` traversal sequences

![](screenshots/Pasted%20image%2020261227201241.png)

---

## Step 3: Bypass the Filter with an Absolute Path

1. Replace the value of the `filename` parameter with an absolute path instead of a relative traversal sequence:

```
/etc/passwd
```

Full request:

```http
GET /image?filename=/etc/passwd HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

2. Send the request. Because the filter only checks for `../`-style sequences and not for an absolute path, the request passes through unblocked.


---

## Step 4: Confirm the File Contents

The response body contains the contents of `/etc/passwd`, confirming the application resolved the absolute path from the filesystem root rather than restricting it to the intended images directory.

> **Screenshot 3:** Response body showing the contents of `/etc/passwd`

![](screenshots/Pasted%20image%2020261227201351.png)

> **Screenshot 4:** Lab solved banner

![](screenshots/Pasted%20image%2020261227201423.png)

---

## Key Takeaways

- Blocking `../` sequences only defends against relative traversal; it does nothing to stop an attacker who supplies a full absolute path, since no traversal sequence is involved at all.
- Many filesystem and path-joining APIs, when given an absolute path as the second argument, discard the base directory and resolve the path from the root, regardless of what the intended base directory was supposed to be.
- Input filtering that targets specific attack patterns (like `../`) rather than validating the final resolved location is inherently incomplete; an attacker only needs to find a technique the filter does not anticipate.
- As in the simple traversal case, `/etc/passwd` remains a reliable target for confirming that a Linux-based path traversal bypass has succeeded.

---

## Remediation

- Never trust a user-supplied filename to determine a filesystem path. Use an allowlist of permitted filenames, or an indirect reference such as a database ID that is mapped to a filename server-side.
- If a filename parameter must be accepted, resolve it against the base directory, canonicalize the result, and explicitly verify the canonical path still starts with the expected base directory before using it, rejecting the request if it does not.
- Do not rely solely on blocking traversal sequences like `../`; validate the final resolved path rather than pattern-matching the raw input, since this also protects against absolute path bypass and encoding variations.
- Run the application with a filesystem user account that has the minimum privileges necessary, so that even a successful bypass cannot reach files it has no permission to read.

---

## References

- [PortSwigger: File path traversal, traversal sequences blocked with absolute path bypass](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass)
- [PortSwigger: Directory traversal](https://portswigger.net/web-security/file-path-traversal)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)