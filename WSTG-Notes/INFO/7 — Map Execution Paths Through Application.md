# 🗺️ WSTG-INFO-07 — Map Execution Paths Through Application

> [!info] Summary You can't thoroughly test what you don't understand. Before testing begins, **map the app's structure and workflows** — untested paths are unknown risk.

## 🎯 Objective

- Map the target application
- Understand its principal workflows

---

## 🕶️ Black-Box Challenge

Testing every code path is:

- **Invisible** → tester can't see the code
- **Expensive** → paths grow exponentially with each decision branch

> [!tip] Fix Document discovered paths as you go, so coverage is visible and defensible.

---

## 🧭 Coverage Approaches

|Method|Focus|
|---|---|
|**Path Testing**|Every path incl. combinatorial + boundary value analysis|
|**Data Flow / Taint Analysis**|How user-supplied data moves & transforms|
|**Race Testing**|Concurrent instances manipulating shared data|

> [!note] Negotiate scope Agree the method + depth with the **application owner**. Or just ask them: _"which functions worry you most?"_

---

## 📋 Practical Workflow

1. **Spider** the app (manual or automated) → list all discovered links
2. **Identify decision points** → trace significant code paths
3. **Document in a spreadsheet**:
    - URLs
    - Prose description
    - Screenshots

---

## 🔍 Code Review (Gray/White-Box)

- Far easier to guarantee coverage
- Tester gets direct info from developers/owners
- **DAST tools** + web server agents can auto-track coverage

---

## 🕷️ Automatic Spidering

> [!example] Tool: [[Zed Attack Proxy (ZAP)]] Starts from **seed URLs** → auto-discovers new resources.
> 
> Options:
> 
> - Spider
> - AJAX Spider
> - OpenAPI Support

---

## 🧰 Related Tools

- #ZAP
- Spreadsheet software
- Diagramming software