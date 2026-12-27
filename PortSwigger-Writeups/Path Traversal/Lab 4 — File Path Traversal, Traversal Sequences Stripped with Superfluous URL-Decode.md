# PortSwigger Lab: File Path Traversal, Traversal Sequences Stripped with Superfluous URL-Decode

|Field|Details|
|---|---|
|**Category**|File Path Traversal|
|**Difficulty**|Practitioner|
|**Tools**|Burp Suite (Proxy, Repeater)|
|**Objective**|Retrieve the contents of `/etc/passwd`|
|**Payload Used**|`..%252f..%252f..%252fetc/passwd`|

---

## Overview

The product image display functionality blocks input that contains path traversal sequences, but it checks for those sequences before performing a URL-decode of the input, and then URL-decodes the filename an extra, unnecessary time afterward. This gives an attacker a chance to hide a traversal sequence from the initial check by double-encoding it. Burp (and the browser) will URL-decode the request once automatically on the way in, so a payload that is encoded twice arrives at the traversal filter already decoded once, meaning the filter sees a harmless-looking string. The application's own superfluous second decode then turns that harmless string into a working `../` sequence, after the filter has already approved it.

The attack is a single step:

1. **Double URL-encode the traversal sequence:** Intercept a request that fetches a product image and replace the filename with a payload where each `../` is encoded twice, so it slips past the filter and is only fully decoded afterward.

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

![](screenshots/Pasted%20image%2020261227202625.png)

---

## Step 2: Confirm Traversal Sequences Are Blocked

1. Try the simple traversal payload from a previous lab:

```
../../../etc/passwd
```

2. Observe that the application detects the `../` sequences and blocks the request.
3. Try a single URL-encoded version:

```
..%2f..%2f..%2fetc/passwd
```

4. Observe that this is also blocked, since Burp/the server decodes it once before the filter runs, leaving a plain `../` sequence for the filter to catch.

> **Screenshot 2:** Blocked response when using plain and single-encoded traversal sequences

![](screenshots/Pasted%20image%2020261227202713.png)

---

## Step 3: Bypass the Filter with Double URL-Encoding

1. Replace the value of the `filename` parameter with a payload where each `/` in the traversal sequence is URL-encoded twice (`%2f` becomes `%252f`, since `%25` is the encoded form of `%`):

```
..%252f..%252f..%252fetc/passwd
```

Full request:

```http
GET /image?filename=..%252f..%252f..%252fetc/passwd HTTP/1.1
Host: <lab-id>.web-security-academy.net
```

2. Send the request. When this reaches the server, the request layer decodes `%25` to `%`, leaving `..%2f..%2f..%2fetc/passwd` for the traversal filter to inspect. Since there is no literal `../` or `..%2f` pattern left for a filter that only checks for raw traversal sequences at that point, the check passes. The application then performs its own extra URL-decode, turning `%2f` into `/` and reconstructing the `../../../etc/passwd` sequence after the filter has already run.

---

## Step 4: Confirm the File Contents

The response body contains the contents of `/etc/passwd`, confirming the double-encoded payload bypassed the filter and was fully decoded into a working traversal sequence before the file was read.

> **Screenshot 3:** Response body showing the contents of `/etc/passwd`

![](screenshots/Pasted%20image%2020261227202752.png)

> **Screenshot 4:** Lab solved banner

![](screenshots/Pasted%20image%2020261227202935.png)

---

## Key Takeaways

- Performing input validation before decoding, and then decoding again afterward, allows an attacker to hide a malicious pattern from the filter by encoding it an extra time, since the filter only ever sees the once-decoded (and therefore "clean") version.
- Double URL-encoding (`%25` followed by the original encoded character, e.g. `%252f` for `/`) is a classic technique for surviving one layer of automatic decoding while still resolving to the dangerous character after a second decode.
- Any time an application decodes input more than once, or decodes it again after a security check has already run, that extra decode step is a potential bypass opportunity, regardless of how thorough the original check was.
- As in the earlier traversal labs, `/etc/passwd` remains a reliable target for confirming a Linux-based path traversal bypass has succeeded.

---

## Remediation

- Validate and canonicalize input only after all decoding has been fully performed, and never decode user input more than once.
- Avoid performing security checks before a final decode step; the check must run on the exact string that will ultimately be used to build the file path.
- Resolve the supplied filename against the base directory, canonicalize the result, and explicitly verify the canonical path still starts with the expected base directory before using it, rejecting the request if it does not.
- Use an allowlist of permitted filenames, or an indirect reference such as a database ID mapped to a filename server-side, rather than accepting a user-supplied path at all.

---

## References

- [PortSwigger: File path traversal, traversal sequences stripped with superfluous URL-decode](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)
- [PortSwigger: Directory traversal](https://portswigger.net/web-security/file-path-traversal)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)