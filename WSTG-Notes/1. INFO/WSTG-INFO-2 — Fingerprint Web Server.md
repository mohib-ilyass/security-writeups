# 🖥️ WSTG-INFO-02 — Fingerprint Web Server

**Tags:** #WSTG #Recon #InformationGathering #Fingerprinting

---

## 🎯 What This Test Is For

Identify the **type and version** of the web server running on the target — so you can check for known CVEs and version-specific exploits against it.

---

## 🔧 3 Techniques to Fingerprint

---

### 1️⃣ Banner Grabbing

Send an HTTP request and read the **Server header** in the response.

```bash
# Using curl
curl -I https://target.com

# Using telnet
telnet target.com 80

# Using openssl (HTTPS)
openssl s_client -connect target.com:443
```

**What to look for in response:**

```
Server: Apache/2.4.41 (Unix)   ← version exposed directly
Server: nginx/1.17.3
Server: lighttpd/1.4.54
```

> ⚠️ Some servers obscure this — e.g. `Server: Website.com` — but you can still guess by **header field order**

---

### 2️⃣ Header Field Order (When Banner is Hidden)

Different servers have different default header orders:

|Server|Header Order|
|---|---|
|**Apache**|Date → Server → Last-Modified → ETag → Content-Length|
|**nginx**|Server → Date → Content-Type|

> Not 100% reliable but useful when Server header is obfuscated

---

### 3️⃣ Malformed Requests

Send a broken/invalid request and analyze the **error response** — each server has a unique default error page style.

```
GET / SANTACLAUS/1.1
```

|Server|Response Behaviour|
|---|---|
|**Apache**|400 Bad Request — HTML with Apache branding|
|**nginx**|404 Not Found — minimalist HTML with nginx version|
|**lighttpd**|400 Bad Request — XHTML formatted response|

> Even if headers are hidden, default error pages leak server identity

---

## 🤖 Automated Tools

|Tool|Type|Use|
|---|---|---|
|**Nmap**|CLI|`-sV` flag fingerprints services and versions|
|**Nikto**|CLI|Full web server scan including fingerprint|
|**Netcraft**|Online|Quick passive fingerprint lookup|
|**Burp Suite**|GUI|Check response headers manually|

**Nmap quick command:**

```bash
nmap -sV -p 80,443 target.com
```

---

## 🔁 How to Apply on a Target

1. Run `curl -I target.com` — check Server header
2. If hidden — check header field order
3. Send a malformed request — analyze error page style
4. Run `nmap -sV` for automated version detection
5. Check Netcraft for passive info
6. Google the version found — look for known CVEs

---

## 💡 Key Takeaway

> Exposed server version ≠ vulnerability by itself. But it tells you **exactly what exploits to look for**. An unpatched Apache 2.4.41 or nginx 1.17.3 can be pwned with known CVEs.

---

_Source: OWASP WSTG v4.2 — Section 4.1.2_