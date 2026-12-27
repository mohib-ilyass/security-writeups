# PortSwigger Lab: Username Enumeration via Account Lock

| Field                   | Details                                                                           |
| ----------------------- | --------------------------------------------------------------------------------- |
| **Category**            | Authentication                                                                    |
| **Difficulty**          | Practitioner                                                                      |
| **Tools**               | ffuf (username enumeration), Burp Suite Community Intruder (password brute-force) |
| **Objective**           | Enumerate a valid username, brute-force its password, and access the account page |
| **Identified Username** | `arizona`                                                                         |

---

## Overview

The login form locks an account after repeated failed attempts, but the lock is applied only when the username exists. A valid, locked account returns a different error message and a longer response than a non-existent username. An attacker can use this difference to identify valid usernames without knowing any passwords.

The attack has three steps:

1. **Enumerate usernames:** Send each candidate username several times with ffuf in cluster bomb mode, then sort the results by response length.
2. **Brute-force the password:** Run a Sniper attack in Burp Intruder against the identified username and look for the response that contains no error message.
3. **Log in:** Wait for the lock to reset, then authenticate with the recovered credentials.

> **Screenshot 1:** Intercepted failed `POST /login` request in Burp Proxy
>
> ![](screenshots/Pasted%20image%2020261208005637.png)

---

## Step 1: Enumerate Valid Usernames with ffuf

Burp Intruder's Community Edition is throttled, so ffuf was used for the enumeration phase. Each username is sent five times, which is enough failed attempts to trigger the lock on a valid account. The `COUNT` keyword is a sequence from 1 to 5, and the cluster bomb mode pairs every username with every count.

```bash
ffuf -u https://<lab-id>.web-security-academy.net/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=COUNT" \
  -mode clusterbomb \
  -w usernames.txt:USER \
  -w <(seq 1 5):COUNT \
  -mc all -of json -o enum.json -s
```

> **Screenshot 2:** ffuf running in cluster bomb mode
> ![](screenshots/Pasted%20image%2020261208005708.png)

Results are written to JSON, so they can be sorted by response length with `jq`:

```bash
jq -r '.results[] | "\(.length)\t\(.input.USER)\t\(.input.COUNT)"' enum.json | sort -rn | head -20
```

The output shows that every entry for `arizona` is longer than the baseline (`3288` bytes against `3236` bytes). Both entries at the top of the list come from the high-count requests, where the account lock has been triggered.

```text
3288    arizona 5
3288    arizona 4
3236    vagrant 5
3236    vagrant 4
...
```

> **Screenshot 3:** `jq` output sorted by response length, with `arizona` at the top
>
![](screenshots/Pasted%20image%2020261208005754.png)

To confirm the result, send the `arizona` request to Burp Repeater or load it in the browser. The response contains the account-lock message `You have made too many incorrect login attempts.`, which only a valid account produces.

> **Screenshot 4:** Response body showing the account-lock message for `arizona`
> ![](screenshots/Pasted%20image%2020261208005853.png)

**Identified username:** `arizona`

---

## Step 2: Brute-Force the Password with Burp Intruder

1. Send the `POST /login` request to **Intruder** and set the attack type to **Sniper**.
2. Set the `username` parameter to `arizona` and mark the `password` parameter as the payload position:

```http
POST /login HTTP/1.1
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=arizona&password=§invalid-password§
```

> **Screenshot 5:** Intruder positions tab with the password payload position
> ![](screenshots/Pasted%20image%2020261208005946.png)

3. In the **Payloads** panel, load the candidate password list.
4. In the **Settings** tab, add a **Grep - Extract** rule that captures the error message text.
5. Click **Start attack**.

> **Screenshot 6:** Grep - Extract rule configured for the error message
> ![](screenshots/Pasted%20image%2020261208010036.png)

6. When the attack finishes, review the **Grep extract** column. Most responses show an error message, such as `Incorrect password` or the account-lock message. One response shows no error message, which indicates a successful login.
7. Record the password from that request.

> **Screenshot 7:** Results with the response that contains no error message highlighted
>
![](screenshots/Pasted%20image%2020261208010104.png)

**Identified password:** `<shadow>`

---

## Step 3: Log In and Solve the Lab

1. Wait approximately one minute so the account lock can reset.
2. Log in through the lab's login page as `arizona` with the identified password.
3. Open **My account** to complete the lab.

> **Screenshot 8:** Account page after successful login

![](../../../screenshots/Pasted%20image%2020261208010222.png)

> **Note: Correct Password Returns No Error While the Account Is Locked**
>
> **Symptom:** After the account was locked, every wrong password returned the account-lock message `You have made too many incorrect login attempts.` One password returned no error message at all, and its response length was different from the others.
>
> **Cause:** The application displays the lock message for failed attempts, but the correct password does not trigger the same message. The missing error text and the different response length reveal the valid password, even while the account is locked.
>
> **Resolution:**
> 1. Run the password attack with Grep - Extract configured for the error message.
> 2. Identify the response with no error message and a different length.
> 3. Wait about one minute for the lock to reset.
> 4. Log in with the identified username and password. The lab is solved once you reach the account page.
>
> **Tip:** Sort by the Grep extract column, then by Length, to isolate the outlier quickly. Do not assume the password is correct until you confirm it with a real login after the lock expires.

---

## Key Takeaways

- Account lockout leaks information when it is applied only to existing accounts.
- Sending each candidate several times triggers the lock on valid accounts, which makes the difference in response length easy to measure.
- A `jq` one-liner over ffuf's JSON output is a fast way to find the outlier among hundreds of results.
- Burp Intruder's Community Edition is throttled, so for the enumeration phase ffuf is a practical alternative. Intruder remains useful for targeted attacks like the password step.

---

## Remediation

- Return the same error message, status code, and response length whether or not the username exists or the account is locked.
- Apply lockouts and rate limits to all usernames in the same way, including those that do not exist.
- Use temporary, progressive delays instead of a fixed lock that reveals account existence.
- Enable multi-factor authentication so a discovered password alone is not sufficient.

---

## References

- [PortSwigger: Username enumeration via account lock](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)
- [PortSwigger: Authentication](https://portswigger.net/web-security/authentication)
- [ffuf documentation](https://github.com/ffuf/ffuf)
- [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)