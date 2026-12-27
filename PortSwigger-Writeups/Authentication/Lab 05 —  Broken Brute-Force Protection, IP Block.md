# PortSwigger Lab: Broken Brute-Force Protection, IP Block

| Field | Details |
|---|---|
| **Category** | Authentication |
| **Difficulty** | Practitioner |
| **Tools** | Burp Suite (Proxy, Intruder) |
| **Objective** | Brute-force the victim's password, then log in and access their account page |
| **Test Credentials** | `wiener:peter` |
| **Victim Username** | `carlos` |

---

## Overview

This lab's login form blocks an IP address after three consecutive failed login attempts. The protection is implemented incorrectly: the failed-attempt counter resets whenever a login succeeds, including a login to the attacker's own account. By alternating valid logins for `wiener` with guesses for `carlos`, an attacker can keep the counter below the threshold and brute-force Carlos's password.

The attack has three steps:

1. **Understand the protection:** Confirm that a successful login resets the failed-attempt counter.
2. **Build the payload lists:** Alternate `wiener` and `carlos` as usernames, and pair each candidate password with `wiener:peter` as the reset.
3. **Brute-force Carlos's password:** Run a Pitchfork attack with one concurrent request so the attempts reach the server in order, then identify the `302` response for `carlos`.

**Screenshot 1:** Burp Proxy showing the intercepted `POST /login` request

![](screenshots/Pasted%20image%2020261201205322.png)

---

## Step 1: Confirm the Lockout Behavior

1. With Burp running, submit three invalid login attempts through the browser.
2. Observe that the fourth attempt is blocked, even with correct credentials.
3. Repeat the test, but log in to `wiener:peter` after two failed attempts. Observe that the counter resets and further failed attempts are accepted.

**Screenshot 2:** Blocked response after three failed login attempts

![](screenshots/Pasted%20image%2020261201205417.png)

**Screenshot 3:** Successful login to `wiener` resetting the counter

![](screenshots/Pasted%20image%2020261201205744.png)

---

## Step 2: Configure the Intruder Attack

1. Submit an invalid username and password, then send the `POST /login` request to **Intruder**.
2. Set the attack type to **Pitchfork**.
3. Mark the `username` and `password` parameters as payload positions:

```http
POST /login HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=§invalid-user§&password=§invalid-password§
```

 **Screenshot 4:** Intruder positions tab with both payload positions marked

![](screenshots/Pasted%20image%2020261201205845.png)

4. Open the **Resource pool** side panel, add the attack to a new resource pool, and set **Maximum concurrent requests** to `1`. This ensures the requests reach the server in the order they are sent, so each reset happens before the next failure is counted.

**Screenshot 5:** Resource pool configured with maximum concurrent requests set to 1

![](screenshots/Pasted%20image%2020261201205958.png)

---

## Step 3: Build the Payload Lists

1. In the **Payloads** panel, select **Payload position 1** (username).
2. Load a list that alternates between `wiener` and `carlos`, starting with `wiener`. Carlos should appear at least 100 times.

```text
wiener
carlos
wiener
carlos
...
```

3. Edit the candidate password list so that `peter` is inserted before each candidate password. This keeps each `wiener` attempt aligned with a correct login that resets the counter.

```text
peter
<candidate-password-1>
peter
<candidate-password-2>
peter
<candidate-password-3>
...
```

4. Select **Payload position 2** (password) and load the edited password list.

**Screenshot 6:** Payload position 1 with the alternating username list

![](screenshots/Pasted%20image%2020261201210057.png)

**Screenshot 7:** Payload position 2 with `peter` interleaved with the candidate passwords

![](screenshots/Pasted%20image%2020261201210147.png)

---

## Step 4: Run the Attack and Identify the Password

1. Click **Start attack**.
2. When the attack finishes, filter the results to hide responses with a `200` status code.
3. Sort the remaining results by the **Payload 1** (username) column. Only one `302` response should be associated with `carlos`.
4. Record the password from the **Payload 2** column for that row.

**Screenshot 8:** Results filtered to hide `200` responses

![](screenshots/Pasted%20image%2020261201210501.png)

**Screenshot 9:** Sorted results showing the single `302` response for `carlos`

![](screenshots/Pasted%20image%2020261201210350.png)

**Identified password for `carlos`:** `robert`

---

## Step 5: Log In and Solve the Lab

1. Log in through the lab's login page as `carlos` with the identified password.
2. Open **My account** to complete the lab.

 **Screenshot 10:** Carlos's account page after login & Lab solved banner

![](screenshots/Pasted%20image%2020261201210610.png)

---

## Key Takeaways

- Brute-force protections must track failures per account as well as per IP, and must not reset on unrelated successful logins.
- A counter that resets on success can be defeated by interleaving valid logins with guesses.
- Request ordering matters in race-sensitive attacks. Limiting concurrency to one request preserves the intended sequence.
- Filtering by status code and sorting by username quickly isolates the single successful attempt among hundreds of results.

---

## Remediation

- Track failed attempts per targeted account and per source, and do not reset the counter on a successful login to a different account.
- Use progressive delays or CAPTCHA after repeated failures, rather than a fixed block that an attacker can reset.
- Do not trust client-supplied headers such as `X-Forwarded-For` when making security decisions.
- Enable multi-factor authentication to limit the impact of a guessed password.

---

## References

- [PortSwigger: Broken brute-force protection, IP block](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)
- [PortSwigger: Authentication](https://portswigger.net/web-security/authentication)
- [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)