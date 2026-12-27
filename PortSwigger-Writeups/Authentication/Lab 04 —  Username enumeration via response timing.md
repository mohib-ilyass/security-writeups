# PortSwigger Lab: Username enumeration via response timing

| Field | Details |
|---|---|
| **Category** | Authentication |
| **Difficulty** | Practitioner |
| **Tools** | Burp Suite (Repeater, Intruder) |
| **Objective** | Enumerate a valid username, brute-force its password, and access the account page |
| **Test Credentials** | `wiener:peter` |

---

## Overview

This lab's login form leaks information through response times. When the username does not exist, the application responds in roughly constant time. When the username is valid, the response time increases with the length of the submitted password, most likely because the application performs password hashing only for existing accounts.

The lab also applies IP-based brute-force protection. This control trusts the `X-Forwarded-For` header, so an attacker can spoof a different source IP on each request and avoid being blocked.

The attack has three phases:

1. **Bypass IP blocking:** Use `X-Forwarded-For` to rotate the apparent source IP.
2. **Enumerate the username:** Use a long password to amplify the timing difference, then identify the username with the longest response time.
3. **Brute-force the password:** Test a password list against the identified username and look for a `302` redirect.

**Screenshot 1:** Burp Proxy showing the intercepted `POST /login` request
![](screenshots/Pasted%20image%2020261130233411.png)

---

## Step 1: Identify the IP Block and Bypass It

1. With Burp running, submit several invalid login attempts through the browser.
2. Send the `POST /login` request to **Repeater**.
3. Submit repeated failed attempts until the application blocks your IP.
4. Add the header `X-Forwarded-For: 1` to the request and resend it. The block no longer applies.
5. Change the header value and confirm that each new value is treated as a different client.

**Screenshot 2:** Repeater showing the blocked response

![](screenshots/Pasted%20image%2020261130233633.png)

**Screenshot 3:** Repeater request with the `X-Forwarded-For` header and a successful response
![](screenshots/Pasted%20image%2020261130233732.png)

---

## Step 2: Confirm the Timing Behavior

1. In Repeater, submit an invalid username with a short password and note the response time.
2. Submit an invalid username with a long password (about 100 characters) and compare the response time.
3. Submit your own username, `wiener`, with the same long password.
4. Observe that the valid username takes noticeably longer to respond, and that the delay grows with password length.

**Screenshot 4:** Repeater response for an invalid username with a long password
 
![](screenshots/Pasted%20image%2020261201200404.png)

 **Screenshot 5:** Repeater response for the valid username `wiener` with a long password

![](screenshots/Pasted%20image%2020261201200239.png)

Note: You have to note the response time to feel the difference. The request with correct username will take noticeably longer to complete than other.

---

## Step 3: Enumerate the Username with Intruder

1. Send the request to **Intruder** and set the attack type to **Pitchfork**.
2. Add a payload position to the `X-Forwarded-For` header and another to the `username` parameter.
3. Set the `password` parameter to a string of about 100 characters so the timing difference is large enough to measure.

```http
POST /login HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
X-Forwarded-For: §1§

username=§invalid-user§&password=aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

**Screenshot 6:** Intruder positions tab with both payload positions configured
![](../../../screenshots/Pasted%20image%2020261201195717.png)

4. In the **Payloads** panel, select **Payload position 1** and choose the **Numbers** payload type. Set the range from `1` to `100`, the step to `1`, and the maximum fraction digits to `0`. This spoofs a different IP for each request.
5. Select **Payload position 2** and load the candidate username list. Pitchfork pairs each IP value with one username, so both lists should be the same length.
6. In the **Columns** menu, enable **Response received** and **Response completed** so response times appear in the results table.
7. Click **Start attack**.

 **Screenshot 7:** Payloads panel configured with the number range for position 1

![](screenshots/Pasted%20image%2020261130234230.png)

 **Screenshot 8:** Payloads panel with the username list for position 2

![](screenshots/Pasted%20image%2020261130234307.png)

8. When the attack finishes, sort the results by **Response received** or **Response completed**. One response takes significantly longer than the others.
9. Repeat the request for that username several times to confirm that the delay is consistent.

 **Screenshot 9:** Results table sorted by response time, with the outlier highlighted

![](screenshots/Pasted%20image%2020261201200752.png)

**Identified username:** `auto`

---

## Step 4: Brute-Force the Password

1. Create a new Intruder attack using the same request, with the **Pitchfork** attack type.
2. Keep a payload position on `X-Forwarded-For` and set the `username` parameter to the identified username.
3. Add a payload position to the `password` parameter.

```http
POST /login HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
X-Forwarded-For: §1§

username=<valid-username>&password=§invalid-password§
```

**Screenshot 10:** Intruder configured with the valid username and both payload positions

![](screenshots/Pasted%20image%2020261201200953.png)


4. Load the numbers list into **Payload position 1** and the candidate password list into **Payload position 2**.
5. Click **Start attack**.
6. When the attack finishes, sort the results by **Status code**. The single request returning `302 Found` contains the correct password.

**Screenshot 11:** Results sorted by status code with the `302` response highlighted

![](screenshots/Pasted%20image%2020261201200841.png)

**Identified password:** `master`

---

## Step 5: Log In and Solve the Lab

1. Log in through the lab's login page with the identified username and password.
2. Open **My account** to complete the lab.

**Screenshot 12:** Lab solved banner

![](screenshots/Pasted%20image%2020261201201318.png)

---

## Key Takeaways

- Response timing can reveal valid usernames even when every visible message is identical.
- Long inputs amplify timing differences, which makes small server-side differences easier to measure.
- Trusting client-supplied headers such as `X-Forwarded-For` for security decisions allows IP-based controls to be bypassed.
- Enumerating a valid username first reduces the password attack to a single account.

---

## Remediation

- Perform the same processing for valid and invalid usernames, including password hashing, so response times do not depend on whether the account exists.
- Use a constant-time comparison path, for example by hashing against a dummy value when the user is not found.
- Do not trust `X-Forwarded-For` unless it is set by a known reverse proxy. Rate limit based on the actual connection address and on the targeted account.
- Apply account-level lockout or progressive delays, and enable multi-factor authentication.

---

## References

- [PortSwigger: Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)
- [PortSwigger: Authentication](https://portswigger.net/web-security/authentication)
- [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)