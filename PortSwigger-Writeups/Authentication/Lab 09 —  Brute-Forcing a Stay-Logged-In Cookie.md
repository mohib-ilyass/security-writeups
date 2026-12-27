# PortSwigger Lab: Brute-Forcing a Stay-Logged-In Cookie

| Field                | Details                                                                |
| -------------------- | ---------------------------------------------------------------------- |
| **Category**         | Authentication                                                         |
| **Difficulty**       | Practitioner                                                           |
| **Tools**            | Burp Suite (Proxy, Repeater, Intruder)                                 |
| **Objective**        | Brute-force Carlos's stay-logged-in cookie and access his account page |
| **Test Credentials** | `wiener:peter`                                                         |
| **Victim Username**  | `carlos`                                                               |

---

## Overview

The lab's "Stay logged in" feature sets a persistent cookie that the server uses to recognize the user on later visits. This cookie is not a random token. It is built from the username and an MD5 hash of the user's password:

```text
base64(username + ':' + md5(password))
```

Because the cookie is predictable once the structure is known, an attacker can build a valid cookie for any user from a list of candidate passwords. Burp Intruder's payload processing rules can perform the same steps (hash, prefix, encode) on each password, so the attack does not need any custom code.

The attack has four steps:

1. **Decode the cookie:** Identify the structure and confirm that the hash is the MD5 of the password.
2. **Validate the rules:** Use your own password to confirm that the payload processing produces a valid cookie for `wiener`.
3. **Brute-force Carlos's cookie:** Replace the username and password list, then flag responses that show the authenticated **Update email** button.
4. **Access the account:** Load Carlos's account page using the matching cookie.

> **Screenshot 1:** Burp Proxy showing the `stay-logged-in` cookie in the `GET /my-account?id=wiener` request
>
> ![](screenshots/Pasted%20image%2020261210005612.png)

---

## Step 1: Examine the Stay-Logged-In Cookie

1. With Burp running, log in as `wiener:peter` and select **Stay logged in**.
2. In **Proxy > HTTP history**, locate the `GET /my-account?id=wiener` request and inspect the `stay-logged-in` cookie.
3. Decode the Base64 value in the Decoder. The decoded value has the form `wiener:<32-character hex string>`.
4. Confirm the hash. A 32-character hexadecimal string matches MD5 output. Hash your password to check:

```bash
echo -n "peter" | md5sum
```

The output should match the hex value in the decoded cookie. This confirms the cookie structure:

```text
base64("wiener:" + md5("peter"))
```

> **Screenshot 2:** Decoded cookie value in the Inspector panel
> ![](screenshots/Pasted%20image%2020261210005904.png)

5. Log out.

---

## Step 2: Brute-Force Carlos's Cookie

1. In **Proxy > HTTP history**, send the `GET /my-account?id=wiener` request to **Intruder**.
2. Set the attack type to **Sniper**. The `stay-logged-in` cookie value is added as the payload position.
3. Clear the `session` cookie value so that the request carries only the `stay-logged-in` cookie.

> **Screenshot 3:** Intruder positions tab with the `stay-logged-in` cookie marked and the `session` value cleared
> ![](screenshots/Pasted%20image%2020261210010009.png)

4. In the **Payloads** panel, load the candidate password list.
5. Under **Payload processing**, add the following rules in this order. They are applied to each payload in sequence:

| Order | Rule | Purpose |
|---|---|---|
| 1 | **Hash: MD5** | Converts the password to its MD5 hash |
| 2 | **Add prefix: `wiener:`** | Prepends the username and separator |
| 3 | **Base64-encode** | Encodes the combined value as the cookie expects |

> **Screenshot 4:** Payload processing rules & loaded password list
>
> ![](screenshots/Pasted%20image%2020261210010826.png)

6. In the **Settings** panel, add a **Grep - Match** rule with the simple string `Update email`. This string appears only when the page is loaded in an authenticated state.
7. Click **Start attack**.


> **Screenshot 5:** Grep - Match rule configured for `Update email`
>
> ![](screenshots/Pasted%20image%2020261210010906.png)

4. When the attack finishes, sort the results by the **Grep - Match** column or filter by the flagged responses. Only one request should contain `Update email`.
5. Record the payload from that request. This is the password's MD5 hash, which is not the password itself. The matching `stay-logged-in` cookie is the Base64 value that the payload produced.

> **Screenshot 6:** Results with the single flagged response highlighted
> ![](screenshots/Pasted%20image%2020261210011108.png)

**Identified stay-logged-in cookie for `carlos`:** `Y2FybG9zOjY3MGIxNDcyOGFkOTkwMmFlY2JhMzJlMjJmYTRmNmJk`

> **Note:** The solution works with the `session` cookie empty, and the `stay-logged-in` cookie alone identifies the account. Clearing `session` was a troubleshooting step after an earlier attempt failed. If the attack returns no flagged responses, check that the rules are in the correct order and that the prefix matches the username exactly, including the colon.

---

## Step 3: Access Carlos's Account

1. In the browser, replace the `stay-logged-in` cookie with the identified value. (You can also decode the cookie, crack the hash and use the password to login.)
2. Load `/my-account` to access Carlos's account page.

> **Screenshot 7:** Carlos's account page loaded with the forged cookie & Lab solved banner
> ![](screenshots/Pasted%20image%2020261210011502.png)

---

## Key Takeaways

- A persistent login cookie must be a random, unpredictable token stored on the server, not a value derived from the username and a password hash.
- Unsalted MD5 is fast to compute and easy to reverse for common passwords, which makes the hash a weak basis for an authentication token.
- Burp's payload processing rules can chain transformations (hash, prefix, encode), so cookie construction logic can be reproduced for brute-force attacks.
- A response marker such as `Update email` gives a reliable signal for distinguishing successful guesses in automated attacks.

---

## Remediation

- Generate the stay-logged-in token as a long random value, store only a hash of it server-side, and bind it to the user account.
- Do not derive authentication tokens from the password or its hash.
- Invalidate persistent tokens on logout and on password change.
- Rate limit or lock out repeated requests that present invalid persistent cookies.

---

## References

- [PortSwigger: Brute-forcing a stay-logged-in cookie](https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie)
- [PortSwigger: Authentication](https://portswigger.net/web-security/authentication)
- [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
  
  