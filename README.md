# LiteForge — Zero-Dependency WASM SQLite Studio for VS Code

![LiteForge Banner](store-assets/banner.png)

**Pure WebAssembly (`sql.js`). Zero Native Binaries. Remote-SSH & SQLite 3.41+ Safe.**

LiteForge (`v1.1.0`) lets you browse, query, import CSV/JSON into tables, edit with transactional SQL diff previews, inspect Foreign-Key ERDs, and diff `.sqlite` / `.db` files locally inside VS Code.

- **Storefront & Docs:** https://imgolamrabbani.github.io/liteforge/
- **Release `v1.1.0` (`.vsix`):** https://github.com/imgolamrabbani/liteforge/releases/tag/v1.1.0
- **Engineering Deep-Dive (Dev.to):** https://dev.to/imgolamrabbani/why-vscode-sqlite-breaks-on-sqlite-341-remote-ssh-and-how-we-built-a-zero-binary-wasm-sqlite-49df

---

## 1-Command Install (`v1.1.0`)

```bash
curl -LO https://github.com/imgolamrabbani/liteforge/releases/download/v1.1.0/liteforge-1.1.0.vsix && code --install-extension liteforge-1.1.0.vsix
```

---

## Screenshots

![LiteForge Paginated Grid & SQL Query Runner](store-assets/screenshot-1-grid.png)
![LiteForge Foreign-Key ERD & Transactional Inline Editor](store-assets/screenshot-2-erd-edit.png)
![LiteForge 2-File Schema Diff & Full .sql Dump](store-assets/screenshot-3-diff-dump.png)

---

## Free vs. Pro

| Capability | Free ($0 Forever) | Pro ([Early Bird $19](https://buy.polar.sh/polar_cl_evSGX7ncQzq8ajjg2Jecr1Mwm8IHGVYwW7mNC3QEvGc) / [$5/mo](https://buy.polar.sh/polar_cl_ha0WLRlS412XLUtGag6MWwNYD6sLSgVncLqmM2CnVAo)) |
|---|---|---|
| Pure WASM SQLite Custom Editor (`.db`, `.sqlite`, `.sqlite3`) | Full | Full |
| Paginated Data Grid, SQL Runner & Single-Table CSV/JSON Export | Full | Full |
| CSV / JSON → SQLite Table Importer with Auto Type Inference (`v1.1.0`) | Full | Full |
| Transactional Inline Cell/Row Editor + SQL Diff Preview | — | Included |
| Visual Schema & Foreign-Key ERD Inspector | — | Included |
| 2-File Schema Diff & Migration SQL + Full `.sql` Dump | — | Included |

- **Get Pro ($19 Early Bird One-Time):** https://buy.polar.sh/polar_cl_evSGX7ncQzq8ajjg2Jecr1Mwm8IHGVYwW7mNC3QEvGc
- **Get Pro ($5/mo):** https://buy.polar.sh/polar_cl_ha0WLRlS412XLUtGag6MWwNYD6sLSgVncLqmM2CnVAo

---

Part of the [Zero-Dollar Micro-Product Studio](https://imgolamrabbani.github.io/) — local-first, zero-telemetry developer tools.
