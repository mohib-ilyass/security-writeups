# 🔐 NeoVault — HTB Web Challenge Writeup

**Platform:** Hack The Box
**Category:** Web
**Difficulty:** Very Easy
**Description:** *"NeoVault is a trusted banking app that allows users to effortlessly transfer funds to one another and conveniently download their transaction history. You're invited to explore the app, find potential vulnerabilities, and uncover the hidden flag within."*

> [!NOTE]
> This writeup covers a **retired** HTB challenge. Per HTB's content guidelines, the flag shown below is partially redacted — solve the challenge yourself to get the full string.

---

## 📌 TL;DR

The core vulnerability was an **IDOR (Insecure Direct Object Reference)** hiding behind an **undocumented / deprecated API version**. The live app used `v2` of the transaction-report endpoint, which correctly scoped requests to the logged-in user. However, an older `v1` endpoint was still active and accepted a raw `_id` parameter in the request body — meaning any authenticated user could pull **any other user's transaction PDF report**, including the account holding the flag.

**Vulnerability class:** Broken Object Level Authorization (BOLA/IDOR) via API version downgrade
**Impact:** Full disclosure of any user's transaction history / PII

---

## 🗺️ 1. Initial Recon

Spun up the instance and got the target IP + port. Fired up Burp Suite to intercept traffic before clicking around, so every request would be logged for later review.

![Homepage of NeoVault](screenshots/Pasted%20image%2020260809153620.png)

The app only offers two entry points:

- `/register` — create a new account
- `/login` — authenticate, redirects to `/dashboard`

Since there's nothing to test pre-auth, I registered a throwaway account (`test_user` / `Test@1234`) to get inside.

![Registering a new account](screenshots/Pasted%20image%2020260809153908.png)

---

## 🧭 2. Mapping the Dashboard

After logging in, `/dashboard` presents four tabs:

| Tab | Function |
|---|---|
| **Overview** | Balance summary |
| **Transfer** | Send funds to another username |
| **Transactions** | View history + download a PDF report |
| **Settings** | Update account email |

![Dashboard overview](screenshots/Pasted%20image%2020260809154028.png)

Interestingly, right after registering, my transaction history already showed a **$100 deposit from a user called `neo_system`** — a "welcome bonus." This is the first hint: it leaks the existence of a privileged/system-like account, and its details show up in **my own** API responses.

![Unexpected incoming transaction from neo_system](screenshots/Pasted%20image%2020260809154250.png)

I clicked through every tab with Burp's proxy running to build a map of the underlying API calls (e.g. `/api/v2/transactions`, `/api/v2/transactions/download-transactions`, `/api/v2/transfer`, `/api/v2/inquire`).

---

## 🕵️ 3. Vulnerability Hunting

A quick pass of the usual suspects:

- [x] SQLi payloads on login/transfer fields → nothing
- [x] JWT tampering (alg confusion, signature stripping) → nothing usable
- [x] Directory / endpoint fuzzing → confirmed `/api/v2/...` namespace
- [x] Parameter fuzzing on transfer/settings → nothing
- [x] **Testing for older API versions** → 🎯 jackpot

Since the app explicitly used `v2` in every path, the obvious next move was to try `v1`.

![Comparing v2 vs v1 requests](screenshots/Pasted%20image%2020260809155534.png)

---

## 🚩 4. Exploiting the Report Endpoint (IDOR)

The "Transactions" tab lets you download a PDF statement. That request looked like:

```http
POST /api/v2/transactions/download-transactions HTTP/1.1
Host: <target>:<port>
Content-Type: application/json
Cookie: session=<snip>

{
  "some_param": "..."
}
```

I sent this to Burp Repeater and simply swapped `v2` → `v1` in the path:

```http
POST /api/v1/transactions/download-transactions HTTP/1.1
Host: <target>:<port>
Content-Type: application/json
Cookie: session=<snip>

{}
```

The response came back with:

```json
{ "message": "_id is not provided" }
```

> [!WARNING]
> **Key Finding:** The `v1` endpoint doesn't infer the user from the session — it expects the caller to explicitly supply a Mongo `_id`. This is a textbook **IDOR**: authorization was removed/forgotten in the legacy version, and the object reference (`_id`) is fully attacker-controlled.

![v1 endpoint responding with "_id is not provided"](screenshots/Pasted%20image%2020260809160155.png)

### 4.1 Grabbing `neo_system`'s ID

Since `neo_system` had already appeared in my own `/api/v2/transactions` response (from that welcome bonus), its MongoDB `_id` was sitting right there in the JSON.

![neo_system's ObjectId in the transactions API response](screenshots/Pasted%20image%2020260809170550.png)

Or, you can simply make a trivial transaction to `neo_system` and grab the id.

![Grabbing neo_system's id via a trivial transfer](screenshots/Pasted%20image%2020260809170727.png)

### 4.2 Forging the v1 Request

Rebuilt the request with the harvested `_id`:

```http
POST /api/v1/transactions/download-transactions HTTP/1.1
Host: <target>:<port>
Content-Type: application/json
Cookie: session=<snip>

{
  "_id": "<neo_system_object_id>"
}
```

This returned a `200 OK` with a PDF — **`neo_system`'s full transaction history**, not mine.

![Successfully downloaded neo_system's PDF report via v1 IDOR](screenshots/Pasted%20image%2020260809171116.png)

---

## 🔗 5. Pivoting to the Flag Account

Inside `neo_system`'s report, one of the line items showed an outgoing transfer to a user named **`user_with_flag`** — the actual target.

![Transaction entry revealing the user_with_flag username](screenshots/Pasted%20image%2020260809171322.png)

To get *their* MongoDB `_id`, there were two options:

1. Send them a trivial transfer and read the ID back from my own transaction log (same trick as with `neo_system`), **or**
2. Use the `/api/v2/inquire` (or similar "recipient lookup") endpoint used by the Transfer form, which resolves a username → user object (including `_id`) before a transfer is confirmed.

I used option 1:

![Grabbing user_with_flag's id via a trivial transfer](screenshots/Pasted%20image%2020260809172748.png)

---

## 🏁 6. Downloading the Flag Report

With `user_with_flag`'s `_id` in hand, repeated the exact same `v1` downgrade attack.
Keep the intercept on, change the API endpoint from `api/v2` to `api/v1`, and submit `_id = <user_with_flag's _id>` in the body of the POST request to pull the transaction report for `user_with_flag`:

```http
POST /api/v1/transactions/download-transactions HTTP/1.1
Host: <target>:<port>
Content-Type: application/json
Cookie: session=<snip>

{
  "_id": "<user_with_flag_object_id>"
}
```

![Final request forging user_with_flag's report](screenshots/Pasted%20image%2020260809180318.png)

Forward the request and the PDF report for `user_with_flag` gets downloaded.

Opening it, the flag was sitting inside a transaction **description field**:

> [!IMPORTANT]
> **Flag (partially redacted):** `HTB{...redacted_for_public_writeup...}`
>
> Screenshot below has the flag blurred/cropped intentionally — this is a retired HTB challenge, but flags are still withheld from public writeups per good practice. Solve it yourself to see the full string!

![Flag visible inside the downloaded PDF's transaction description (redacted)](screenshots/Pasted%20image%2020260809181131.png)

---

## 🧠 7. Root Cause Analysis

| Issue | Why it happened |
|---|---|
| **Legacy endpoint left reachable** | `v1` of the report API was superseded by `v2` but never decommissioned or removed from the router. |
| **Missing authorization check** | `v1` trusted a client-supplied `_id` instead of deriving the user from the authenticated session (`v2` presumably fixed this). |
| **Predictable / leaky object references** | MongoDB ObjectIds were exposed directly in API responses (e.g., inside transaction history), making them trivial to harvest without needing to guess/bruteforce them. |
| **Sensitive data reuse across users** | The "welcome bonus" from `neo_system` unintentionally leaked a privileged account's ID to every new registrant — an easy pivot point. |

---

## 🛡️ 8. Remediation / Lessons Learned

- **Retire deprecated API versions properly** — don't just stop *documenting* `v1`, remove it or forward it through the same authz middleware as `v2`.
- **Never trust client-supplied object IDs** for "who am I" logic — always derive the acting user from the verified session/JWT, server-side.
- **Don't leak internal identifiers** (Mongo `_id`, sequential PKs, etc.) in API responses unless strictly necessary; if you must return them, still enforce object-level authorization on every subsequent lookup.
- **Test every version of an endpoint** you can find — versioned APIs are a classic place for security regressions to hide.
- Any endpoint that **returns bulk user data** (reports, exports, PDFs) deserves extra scrutiny for IDOR/BOLA during a pentest — it's one of the highest-value targets in an app.

---

## 📚 References

- Challenge: [NeoVault — Hack The Box](https://app.hackthebox.com/challenges/NeoVault)
- OWASP: [Insecure Direct Object References (IDOR)](https://owasp.org/www-community/attacks/Insecure_Direct_Object_Reference)
- OWASP API Security Top 10: [API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)