## 🎯 What This Test Is For

Companies store files on cloud storage — Amazon S3, Google Cloud, Azure Blob. These are **private by default** but developers accidentally misconfigure them as public — exposing sensitive files or allowing unauthorized uploads.

> 🔥 Misconfigured S3 buckets have caused some of the biggest data breaches in history — millions of records exposed just from knowing the bucket URL.

---

## 🌐 Cloud Storage URL Patterns

**Amazon S3:**

```
https://bucketname.s3.amazonaws.com
https://s3.amazonaws.com/bucketname
https://bucketname.s3.region.amazonaws.com
```

**Google Cloud Storage:**

```
https://storage.googleapis.com/bucketname
```

**Azure Blob:**

```
https://account.blob.core.windows.net/container
```

---

## 🔍 How to Find Bucket URLs

```bash
# In page source
curl https://target.com | grep -i "s3.amazonaws\|googleapis\|blob.core"

# In JavaScript files
curl https://target.com/app.js | grep -i "s3\|bucket\|storage"

# Google dorks
site:s3.amazonaws.com "target"
site:blob.core.windows.net "target"

# In Burp Suite — search all responses for "s3.amazonaws"
```

---

## 🛠️ How to Test

### Test 1 — Read Without Authentication

```bash
curl -X GET https://bucketname.s3.amazonaws.com/
curl -X GET https://bucketname.s3.amazonaws.com/sensitive-file.pdf
```

> Returns file content → public read access = 🟠 High finding

### Test 2 — Upload Without Authentication

```bash
curl -X PUT https://bucketname.s3.amazonaws.com/test.txt \
  -d "test content"
```

> Returns 200 → public write access = 🔴 Critical finding

### Test 3 — List All Files in Bucket

```bash
curl -X GET https://bucketname.s3.amazonaws.com/
```

> Returns XML list of all files → bucket listing enabled = 🟠 High finding

### Test 4 — Delete Files

```bash
curl -X DELETE https://bucketname.s3.amazonaws.com/file.txt
```

> Returns 200 → public delete access = 🔴 Critical finding

---

## 🔎 What to Look For in Responses

**Bucket listing enabled — XML response:**

```xml
<ListBucketResult>
  <Contents>
    <Key>user-data.csv</Key>
    <Key>config/database.yml</Key>
    <Key>backups/dump.sql</Key>
  </Contents>
</ListBucketResult>
```

**Access Denied — bucket exists but private:**

```xml
<Error>
  <Code>AccessDenied</Code>
</Error>
```

**Bucket doesn't exist:**

```xml
<Error>
  <Code>NoSuchBucket</Code>
</Error>
```

> NoSuchBucket on a subdomain → possible subdomain takeover (CONF-10) 👀

---

## 💡 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Public write access — anyone can upload|🔴 Critical|
|Public delete access|🔴 Critical|
|Sensitive data readable without auth|🔴 Critical|
|Bucket listing enabled — all files visible|🟠 High|
|Non-sensitive files publicly readable|🟡 Low-Medium|

---

## ⚡ Quick Check — Always Run on Any Target

```bash
# Extract all S3 bucket URLs from target
curl -s https://target.com | grep -oE '[a-zA-Z0-9-]+\.s3\.amazonaws\.com'

# Test each one
curl -X GET https://found-bucket.s3.amazonaws.com/
```

---

## 🔗 Connection to Subdomain Takeover

If bucket returns `NoSuchBucket` error AND a subdomain points to it → possible **subdomain takeover** via S3. Register the bucket name and claim the subdomain. See CONF-10 notes.

---

_Source: OWASP WSTG v4.2 — Section 4.2.11_