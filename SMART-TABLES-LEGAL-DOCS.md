# Smart CSV & Formula Tables for Confluence — Official Documentation, Zero-Egress Privacy Policy & 24h Support SLA

**Publisher:** Intelliacore Labs · **Platform:** Native Atlassian Forge (`Runs on Atlassian` · Pure `permissions: {}` · Zero OAuth Scopes · Zero Data Egress · Zero `eval()`)

---

## 1. Documentation & Quickstart

Insert **Smart CSV & Formula Table** on any Confluence Cloud page by typing `/smart` or `/csv`.

- **1-Click Automatic Total Row & Safe Deterministic Formulas:** Click **Σ Total Row** to compute per-column `SUM`, `AVG`, `MIN`, `MAX`, or `COUNT` automatically, or enter spreadsheet formulas (`=B2-C2`, `=SUM(B2:B10)`, `=AVG(...)`, `=ROUND(...)`, `=IF(C2>B2, "Over Budget", "On Track")`) with `EUR (€)`, `USD ($)`, `GBP (£)`, and `%` formatting.Row `1` is the column header row; Row `2` is the first data row (`A2`, `B2`, etc.).
- **1-Click CSV / TSV Import & Excel / Google Sheets Paste:** Drop `.csv` or `.tsv` files onto the studio or click **Paste Excel / Sheets** to auto-detect comma (`,`), European semicolon (`;`), and Tab (`\t`) separators and normalize European decimal numbers. Export back to formula-injection-safe `.csv` or `.json` anytime.
- **5 Ready-to-Use Enterprise Starter Templates:** *Project Budget & Variance*, *RAID Risk Register*, *SaaS Vendor Scorecard*, *Monthly Team KPIs*, and *B2B Pricing Matrix*.
- **Multi-Column Filters, Sorting, Status Badges & Multi-Link Cells:** Filter any column in real time (updating the Total Row dynamically), click headers to sort, render conditional Green/Amber/Red status pills, and include **multiple clickable `https://` links inside a single cell** (`[ADR](https://...) · [Jira](https://...)`).
- **Impeccable Confluence Dark Mode & Expand-Block Stability:** High-contrast Dark Mode grid borders, smooth drag-to-resize frame (`260px–1200px`), and native Confluence macro storage so tables never disappear.

---

## 2. Privacy Policy & Zero-Egress Security Architecture

**Effective Date:** December 13, 2026 · **Organization:** Intelliacore Labs

| Security & Privacy Control | Verified Technical Posture |
| :--- | :--- |
| **Manifest Permissions** | **Pure Empty `permissions: {}`.** Zero Confluence REST API scopes, zero external egress domains, zero `unsafe-inline`, and zero `unsafe-eval` directives. |
| **Data Storage & Residency** | **100% Inside Confluence Cloud.** Table cells, formulas, and column formats are stored exclusively inside Confluence's native macro configuration payload (`view.submit({ config })`), inheriting your organization's Confluence Data Residency, backups, and permissions automatically. |
| **External Network Egress** | **Strict Zero (`0 bytes`).** No external servers, no third-party APIs, no analytics beacons, and no external CDNs. |
| **Formula & Link Security** | **Deterministic No-`eval()` AST + Protocol Allowlist.** Formulas execute in a custom recursive-descent AST parser that blocks DDE/command payloads (`#BLOCKED!`) and escapes OWASP CSV injection prefixes on export. Cell links allow strictly `https://` and `mailto:`. |
| **Personal Data (PII)** | **None collected, logged, or processed** by Intelliacore Labs. |

Security contact: `hamza.qaissi@gmail.com`

---

## 3. Enterprise Support & 24-Hour SLA

- **Public Issue Tracker:** https://github.com/HamzaQai/mermaid-svg-studio-docs/issues
- **Support Email:** `hamza.qaissi@gmail.com`
- **Business Hours:** Monday – Friday, 09:00 – 18:00 CET (Europe/Paris)
- **First Response Target:** Within **24 business hours** (within **8 business hours** for critical severity incidents).

---

## 4. End-User License Agreement (EULA)

Licensed under the **Atlassian Marketplace Standard EULA (Bonterms Cloud Terms)**. Free tier (`<= 10` Confluence users), 30-day evaluations, and annual/monthly subscriptions are billed and managed directly via Atlassian Marketplace.
