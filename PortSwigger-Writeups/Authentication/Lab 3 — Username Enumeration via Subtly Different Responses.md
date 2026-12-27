# PortSwigger Lab: Username Enumeration via Subtly Different Responses

| Field | Details |
|---|---|
| **Category** | Authentication |
| **Difficulty** | Practitioner |
| **Tools** | Burp Suite (Proxy, Intruder) |
| **Objective** | Identify a valid username and password, then log in to access the account page |

---

## Overview

The login page returns the same visible error for invalid usernames and invalid passwords, but a valid username produces a subtly different raw response. The difference is a trailing space after the full stop in the error message. Burp Intruder can detect this by extracting the error text from every response and sorting the results.

The attack has two phases:

1. **Username enumeration:** Find the one username whose response differs.
2. **Password brute-force:** Use that username against a password list and look for a `302` redirect.

---

## Step 1: Capture the Login Request

1. Submit an invalid username and password through the login form with Burp running.
2. In **Proxy > HTTP history**, locate the `POST /login` request.
3. Right-click the request and select **Send to Intruder**.

**Screenshot 1:** HTTP history showing the `POST /login` request

![](screenshots/Pasted%20image%2020261129173036.png)

---

## Step 2: Enumerate Valid Usernames

1. In the **Intruder** tab, confirm the `username` parameter is marked as the payload position:

```http
POST /login HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=§invalid-user§&password=invalid-password
```

**Screenshot 2:** Intruder positions tab with the username payload marked

![](screenshots/Pasted%20image%2020261129173339.png)

2. In the **Payloads** panel, keep the type set to **Simple list** and load the candidate username list.

**Screenshot 3:** Payloads panel with the username list loaded

![](screenshots/Pasted%20image%2020261129173423.png)

3. In the **Settings** tab, under **Grep - Extract**, click **Add**. Highlight the text `Invalid username or password.` in the response and click **OK**.

**Screenshot 4:** Grep - Extract dialog with the error message highlighted

![](screenshots/Pasted%20image%2020261129173932.png)


4. Click **Start attack**.
5. When the attack finishes, sort the results by the extracted column. Most rows show the same message. Locate the one row that differs.
6. Inspect that response. The message has a trailing space after the full stop.

**Screenshot 5:** Sorted results with the anomalous response highlighted

![](screenshots/Pasted%20image%2020261129180346.png)

**Identified username:** `ap`

---

## Step 3: Brute-Force the Password

1. Close the results window and return to the **Intruder** tab.
2. Set the request body to use the valid username and mark the password as the payload position:

```http
POST /login HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=<valid-username>&password=§invalid-password§
```

**Screenshot 6:** Intruder configured with the password payload position

![](screenshots/Pasted%20image%2020261129180505.png)

3. In the **Payloads** panel, clear the username list and load the candidate password list.
4. Click **Start attack**.
5. When the attack finishes, sort the results by **Status code**. The single request returning `302 Found` is the correct password. Failed attempts return `200 OK`.

**Screenshot 7:** Results sorted by status code with the `302` response highlighted

![](screenshots/Pasted%20image%2020261129180718.png)

**Identified password:** `<valid-password>`

---

## Step 4: Log In and Solve the Lab

1. Log in through the lab's login page with the identified credentials.
2. Open **My account** to solve the lab.

**Screenshot 8:** Lab solved banner

![](screenshots/Pasted%20image%2020261129180903.png)

---

## Key Takeaways

- Identical visible messages can still leak information through subtle differences in the raw response.
- Grep extraction and sorting reveal small differences across many responses quickly.
- Enumerating a valid username first reduces the password attack to a single account.

---

## Remediation

- Return identical responses for valid and invalid usernames, including whitespace, length, and status codes.
- Keep response timing consistent for existing and non-existing accounts.
- Apply rate limiting or account lockout to the login endpoint.
- Enable multi-factor authentication.

---

## References

- [PortSwigger: Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)
- [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)