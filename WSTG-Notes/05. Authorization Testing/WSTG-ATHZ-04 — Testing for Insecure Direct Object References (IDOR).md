## 🎯 What This Test Is For

IDOR happens when an app uses a **user-supplied value directly** to fetch an object (a database row, file, page, function) **without checking if you're actually allowed to access it.** Change the ID in a request, get someone else's data. No fancy exploit needed — just a number or filename you can guess or increment.

> 🔥 IDOR is one of the most common, easiest-to-find, and highest-impact bugs in bug bounty — often just "change the number in the URL and see what happens."

---

## 🧩 The Core Pattern

```
App does:  fetch_object(user_input)
Instead of: fetch_object(user_input) + check("does THIS user own THIS object?")
```

## The object lookup itself works fine — it's the **missing authorization check** that's the bug.

## 🕵️ How to Test — General Method

```
1. Map every place user input is used to reference an object directly:
   - DB record lookups (?id=, ?invoice=, ?orderID=)
   - File references (?img=, ?file=, ?doc=)
   - User/account references (?user=, ?username=)
   - Functionality/menu references (?menuitem=, ?page=)

2. Get TWO test accounts with different owned objects
   (this saves time — you don't have to guess IDs, you know a real
   "belongs to someone else" ID to test against)

3. Log in as User A, note an object ID that belongs to User A
4. Log in as User B, try accessing User A's object ID
5. Does it work? → IDOR confirmed
```

> 💡 Having 2+ test users is the single biggest time-saver for this test — you're not blindly guessing IDs, you have a KNOWN valid target to test unauthorized access against.

---

## 🎯 4 Classic IDOR Scenarios

---

### 1️⃣ Direct Database Record Access

```
http://foo.bar/somepage?invoice=12345
```

The `invoice` value goes straight into a DB query.

```
Test: get an invoice ID belonging to a DIFFERENT test user
→ swap it into your own session's request
→ does it return their invoice details?
```

---

### 2️⃣ Direct Operation on the System

```
http://foo.bar/changepassword?user=someuser
```

Often part of a multi-step flow — first request says "which user," next step sets the new password (sometimes without even asking for the current one).

```
Test: while logged in as yourself, change the user= value to
      a DIFFERENT username
→ can you change ANOTHER user's password without their current password?
```

> 🔴 This scenario is especially dangerous — a successful IDOR here isn't just data leakage, it's full account takeover.

---

### 3️⃣ Direct File System Resource Access

```
http://foo.bar/showImage?img=img00011
```

```
Test: change img= to a different file identifier
      (img00012, or a sequential/predictable pattern)
→ can you retrieve files belonging to other users?
```

> ⚠️ Often overlaps with **Path Traversal** (WSTG-ATHZ-01) — if the file parameter also accepts `../` sequences, you may combine both techniques for a bigger impact.

---

### 4️⃣ Direct Application Functionality Access

```
http://foo.bar/accessPage?menuitem=12
```

```
Test: log in as a restricted user (e.g. only menu items 1, 2, 3 allowed)
→ manually change menuitem= to values you shouldn't have (4, 5, 12...)
→ does restricted functionality become accessible?
```

---

## 🔎 Multi-Parameter IDOR

## Sometimes the object reference isn't a single obvious parameter — it might be **split across two or more fields** (e.g. `groupID` + `orderID` together determine the object). Test combinations, not just one field in isolation.

## 🛠️ Full Test Checklist

```bash
# 1. Set up 2 test accounts, each with distinct owned objects
#    (orders, messages, invoices, files, etc.)

# 2. Enumerate all parameters that look like object references
# id= invoice= orderID= userID= img= file= menuitem= doc=

# 3. Swap IDs between accounts — as User B, request User A's object
curl -H "Cookie: SessionID=USERB_SESSION" \
  "https://target.com/invoice?invoice=<USERA_INVOICE_ID>"

# 4. Try sequential/incremented IDs even without a known valid one
curl "https://target.com/showImage?img=img00001"
curl "https://target.com/showImage?img=img00002"
# (script this to iterate a range)

# 5. Test write/delete operations too, not just read
curl -X POST "https://target.com/deleteMessage" -d "msgID=<OTHER_USER_MSG_ID>"

# 6. Check multi-parameter object references
curl "https://target.com/viewOrder?groupID=grp001&orderID=0001"
# try mismatched combos: your groupID + someone else's orderID, etc.

# 7. Check for UUID/GUID-based IDs too — usually safer, but verify:
#    are they actually random, or derivable/leaked elsewhere (e.g. in
#    another API response, HTML source, or error message)?
```

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|IDOR allows changing another user's password (account takeover)|🔴 Critical|
|IDOR allows reading another user's PII/financial data (invoices, orders)|🔴 High-Critical|
|IDOR allows deleting/modifying another user's data|🔴 Critical|
|IDOR allows accessing another user's private files/images|🟠 High|
|IDOR grants access to restricted functionality (not user data specifically)|🟠 High|
|IDs are unguessable (UUID) but leak elsewhere, enabling targeted IDOR|🟡 Medium|
|Every object access properly validates ownership server-side|✅ Not vulnerable|

---

## ⚡ Quick Wins — Always Try First

```
- Increment/decrement any numeric ID in a request (id=100 → id=101)
- Swap object IDs between two test accounts you control
- Try changepassword?user=<other_username> while logged in as yourself
- Try file/image parameters with a different filename/ID
- Check write/delete endpoints, not just read/view ones
- Check if IDs are exposed elsewhere (API responses, HTML source) even
  if the main UI uses random-looking UUIDs
```

---

## 🔧 Remediation

- Always verify server-side that the **authenticated user actually owns/is authorized for** the specific object being requested — never rely on obscurity of the ID
- Use indirect references (e.g. per-session mapping tables) instead of exposing raw database IDs where feasible
- If using UUIDs/GUIDs instead of sequential IDs, that helps against guessing but is NOT a substitute for a real authorization check
- Apply this check consistently across read, write, AND delete operations — not just view pages

---

_Source: OWASP WSTG v4.2 — WSTG-ATHZ-04_