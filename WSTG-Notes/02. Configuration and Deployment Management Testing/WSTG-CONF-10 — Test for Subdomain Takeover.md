## 🎯 What This Test Is For

Companies point subdomains to external services. When they **stop using that service but forget to delete the DNS record** — attacker claims that service and takes control of the subdomain.

---

## 📖 Two Main Scenarios

### Scenario 1 — Abandoned External Service (Free)

```
BEFORE:
blog.victim.com ──CNAME──→ victim.github.io ──→ Company repo ✅

Company deletes repo but NOT the DNS record:
blog.victim.com ──CNAME──→ victim.github.io ──→ NOBODY ❌

Attacker adds blog.victim.com as custom domain in their GitHub Pages:
blog.victim.com ──CNAME──→ victim.github.io ──→ Attacker repo 👿
```

> Cost to attacker = $0. Just a free account on the service.

### Scenario 2 — Expired Domain ($10-15)

```
www.victim.com ──CNAME──→ victimotherdomain.com (expired)
Attacker buys victimotherdomain.com for $10
Now attacker controls www.victim.com
```

---

## 👿 What Attacker Can Do With Takeover

|Attack|Impact|
|---|---|
|**Phishing**|Fake login page on trusted URL — users never suspect|
|**Cookie Stealing**|Session cookies shared across subdomains sent to attacker|
|**Malware Hosting**|Trusted domain serves malicious downloads|
|**CSP Bypass**|Whitelisted subdomain runs attacker's scripts|
|**Email Spoofing**|Send emails from trusted domain — bypass spam filters|
|**NS Takeover**|Full DNS zone control — most severe, controls everything|

---

## 🔍 Common Services & Their Error Messages

|Service|Error = Vulnerable|
|---|---|
|GitHub Pages|"404 - File not found"|
|AWS S3|"NoSuchBucket"|
|Heroku|"No such app"|
|Shopify|"Sorry, this shop is currently unavailable"|
|Azure|"404 Web Site not found"|
|Fastly|"Fastly error: unknown domain"|

---

## 🛠️ How to Test

### Step 1 — Enumerate All Subdomains

```bash
subfinder -d victim.com -o subdomains.txt
amass enum -d victim.com
sublist3r -d victim.com
dnsrecon -d victim.com
```

### Step 2 — Check for Dead DNS Records

```bash
# Check CNAME records
dig CNAME subdomain.victim.com

# Check A records
dig A subdomain.victim.com
```

**Flag these responses:**

```
NXDOMAIN   ← domain doesn't exist = possible takeover
SERVFAIL   ← server failed = check nameserver
REFUSED    ← DNS refused = investigate
```

### Step 3 — Identify the Service

```bash
# Whois the IP to find service provider
whois $(dig +short subdomain.victim.com) | grep "OrgName"
# Result: GitHub, Inc. / Amazon / Microsoft etc.
```

### Step 4 — Visit the Subdomain

```bash
curl -L http://subdomain.victim.com
# Look for service-specific error messages
```

### Step 5 — Check Nameservers

```bash
dig ns victim.com +short
# Check if any nameserver domain is expired/available to buy
whois expiredns.com
```

---

## 🔄 Full Automated Flow

```bash
# 1. Find all subdomains
subfinder -d victim.com -o subdomains.txt

# 2. Check each for NXDOMAIN
cat subdomains.txt | while read sub; do
  result=$(dig $sub | grep "NXDOMAIN")
  if [ ! -z "$result" ]; then
    echo "POSSIBLE TAKEOVER: $sub"
  fi
done

# 3. Visit flagged subdomains manually
curl -L http://flagged-subdomain.victim.com
```

---

## 💡 How DNS Records Are Created & Deleted

**Created** — on DNS provider (Cloudflare, GoDaddy, Route53):

```
Type:  CNAME
Name:  blog
Value: victim.github.io
```

**Deleted** — company logs back into DNS provider and removes the record.

> If they forget to delete → vulnerability exists permanently until fixed.

---

## 💰 Bug Bounty Relevance

|Finding|Severity|
|---|---|
|Subdomain takeover on main subdomain|🔴 Critical-High|
|NS record takeover|🔴 Critical — full DNS control|
|Takeover on low-value subdomain|🟠 Medium-High|

> Subdomain takeover pays very well because of **trust factor** — users see legitimate company URL, never suspect anything. Large companies with many subdomains = high chance of finding this.

---

## ⚡ Quick Recon — Always Run on Any Target

```bash
subfinder -d target.com | while read sub; do
  dig $sub | grep -q "NXDOMAIN" && echo "CHECK: $sub"
done
```

---

_Source: OWASP WSTG v4.2 — Section 4.2.10_