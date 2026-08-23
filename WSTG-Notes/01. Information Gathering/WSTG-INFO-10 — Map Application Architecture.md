# 🏗️ WSTG-INFO-10 — Map Application Architecture

> [!info] Summary Big infrastructures = many interconnected servers. **One weak link can compromise everything.** Before deep testing, map out _what components exist_ and _how they connect_.

## 🎯 Objective

Build a map of the application architecture based on research/recon.

---

## 🧱 Why It Matters

- Small app → maybe just 1 server (e.g. PHP + auth on same box)
- Big app (e.g. online bank) → many servers:
    - Reverse proxy
    - Front-end web server
    - App server
    - Database / LDAP server
- Servers often sit in **separate network zones** with firewalls → so breaking one doesn't break all

> [!tip] Best case Devs just hand you architecture docs. 📄 Easy mode.

> [!warning] Worst case — Blind Pentest No docs given → start assuming "1 simple server" and **build the map piece by piece** from test results.

---

## 🔍 How to Detect Each Component

### 🧯 Firewall

Ask: _"Is a firewall protecting the web server?"_

- No response / ICMP unreachable → filtered (firewall present)
- RST packets on closed ports → directly exposed
- Deeper checks: stateful vs. ACL-based? Bypassable? Full WAF?

### 🔁 Reverse Proxy

- Check **server banners**
- Compare actual vs expected error responses
    - e.g. scanner-triggered requests return a _different_ error than normal 404 → proxy/WAF filtering
- Check supported HTTP methods (e.g. `TRACE`) — blocked ones hint at something in front
- Some tools self-identify (e.g. mod_security error pages 👀)

### ⚡ Proxy-Cache

- Check `Server` header
- **Timing test**: first request slower, cached repeats faster → caching proxy present

### ⚖️ Load Balancer

- Send multiple requests, compare responses
    - Different `Date` headers (unsynced clocks) → multiple backend servers
- Watch for LB-injected cookies (e.g. `BIGipServer` from F5 BIG-IP)

### 🖥️ Application Server

- Response headers vary per resource
- Look for framework-specific cookies (e.g. `JSESSIONID` → J2EE)
- Auto URL-rewriting for session tracking = telltale sign

### 🗄️ Backend (DB / LDAP / RADIUS)

Hardest to detect directly — usually hidden behind the app.

- Dynamic content generated "on the fly" → likely DB-backed
- Numeric IDs in URLs (`?id=123`) → hints at DB records
- Real confirmation often only comes from **bugs**: poor error handling or SQLi

---

## 🧠 Memory Hook

> **"F.R.A.P.L."** — Firewall → Reverse proxy → App server → Proxy-cache → Load balancer → then dig for the hidden Layer (DB/LDAP) 🕵️

---

