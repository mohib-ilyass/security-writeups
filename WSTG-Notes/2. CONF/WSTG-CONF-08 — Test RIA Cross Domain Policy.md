## 🎯 What This Test Is For

Servers use special XML policy files to allow cross-domain requests from plugins like Flash and Silverlight. If these files are **too permissive**, attackers can steal data or bypass CSRF protections.

> 💡 Note: Flash and Silverlight are dead — but these files still sit forgotten on many servers and can still be abused.

---

## 📄 The Two Policy Files

|File|Used By|Location|
|---|---|---|
|`crossdomain.xml`|Adobe Flash, Java, Adobe Reader|Domain root|
|`clientaccesspolicy.xml`|Microsoft Silverlight|Domain root|

---

## 🔥 The Problem — Overly Permissive Policies

**Bad — allows everyone:**

```xml
<cross-domain-policy>
  <allow-access-from domain="*" secure="false"/>
  <allow-http-request-headers-from domain="*" headers="*" secure="false"/>
</cross-domain-policy>
```

**Good — restricts to specific domain:**

```xml
<cross-domain-policy>
  <allow-access-from domain="trusted-partner.com"/>
</cross-domain-policy>
```

> 🚨 Any `*` wildcard = danger. Examine closely.

---

## 🕵️ How to Test

```bash
# Check policy files at root
curl https://target.com/crossdomain.xml
curl https://target.com/clientaccesspolicy.xml

# Check in subdirectories too
curl https://target.com/api/crossdomain.xml
curl https://target.com/app/crossdomain.xml
curl https://target.com/flash/crossdomain.xml
```

**What to flag in the file:**

|Flag|Risk|
|---|---|
|`domain="*"`|Any domain can access — dangerous|
|`secure="false"`|Allows HTTP not just HTTPS|
|`headers="*"`|All headers allowed from any domain|
|Any wildcard `*`|Examine and report|

---

## 💡 crossdomain.xml vs CORS

|crossdomain.xml|CORS|
|---|---|---|
|**Era**|Old — Flash/Silverlight (2000s)|Modern browsers|
|**Who reads it**|The plugin itself|The browser natively|
|**Where configured**|XML file on server|HTTP response headers|
|**Still relevant?**|Rarely — legacy only|Yes — every modern app|

> Full CORS testing covered in **WSTG-CLIENT-07** — PortSwigger CORS labs saved for that section.

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|`domain="*"` with sensitive data accessible|🟠 Medium-High|
|Policy file allows CSRF bypass|🟠 Medium-High|
|Overly permissive headers from any domain|🟠 Medium|
|Policy file found but restricted properly|🟢 Info only|

---

## ⚡ Quick Check — Always Try

```bash
curl https://target.com/crossdomain.xml
curl https://target.com/clientaccesspolicy.xml
```

> Two quick requests. If either exists and has `*` → report it.

---

_Source: OWASP WSTG v4.2 — Section 4.2.8_