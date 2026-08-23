# 📄 WSTG-INFO-05: Review Webpage Content for Information Leakage

> [!summary] Devs leave things behind — comments, hardcoded secrets in JS, debug files. This test is about reading between the lines of what's _actually shipped_ to production.

## 🎯 Objectives

- Review HTML comments/metadata for leaks
- Gather & review JS files for hardcoded secrets
- Check for exposed source map / debug files

---

## 💬 HTML Comments & Metadata

Devs forget `<!-- -->` comments get shipped to prod too.

**Look for:**

```html
<!-- Query: SELECT id, name FROM app.users WHERE active='1' -->
<!-- Use the DB administrator password for testing: f@keP@a$$w0rD -->
```

> [!danger] Yes — real creds/SQL/debug notes really do get left in production HTML. Always worth a grep.

**Other useful bits in `<head>`:**

| Tag                                   | Reveals                                                       |
| ------------------------------------- | ------------------------------------------------------------- |
| `<!DOCTYPE ...>`                      | HTML version / DTD in use                                     |
| `<META name="Author">`                | Dev/org profiling                                             |
| `<META http-equiv="Refresh">`         | Redirect target (non-WCAG, but info leak)                     |
| `<META name="keywords">`              | SEO terms → app context                                       |
| `<META name="robots" content="none">` | Page-level crawl control (overrides robots.txt for that page) |

---

## 🧬 JavaScript Code Review

Modern front-ends (React/Angular/Vue) often **hardcode secrets** client-side. Anyone can read it — it's just sitting in the browser.

**Where to look:**

- Inline `<script>...</script>` blocks
- External `.js` files (referenced via `src=` attribute)

**Common leaks:**

```js
const myS3Credentials = {
  accessKeyId: config('AWSS3AccessKeyID'),
  secretAcccessKey: config('AWSS3SecretAccessKey'),
};
```

```js
var conString = "tcp://postgres:1234@localhost/postgres";
```

```json
{"GOOGLE_MAP_API_KEY":"AIzaSy...", "RECAPTCHA_KEY":"6Lc..."}
```

```json
{"BASE_BACKOFFICE_API":"https://10.10.10.2/api", "ADMIN_PAGE":"/hidden_administrator"}
```

**What to hunt for:**

- 🔑 API keys
- 🌐 Internal IPs
- 🚪 Hidden/admin routes
- 🔐 Credentials / connection strings

> [!tip] Found an API key? Check if it's **restricted** (by IP, HTTP referrer, or specific API/SDK). An unrestricted key (e.g. Google Maps) can be abused by attackers to run up the victim's bill or hit other APIs.

---

## 🗺️ Source Map Files (`.map`)

Source maps link **minified** production code back to **original, readable** source — meant for debugging, but often left exposed.

**How to find them:**

- Auto-loaded when DevTools is open
- Manually: append `.map` to any JS file
    
    ```
    /static/js/main.chunk.js  →  /static/js/main.chunk.js.map
    ```
    

**Why it's bad if exposed:**

```json
{
  "sources": [
    "/home/sysadmin/cashsystem/src/actions/reportAction.js",
    "/home/sysadmin/cashsystem/src/actions/cashoutAction.js",
    "/home/sysadmin/cashsystem/src/actions/userAction.js"
  ]
}
```

➡️ Full de-minified source = **way easier** for attackers to find vulns, understand app logic, and map out functionality.

---

## 🛠️ Tools

- Wget / curl
- Browser "View Source" / DevTools
- Burp Suite
- Waybackurls
- Google Maps API Scanner
- KeyHacks (reference for validating leaked keys)
- 👀 Eyeballs (seriously — manual review matters)

---

## ✅ Quick Recon Checklist

- [ ] Grep HTML source for `<!--` comments
- [ ] Check DOCTYPE / DTD info
- [ ] Review META tags (`Author`, `Refresh`, `keywords`, `robots`)
- [ ] Pull all `<script>` blocks + external `.js` files
- [ ] Search JS for keys, IPs, routes, credentials
- [ ] Validate any found API keys' restrictions (KeyHacks)
- [ ] Try `.map` extension on every JS/CSS file
- [ ] Review exposed source maps for internal paths/logic