# 🕵️ WSTG-INFO-03: Webserver Metafiles for Information Leakage

> [!summary] Metadata files (robots.txt, sitemaps, META tags, security.txt, humans.txt) can leak **hidden paths**, **functionality**, and **OSINT-worthy info**. Great for early-stage recon.

## 🎯 Objectives

- Find hidden/obfuscated paths & functionality via metadata
- Extract info useful for mapping attack surface, tech stack, or social engineering

---

## 🤖 robots.txt

Controls what **spiders/crawlers** should avoid — found at web root.

```txt
User-agent: *
Disallow: /search
Allow: /search/about
```

- `User-agent` → which bot the rule applies to (`*` = all, `Googlebot`, `bingbot`, etc.)
- `Disallow` → paths bots _shouldn't_ crawl (but can still be visited manually 👀)

> [!warning] Not a security control! Some crawlers (esp. social networks) **ignore** `Disallow`. Never rely on it to restrict access.

**Fetch it:**

```bash
curl -O -Ss http://target.com/robots.txt && head -n5 robots.txt
```

**Bonus:** Google Webmaster Tools has an "Analyze robots.txt" feature.

---

## 🏷️ META Tags

Found in `<HEAD>` of HTML docs.

### Robots META tag

```html
<META NAME="ROBOTS" CONTENT="NOINDEX,NOFOLLOW">
```

- Default (if absent) = `INDEX,FOLLOW`
- Compare page-level tags against `robots.txt` rules for inconsistencies

### Misc META tags

Reveal tech stack, social preview data, app names, etc.

```html
<meta property="og:site_name" content="The White House" />
<meta name="twitter:site" content="@whitehouse" />
<meta name="application-name" content="The White House">
```

➡️ Useful for fingerprinting & OSINT.

---

## 🗺️ Sitemaps (`sitemap.xml`)

Lists pages/files for search engines — also a goldmine for testers mapping the app.

```bash
wget --no-verbose https://target.com/sitemap.xml && head -n8 sitemap.xml
```

Often nested — one sitemap can point to sub-sitemaps (e.g. `/gmail/sitemap.xml`, `/forms/sitemaps.xml`).

---

## 🔐 security.txt

Defines security policies & contact info. Standardized under `.well-known/`.

**Locations:**

- `https://example.com/security.txt`
- `https://example.com/.well-known/security.txt`

**Useful for:**

- 🎯 More paths to explore
- 🔍 OSINT
- 💰 Bug bounty info
- 🎭 Social engineering

```bash
wget --no-verbose https://target.com/.well-known/security.txt && cat security.txt
```

---

## 🧑‍🤝‍🧑 humans.txt

Lists people behind the site — sometimes reveals **career pages / internal paths**.

```bash
wget --no-verbose https://target.com/humans.txt && cat humans.txt
```

---

## 📁 Other `.well-known/` files

Many RFCs define standardized files under `.well-known/`. Worth building a wordlist for fuzzing.

---

## 🛠️ Tools

- Browser (View Source / DevTools)
- `curl` / `wget`
- Burp Suite
- ZAP

---

## ✅ Quick Recon Checklist

- [ ] `/robots.txt`
- [ ] `/sitemap.xml`
- [ ] `/.well-known/security.txt`
- [ ] `/security.txt`
- [ ] `/humans.txt`
- [ ] View-source META tags
- [ ] Diff robots.txt rules vs actual page META tags