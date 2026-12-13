# Markdown Studio & Importer for Confluence — Official Documentation, Zero-Egress Privacy Policy & 24h Support SLA

**Publisher:** Intelliacore Labs · **Platform:** Native Atlassian Forge (`Runs on Atlassian` · Zero OAuth Scopes · Zero Data Egress)

---

## 1. Documentation & Quickstart

Insert **Markdown Studio & Importer** on any Confluence Cloud page by typing `/markdown`.

- **Live Split-View GFM Studio:** Write GitHub-Flavored Markdown (tables, task-list checkboxes, strikethrough, autolinks) on the left and preview Confluence-native typography in real time on the right.
- **1-Click `.md` Drag-and-Drop Importer & Clean Exporter:** Drop any `.md`, `.markdown`, or `.txt` file onto the studio (or click **Import .md**) to normalize UTF-8/CRLF line endings and automatically extract YAML frontmatter titles. Export back to clean `.md` or standalone `.html` in 1 click.
- **Collapsible Unified Syntax-Highlighted Code Blocks:** Add `collapsible` or `collapsed` and `title="path/file.ts"` to any fenced code block for interactive folding, unified multi-language token highlighting, line counts, and 1-click **Copy**.
- **GitHub Alerts, Auto `[TOC]`, KaTeX Math & Inline Mermaid SVG:** Native client-side rendering for `> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`, standalone `[TOC]` tables of contents, KaTeX equations (`$...$` and `$$...$$`), and fenced ` ```mermaid ` vector diagrams.
- **Smooth Frame Resize, Dark Mode & Confluence Expand Stability:** Drag the bottom resize handle (`240px–1600px`), adapt automatically to Confluence Light & Dark themes, and render without flicker inside Confluence **Expand** blocks.

---

## 2. Privacy Policy & Zero-Egress Security Architecture

**Effective Date:** December 13, 2026 · **Organization:** Intelliacore Labs

| Security & Privacy Control | Verified Technical Posture |
| :--- | :--- |
| **Data Storage & Residency** | **100% Inside Confluence Cloud.** Markdown content and display settings are stored exclusively inside Confluence's native macro configuration payload (`view.submit({ config })`), inheriting your organization's Confluence Data Residency, permissions, and page version history automatically. |
| **External Network Egress** | **Strict Zero (`0 bytes`).** No external servers, no third-party APIs, no analytics beacons, and no external CDN scripts or fonts. |
| **Atlassian OAuth Scopes** | **None (`0 scopes`).** The app declares zero Confluence REST API scopes in `manifest.yml`. |
| **XSS & Tracking-Pixel Protection** | **DOMPurify Allowlist + External Image Shield.** All HTML is sanitized against a strict allowlist; external `https://` image URLs render as shielded link cards so third-party tracking pixels cannot fire automatically. |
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
