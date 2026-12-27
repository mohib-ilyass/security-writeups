# PortSwigger Lab: File Path Traversal, Validation of Start of Path

| Field            | Details                                |
| ---------------- | -------------------------------------- |
| **Category**     | File Path Traversal                    |
| **Difficulty**   | Practitioner                           |
| **Tools**        | Burp Suite (Proxy, Repeater)           |
| **Objective**    | Retrieve the contents of `/etc/passwd` |
| **Payload Used** | `/var/www/images/../../../etc/passwd`  |

---

## Overview

Unlike the earlier labs, this application transmits the entire file path via the `filename` parameter, rather than just a bare filename that gets appended to a fixed base directory. Its only validation is a check that the supplied path starts with the expected folder, `/var/www/images/`. Because the check only inspects the beginning of the string and does not canonicalize the path before use, an attacker can satisfy the prefix check and then immediately append traversal sequences after it. The validation passes because the string does start with `/var/www/images/`, but the filesystem still resolves the `../` sequences that follow, walking back out of that directory and up to the root.

The attack is a single step:

1. **Prefix the traversal sequence with the expected folder:** Intercept a request that fetches a product image and replace the filename with the expected base path followed by enough `../` sequences to reach `/etc/passwd`.

---

## Step 1: Intercept an Image Request

1. With Burp running, browse the shop and open any product page.
2. In **Proxy > HTTP history**, locate the request that fetches the product image. In this lab, the full path is sent in the `filename` parameter, for example:

```http
GET /image?filename=/var/www/images/60.jpg HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

3. Send this request to **Repeater**.

> **Screenshot 1:** Request sent to Repeater, showing the full path in the `filename` parameter

![](screenshots/Pasted%20image%2020261227203348.png)

---

## Step 2: Confirm the Base-Folder Validation

1. Try a traversal payload that does not start with the expected folder, such as:

```
../../../etc/passwd
```

2. Observe that the application rejects this, since the supplied path does not start with `/var/www/images/`, confirming the validation only checks the beginning of the string.

> **Screenshot 2:** Response showing the request was rejected because it did not start with the expected folder

![](screenshots/Pasted%20image%2020261227203429.png)

---

## Step 3: Append Traversal Sequences After the Validated Prefix

1. Replace the value of the `filename` parameter with the expected folder, followed by traversal sequences that walk back up to the filesystem root and then down into `/etc/passwd`:

```
/var/www/images/../../../etc/passwd
```

Full request:

```http
GET /image?filename=/var/www/images/../../../etc/passwd HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

2. Send the request. The validation passes because the string literally starts with `/var/www/images/`, but the filesystem resolves the full path, including the `../` sequences that follow, which carries it out of that directory entirely.

---

## Step 4: Confirm the File Contents

The response body contains the contents of `/etc/passwd`, confirming the prefix check was satisfied while the filesystem still honored the traversal sequences that followed it.

> **Screenshot 3:** Response body showing the contents of `/etc/passwd`

![](screenshots/Pasted%20image%2020261227203524.png)

> **Screenshot 4:** Lab solved banner

![](screenshots/Pasted%20image%2020261227203600.png)

---

## Key Takeaways

- Validating only that a path starts with an expected prefix is not equivalent to validating that the resolved path stays within that directory; traversal sequences appended after a valid-looking prefix are still honored by the filesystem.
- Transmitting a full file path from the client, rather than a bare filename resolved server-side against a fixed base directory, hands the attacker far more control over the final path and makes this class of bypass possible in the first place.
- This bypass requires no encoding tricks or filter evasion at all; it works because the check and the actual path resolution are looking at the string in fundamentally different ways (string prefix vs. resolved filesystem path).
- As in the earlier traversal labs, `/etc/passwd` remains a reliable target for confirming a Linux-based path traversal bypass has succeeded.

---

## Remediation

- Never transmit or trust a full file path from the client; accept only a filename (or better, an indirect reference such as an ID) and construct the full path entirely server-side.
- If a path must be validated, canonicalize it first (resolving all `../` and symbolic links) and only then check that the canonical, resolved path starts with the expected base directory, rather than checking the raw, unresolved string.
- Reject any supplied path that, once canonicalized, falls outside the intended base directory, rather than only checking its literal starting characters.
- Use an allowlist of permitted filenames, or an indirect reference such as a database ID mapped to a filename server-side, rather than accepting a user-supplied path at all.

---

## References

- [PortSwigger: File path traversal, validation of start of path](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path)
- [PortSwigger: Directory traversal](https://portswigger.net/web-security/file-path-traversal)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)