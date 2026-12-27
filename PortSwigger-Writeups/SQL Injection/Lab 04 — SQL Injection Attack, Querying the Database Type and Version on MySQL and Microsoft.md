
# PortSwigger Lab: SQL Injection Attack, Querying the Database Type and Version on MySQL and Microsoft

| Field          | Details                                   |
| -------------- | ----------------------------------------- |
| **Category**   | SQL Injection                             |
| **Difficulty** | Practitioner                              |
| **Tools**      | Burp Suite (Proxy, Repeater)              |
| **Database**   | MySQL / Microsoft SQL Server              |
| **Objective**  | Retrieve the database version string      |

---

## Overview

The product category filter is vulnerable to UNION-based SQL injection. Both MySQL and Microsoft SQL Server support `@@version` for retrieving database version information.

---

## Step 1: Intercept the Category Request

Intercept the product category request using **Burp Proxy** and send it to **Repeater**.

> **Screenshot 1:** Original request showing the `category` parameter
> 
>![](screenshots/Pasted%20image%2020261227165221.png)
>

---

## Step 2: Verify the Column Structure

The following payload from the lab solution verifies that the query returns two text-compatible columns.

```text
'+UNION+SELECT+'abc','def'#
```

> **Screenshot 2:** Response displaying `abc` and `def`
>![](screenshots/Pasted%20image%2020261227165311.png)
>

---

## Step 3: Retrieve the Database Version

The supplied solution uses the following payload to display the database version.

```text
'+UNION+SELECT+@@version,+NULL#
```

You can directly put the payload on the URL instead of using burpsuite like this:

![](../../../screenshots/Pasted%20image%2020261227165554.png)

> **Screenshot 3:** Response displaying the database version
>![](screenshots/Pasted%20image%2020261227165831.png)

**Screenshot 4:** Lab Solved Banner

![](screenshots/Pasted%20image%2020261227165921.png)

---

## Key Takeaways

| Feature              | Oracle (Previous Lab) | MySQL / Microsoft SQL Server |
| -------------------- | --------------------- | ---------------------------- |
| Version information  | `v$version`           | `@@version`                  |
| Selecting constants  | `FROM dual`           | No `FROM` required           |

> **Note:** The `#` comment syntax used in this lab is specific to MySQL. Microsoft SQL Server does not support it as a comment delimiter.

---

## Remediation

- Use parameterized queries to prevent SQL injection.
- Apply least privilege to database accounts.

---

## References

- [PortSwigger: Querying Database Version on MySQL and Microsoft](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft)
- [PortSwigger: SQL Injection Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
