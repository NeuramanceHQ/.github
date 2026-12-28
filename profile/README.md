# Neuramance

Deterministic compliance oracles, financial & market data APIs, freestanding 0-import Wasm64 policy kernels (`idris-llvm`), zero-dependency CI gates, and pay-per-event Apify Store APIs backed by live public government and direct-source feeds.

## Apify Store Pay-Per-Event APIs

- **[Fast RAG Web-to-Markdown, Sitemap, GEO/AEO & WCAG Auditor API](https://apify.com/neuramance/us-gov-contracts-grants-mcp)** — Zero-browser URL-to-Markdown, sitemap crawl, GEO/AEO citation signals & WCAG 2.2 checks (`$0.0005/page`).
- **[YouTube Transcript, Search & Channel Scraper API](https://apify.com/neuramance/prediction-markets-live-mcp)** — Zero-browser YouTube transcripts, native chapters, search, channel & playlist metadata (`$0.0008/video`).
- **[Contact Details Scraper, Bulk Email Verifier & Tech-Stack API](https://apify.com/neuramance/domain-rdap-dns-whois-mcp)** — Zero-browser email/phone/social extraction, MX/SPF/DMARC verification, RDAP & tech-stack detection.
- **[Career-Site Direct ATS Jobs API (5 ATS Boards, $1/1k)](https://apify.com/neuramance/us-county-property-tax-assessor-api)** — Direct career-site job postings across 114+ Greenhouse, Lever, Ashby, SmartRecruiters & Workable boards (`$0.001/job`).
- **[Shopify & WooCommerce Catalog, Pricing & Store Lead Scraper](https://apify.com/neuramance/filingpulse-sec-finra)** — Zero-browser storefront catalog, variant pricing, inventory & contact lead extraction (`$0.50/1k` products).

## Zero-Dependency GitHub Actions (Node 24 + 0-Import Wasm64)

- **[NeuramanceHQ/openapi-security-ci-gate](https://github.com/NeuramanceHQ/openapi-security-ci-gate)** (`v1`) — Zero-dep OpenAPI 3.x & Swagger 2.0 OWASP API security linter + SARIF 2.1.0 CI gate backed by a freestanding 0-import `idris-llvm` Wasm64 kernel.
- **[NeuramanceHQ/mcp-agent-security-audit](https://github.com/NeuramanceHQ/mcp-agent-security-audit)** — Audits MCP manifests & agent instruction files (`mcp.json`, `AGENTS.md`, `CLAUDE.md`, `SKILL.md`) for tool poisoning, hidden Unicode, secret leaks, unsafe commands & schema token bloat (SARIF 2.1.0).
- **[NeuramanceHQ/sbom-cve-policy-action](https://github.com/NeuramanceHQ/sbom-cve-policy-action)** — CycloneDX/SPDX SBOM, OSV CVE & SPDX license CI policy gate powered by a formally verified Wasm64 kernel (SARIF 2.1.0).
- **[NeuramanceHQ/ada-wcag-pdf-ci-gate](https://github.com/NeuramanceHQ/ada-wcag-pdf-ci-gate)** — ADA Title II PDF/UA (ISO 14289-1) & WCAG 2.2 CI accessibility gate powered by a formally verified Wasm64 kernel (SARIF 2.1.0).
- **[NeuramanceHQ/accesstag-ada-pdf-action](https://github.com/NeuramanceHQ/accesstag-ada-pdf-action)** — GitHub Marketplace Action for automated ADA Title II PDF accessibility scanning ([Marketplace](https://github.com/marketplace/actions/accesstag-ada-title-ii-pdf-ua-scanner)).

## Zero-Login VS Code / OpenVSX Extensions (`.vsix` Releases)

- **[NeuramanceHQ/vscode-local-api-mcp](https://github.com/NeuramanceHQ/vscode-local-api-mcp)** — Zero-login local-first `.http`/`.rest` API & Streamable-HTTP MCP client with Thunder Client / Postman v2.1 import and redacted SHA-256 receipts.
- **[NeuramanceHQ/vscode-openapi-mcp-guard](https://github.com/NeuramanceHQ/vscode-openapi-mcp-guard)** — Zero-login local OpenAPI 3.x/Swagger 2.0 & MCP security guard with 0-import `idris-llvm` Wasm64 formal verdict kernel, SARIF 2.1.0 export, and live endpoint preview.
- **[NeuramanceHQ/vscode-mermaid-studio](https://github.com/NeuramanceHQ/vscode-mermaid-studio)** — Zero-dependency offline Mermaid diagram studio for VS Code / Cursor with live SVG preview, syntax diagnostics, and deterministic SVG/HTML export.
- **[NeuramanceHQ/vscode-parquet-csv-viewer](https://github.com/NeuramanceHQ/vscode-parquet-csv-viewer)** — Zero-login, zero-nag local Apache Parquet, CSV, TSV, JSONL & XLSX viewer with expression filtering, column stats & 1-click export.
- **[NeuramanceHQ/vscode-sbom-guard](https://github.com/NeuramanceHQ/vscode-sbom-guard)** — Zero-login local inline OSV CVE squiggles, CycloneDX 1.5 SBOM export & SPDX license guard powered by a 0-import Wasm64 kernel.
- **[NeuramanceHQ/vscode-neuramance-verify](https://github.com/NeuramanceHQ/vscode-neuramance-verify)** — Local federal compliance verification (OFAC/BIS, HHS OIG LEIE/NPI, SEC XBRL, openFDA, CFR) inside VS Code.

## Browser Extensions (Chrome MV3 — Zero Login, Zero Uploads)

| Extension | Target | Formal Kernel | Funnel |
|---|---|---|---|
| **[AccessTag — Local ADA PDF & WCAG 2.2 Auditor](https://github.com/NeuramanceHQ/chrome-accesstag-auditor)** (`v1.0.0` `.zip`) | 100% local WCAG 2.2 AA page audit + ISO 14289-1 (PDF/UA) ADA Title II PDF inspector | `0`-import `idris-llvm` Wasm64 (`accesstag_kernel.wasm`) | [accesstag.neuramance.com](https://accesstag.neuramance.com) |
| **[Local OpenAPI & MCP Security Inspector](https://github.com/NeuramanceHQ/chrome-mcp-openapi-inspector)** (`v1.0.0` `.zip`) | 100% local zero-login OpenAPI 3.x / Swagger 2.0 & MCP security auditor + live `tools/list` probe (attacks Postman Interceptor `2.7★`) | `0`-import `idris-llvm` Wasm64 (`mcp_sec_kernel.wasm`) | [verify.neuramance.com](https://verify.neuramance.com) |

## Obsidian Community Plugins (100% Offline · Desktop + Mobile · `0`-Import Wasm64)

| Plugin | Target | Formal Kernel | Funnel |
|---|---|---|---|
| **[AccessTag ADA PDF & WCAG Auditor](https://github.com/NeuramanceHQ/obsidian-accesstag-ada-auditor)** (`1.0.0`) | Offline ISO 14289-1 (PDF/UA-1) & WCAG 2.2 AA vault PDF/Markdown auditor | `0`-import `idris-llvm` Wasm64 (`accesstag_kernel.wasm`) | [accesstag.neuramance.com](https://accesstag.neuramance.com) |
| **[MCP & OpenAPI Security Guard](https://github.com/NeuramanceHQ/obsidian-mcp-openapi-guard)** (`1.0.0`) | Offline prompt-injection, secret-leak & OpenAPI/MCP vault auditor + `mcp-guard` code blocks | `0`-import `idris-llvm` Wasm64 (`mcp_sec_kernel.wasm`) | [verify.neuramance.com](https://verify.neuramance.com) |

## Live REST APIs, Remote MCP Servers & Whop Storefront

- **[verify.neuramance.com](https://verify.neuramance.com)** — 5 US federal compliance oracles with canonical SHA-256 receipts (`NeuramanceHQ/neuramance-verify-cli` local stdio MCP + CLI).
- **[accesstag.neuramance.com](https://accesstag.neuramance.com)** — ADA Title II PDF/UA & WCAG 2.2 remediation & audit API/MCP.
- **[filingpulse.neuramance.com](https://filingpulse.neuramance.com)** — Live SEC EDGAR, Inline-XBRL & FINRA short-volume terminal & MCP.
- **[insidertape.neuramance.com](https://insidertape.neuramance.com)** — Live SEC Form 4 cluster buys & 13D/13G filings terminal & MCP.
- **[edgetape.neuramance.com](https://edgetape.neuramance.com)** — Live Kalshi & Polymarket catalyst terminal, `/api/structural` read-only yield & arb rails (Dual-DCM LIP, US CFTC Coinbase CDE perps carry, 1c tick-floor certainty bonds, Tier-1 DeFi NAV frontier), 4 live 0-import Wasm64 kernels (`/.well-known/kernels/*.wasm`), & 5-tool remote MCP.
- **[directats.neuramance.com](https://directats.neuramance.com)** — Direct-hire career-site tech jobs feed & MCP.
- **[taxpacket.neuramance.com](https://taxpacket.neuramance.com)** · **[erate.neuramance.com](https://erate.neuramance.com)** · **[buildoutpulse.neuramance.com](https://buildoutpulse.neuramance.com)**
- **[Whop Storefront (50% Recurring Affiliate Program)](https://whop.com/neuramance/)**

*Informational software and deterministic data tooling only; not legal, compliance, tax, or investment advice.*
