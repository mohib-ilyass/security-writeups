# 🔎 WSTG-INFO-04: Enumerate Applications on Webserver

> [!summary] One IP ≠ one web app. Virtual hosting, non-standard ports, and non-obvious URLs mean multiple hidden applications can live behind a single target. This test is about **finding all of them**, not just the obvious one.

## 🎯 Objective

Enumerate every application in scope that exists on a web server — including the ones nobody advertised.

---

## ⚠️ Why This Matters

- IP-to-webserver is no longer 1:1 (virtual hosting is everywhere)
- Scope given as IPs only ≠ full picture — could hide many unrelated apps
- Even name-based target lists may be **incomplete** (common in large orgs)
- Apps can live at unadvertised URLs — by mistake _or_ on purpose (hidden admin panels 👀)

---

## 🧩 3 Factors That Multiply "Hidden" Apps

### 1️⃣ Non-Standard Base URLs

App doesn't have to live at `/`:

```
http://example.com/url1
http://example.com/url2
http://example.com/url3
```

`example.com/` itself may show nothing meaningful — apps are just... not linked anywhere.

**How to find them:**

- 🗂️ Directory browsing misconfig → jackpot
- 🔍 Search engines: `site:www.example.com`
- 🧠 Dictionary/guessing common paths (`/webmail`, `/admin`, `/tomcat`)
- 🛠️ Vulnerability scanners

### 2️⃣ Non-Standard Ports

Apps aren't limited to 80/443:

```
http://www.example.com:20000/
```

**How to find them — full port scan:**

```bash
nmap -Pn -sT -sV -p0-65535 192.168.1.100
```

**Example findings from a scan:**

|Port|Service|Note|
|---|---|---|
|80|Apache httpd|standard|
|443|SSL|confirm via browser|
|901|Samba SWAT|web admin interface|
|1241|SSL-wrapped|Nessus daemon|
|8080|Apache Tomcat|admin risk|
|8000|http-alt?|needs manual confirm|

**Confirm unknown ports manually:**

```bash
telnet 192.168.1.100 8000
GET / HTTP/1.0
```

> Look for `Server:` header & HTML response to confirm it's HTTP.

> [!tip] Nessus can auto-identify HTTP(S) on arbitrary ports + test for known vulns & SSL config — better coverage than raw nmap for this step.

### 3️⃣ Virtual Hosts

One IP → many DNS names (`Host` header decides which content is served).

```
192.168.1.100 → www.example.com, helpdesk.example.com, webmail.example.com
```

You won't know they exist unless you dig.

**Techniques to uncover virtual hosts:**

#### 🔁 DNS Zone Transfer (mostly dead, still worth trying)

```bash
host -t ns www.owasp.org        # find name servers
host -l www.owasp.org ns1.secure.net   # attempt zone transfer
```

> Usually `REFUSED` on modern DNS servers — but free info if it works.

#### 🔄 DNS Inverse (PTR) Queries

Query IP → get back symbolic name. Not guaranteed to exist.

#### 🌐 Web-based DNS Search

- Netcraft "Search DNS" — search by domain, cross-check results

#### 🔃 Reverse-IP Services

Query a _web app_ instead of a nameserver. Use **multiple sources** — results are partial & inconsistent.

- Domain Tools Reverse IP
- Bing: `ip:x.x.x.x`
- `http://whois.webhosting.info/x.x.x.x`
- DNSstuff / Net Square

#### 🔍 Googling

Chain discoveries — new domain found? Google it for more related names/apps.

> e.g. owasp.org → discovers `webgoat.org`, `webscarab.com`, `webscarab.net`

---

## 🛠️ Tools

- `nslookup`, `dig`, `host`
- Search engines (Google, Bing)
- Reverse-IP / DNS search services
- Nmap
- Nessus
- Nikto

---

## ✅ Quick Recon Checklist

- [ ] Full port scan (`-p0-65535 -sV`) on all target IPs
- [ ] Confirm unknown ports manually (telnet/curl)
- [ ] Zone transfer attempt on discovered name servers
- [ ] Reverse-IP lookup (multiple services)
- [ ] PTR / inverse DNS query
- [ ] `site:` search on all known domains
- [ ] Dictionary-guess common non-obvious paths (`/admin`, `/webmail`, `/manager`)
- [ ] Pivot: Google newly found domains for more leads