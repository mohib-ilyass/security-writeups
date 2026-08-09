
# WSTG-INFO-06: Identify Application Entry Points 🔍

## 🎯 Goal

Before testing vulnerabilities, **map where user input enters the application**.

> Every input point = potential attack surface.

---

## 🧩 What Are Entry Points?

Entry points are places where the application accepts data:

- 🌐 URL Parameters (`GET`)
- 📝 Form Fields (`POST`)
- 🍪 Cookies
- 📌 HTTP Headers
- 🔗 API Endpoints
- 📂 File Uploads
- 👻 Hidden Parameters

---

## 🛠️ Discovering Entry Points

### 1. Intercept Application Traffic

Use:

- Burp Suite
- OWASP ZAP
- Fiddler

**Flow:**

```
Browser ---> Request ---> Server
Browser <--- Response <--- Server
```

Record:

- URL
- HTTP Method
- Parameters
- Cookies
- Headers
- Response behavior

---

## 📌 Analyze Requests

### GET Requests

Data is visible in the URL:

```
GET /profile?id=10
```

Parameter:

```
id=10
```

Test:

```
id=11
id='
id=<payload>
```

Possible vulnerabilities:

- IDOR
- SQL Injection
- XSS

---

### POST Requests

Data is sent in the request body:

```
POST /login
username=admin&password=test
```

Look for:

- Username
- Password
- Hidden fields
- Extra parameters

---

## 👻 Hidden Parameters

> Hidden does not mean secure.

Example:

```html
<input type="hidden" name="price" value="100">
```

Request:

```
price=100
```

Try changing:

```
price=1
```

Possible issues:

- Price manipulation
- Logic bypass
- Trusting client-side data

---

## 🍪 Cookies

Check:

```
Set-Cookie: SESSIONID=value
```

Look for insecure storage.

❌ **Bad:**

```
SESSIONID=base64(username:password)
```

✅ **Good:**

```
SESSIONID=random_long_token
```

---

## 🚨 Analyze Responses

### Redirects

Example:

```
HTTP/1.1 302 Found
Location: /admin
```

May reveal hidden resources.

### Server Errors

Example:

```
500 Internal Server Error
```

May leak:

- Database details
- File paths
- Application information

### Forbidden Responses

Example:

```
403 Forbidden
```

Means:

- Resource exists
- Access is restricted

Test authorization.

---

## 🎭 Custom Headers

Look for unusual headers:

```
Debug: true
X-User: admin
```

Never trust client-controlled headers.

---

## 📋 Attack Surface Mapping

Create a table:

|URL|Method|Parameters|Auth|
|---|---|---|---|
|/login|POST|user, pass|No|
|/profile|GET|id|Yes|
|/upload|POST|file|Yes|

---

## 🧪 Testing Mindset

For every input ask:

> "Can I modify this value?"

Examples:

```
user=100 → user=101
price=100 → price=1
role=user → role=admin
```

---

## 🕶️ Gray Box Testing

Tester has internal application knowledge.

Also check external inputs:

- SOAP messages
- SMTP
- SNMP
- Syslog
- APIs

---

## 🤖 Attack Surface Detector (ASD)

Automatically discovers:

- ✅ Endpoints
- ✅ Parameters
- ✅ Data types

Useful for finding hidden application paths.

---

## 🔥 Pentester Workflow

1. Explore the application
2. Capture requests/responses
3. Identify all inputs
4. Create attack surface map
5. Test every entry point

---

## ⭐ Golden Rule

> Never attack before knowing where the application accepts data.

**Entry points = Attack opportunities 🚪**