# PortSwigger Lab: File Path Traversal, Simple Case

| Field            | Details                                |
| ---------------- | -------------------------------------- |
| **Category**     | File Path Traversal                    |
| **Difficulty**   | Apprentice                             |
| **Tools**        | Burp Suite (Proxy, Repeater)           |
| **Objective**    | Retrieve the contents of `/etc/passwd` |
| **Payload Used** | `../../../etc/passwd`                  |

---

## Overview

The product image display functionality takes a `filename` parameter and uses it to build a file path on the server, with no validation or sanitization of the input. Because the application does not strip directory traversal sequences, an attacker can replace the expected filename with a sequence of `../` segments to climb out of the intended images directory and reach an arbitrary file elsewhere on the filesystem, such as `/etc/passwd`.

The attack is a single step:

1. **Modify the filename parameter:** Intercept a request that fetches a product image and replace the filename with a traversal payload pointing at `/etc/passwd`.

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

![](screenshots/Pasted%20image%2020261227200501.png)

---

## Step 2: Traverse to /etc/passwd

1. Replace the value of the `filename` parameter with the following payload:

```
../../../etc/passwd
```

Full request:

```http
GET /image?filename=../../../etc/passwd HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

2. Send the request.

> **Screenshot 2:** Modified request with the traversal payload in the `filename` parameter

![](screenshots/Pasted%20image%2020261227200536.png)

---

## Step 3: Confirm the File Contents

The response body contains the contents of `/etc/passwd`, confirming the traversal succeeded and the application placed no restriction on the directories the `filename` parameter could reach.

> **Screenshot 3:** Response body showing the contents of `/etc/passwd`

![](screenshots/Pasted%20image%2020261227200653.png)

> **Screenshot 5:** Lab solved banner

![](screenshots/Pasted%20image%2020261227200713.png)

---

## Key Takeaways

- A filename or path parameter that is concatenated directly into a server-side file path, without validation, allows an attacker to escape the intended directory using `../` sequences.
- The number of `../` segments needed depends on how deep the target directory sits relative to the filesystem root; using more than necessary is harmless, since traversal above the root simply stays at the root on most systems.
- `/etc/passwd` is a common, reliable target for confirming Linux-based path traversal because it exists on virtually every Unix-like system and is world-readable by default.
- This is the simplest possible form of path traversal: no filter evasion, encoding, or null-byte tricks are required because the application performs no sanitization at all.

---

## Remediation

- Avoid passing user-supplied input directly into filesystem APIs; instead, map a request to a file using an allowlist of permitted filenames or an indirect reference (such as an ID that is looked up server-side).
- If a filename parameter must be accepted, strip or reject path traversal sequences (`../`, `..\\`), and canonicalize the resulting path before verifying it still resides within the intended base directory.
- Run the application with a filesystem user account that has the minimum privileges necessary, so that even a successful traversal cannot reach sensitive files it has no permission to read.
- Avoid relying solely on filtering specific strings like `../`, since encoding variations and absolute paths can bypass naive filters; validate the final resolved path instead.

---

## References

- [PortSwigger: File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple)
- [PortSwigger: Directory traversal](https://portswigger.net/web-security/file-path-traversal)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)