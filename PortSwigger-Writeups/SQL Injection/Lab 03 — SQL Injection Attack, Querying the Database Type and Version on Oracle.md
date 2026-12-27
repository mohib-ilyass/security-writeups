# PortSwigger Lab: SQL Injection Attack, Querying the Database Type and Version on Oracle

| Field          | Details                                      |
| -------------- | -------------------------------------------- |
| **Category**   | SQL Injection                                |
| **Difficulty** | Practitioner                                 |
| **Tools**      | Burp Suite (Proxy, Repeater)                 |
| **Database**   | Oracle                                       |
| **Objective**  | Retrieve and display the database version    |

---

## Overview

The product category filter is vulnerable to UNION-based SQL injection. The application displays database query results directly on the page, potentially exposing database metadata such as the database type and version.

---

## Step 1: Intercept the Category Request

Use **Burp Proxy** to intercept the product category request and send it to **Repeater**.

> **Screenshot 1:** Intercepted request showing the `category` parameter

![](screenshots/Pasted%20image%2020261227163917.png)
>

---

## Step 2: Identify the Column Structure

The supplied lab solution establishes that the original query returns **two columns**, both compatible with text data.

| Column | Data Compatibility |
| ------ | ------------------ |
| 1      | Text               |
| 2      | Text               |

> **Screenshot 2:** Response confirming two text-compatible columns
>![](screenshots/Pasted%20image%2020261227164306.png)

> **Note:** Oracle's `dual` is a built-in, single-row table commonly used when selecting constant values or evaluating expressions without querying application data.

---

## Step 3: Retrieve the Database Version

The lab uses Oracle's `v$version` system view to retrieve database version information.

| Component   | Purpose                                          |
| ----------- | ------------------------------------------------ |
| `v$version` | System view containing version information       |
| `BANNER`    | Column containing the database version string    |
| `NULL`      | Placeholder for an unused column                 |

> **Screenshot 3:** Response displaying the Oracle database version
>![](screenshots/Pasted%20image%2020261227164616.png)

> **Screenshot 4:** Lab solved confirmation banner
>![](screenshots/Pasted%20image%2020261227164752.png)
>

---

## Key Takeaways

- UNION queries require matching column counts and compatible data types.
- Different database management systems use different syntax and system views.
- Database version disclosure reveals information about the underlying technology.

---

## Remediation

- Use parameterized queries to prevent SQL injection.
- Restrict unnecessary access to database system views.
- Apply the principle of least privilege to database accounts.

---

## References

- [PortSwigger: Querying the Database Type and Version on Oracle](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)
- [PortSwigger: SQL Injection Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
