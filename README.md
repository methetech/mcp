# Me the Tech — Open Knowledge Base & Public MCP Documentation

> **English** · [Türkçe sürüm → `README.tr.md`](./README.tr.md)

This repository is the open, versioned knowledge base behind **[methe.tech](https://methe.tech/)** and the public **[Me the Tech Docs MCP Server](https://mcp.methe.tech)** (`https://mcp.methe.tech`). Every guide, product manual, architectural note, philosophy essay, service contract, and FAQ entry here is compiled from the exact same reviewed bilingual source that powers the live website and public MCP server.

---

## Who We Are

**Me the Tech** is an independent software architecture, AI systems engineering studio, and product ecosystem founded by **Mete** and **Eflatun Doğa**, with **Onur** and **Hamit** on the core team.

We are not a generic agency. We design and ship **local-first AI developer tools, autonomous software systems, and verifiable execution infrastructure** — turning model intelligence into controlled, observable work without collapsing discovery, intent, and execution authority into an unsafe black box.

### Our Philosophy — *"Me" is who you are*

The **"Me"** in Me the Tech represents you. Code, architecture, design, and technology exist to serve human vision, remove drudgery, and expand creative leverage — never to trap people behind dashboards or opaque tooling.

- **Local-first authority:** Repository writes, sandboxed commands, local app actions, and Git pushes stay governed by explicit local policy on your own machine.
- **Proof over claims:** A queued proposal, an applied diff, a passing check, and a confirmed Git push are four separate events backed by verifiable receipts.
- **0% AI model markup:** Bring your own AI clients (ChatGPT, Claude, Codex, Gemini, Antigravity) or local models without middleman token markups.
- **Native bilingual architecture:** English and Turkish documentation share 1:1 canonical translated URLs — zero `?lang=tr` query-string hacks.

Read the full philosophy: [`docs/en/overview/philosophy.md`](./docs/en/overview/philosophy.md) · [Live page](https://methe.tech/about/philosophy/)

---

## Two Me the Tech MCP Servers (Important Distinction)

Me the Tech operates **two separate MCP servers** with a deliberate security boundary:

| MCP Server | Endpoint | Authentication | Purpose |
| --- | --- | --- | --- |
| **Me the Tech Public Docs MCP** *(this repo)* | `https://mcp.methe.tech` | **None** (zero-auth, read-only) | Query official Me the Tech docs, Help Center guides, philosophy, products, services, FAQ, and canonical EN/TR links directly from any AI client. |
| **Git Diff Patcher (GDP) Execution MCP** | `https://mcp.methe.tech/gdp/mcp` | **OAuth 2.1 / Account + Local GDP Node** | Connect AI clients to your own approved local repositories, Patch Doctor, OS-sandboxed terminal, zero-plugin local apps (Blender), local LLMs, and bounded Cloudflare/GCP connections. |

### Connect Any AI Client to the Public Docs MCP (`https://mcp.methe.tech`)

No account, no API key, and no local installation required. Add `https://mcp.methe.tech` as a remote Streamable HTTP MCP server:

```json
{
  "mcpServers": {
    "methetech-docs": {
      "url": "https://mcp.methe.tech"
    }
  }
}
```

**Available Read-Only Tools (3 GDP-standard tools):**
1. `inspect_methetech` — Identity, philosophy, products (including Feed v1.0.0), dual-MCP architecture, services, team, canonical bilingual site map, and `topic: "catalog"` browsing across all documentation collections and all 142 released Feed artifacts.
2. `search_docs` — Fast normalized English & Turkish multi-query search (`query` + up to 4 `additional_queries` in 1 call) across docs and Feed artifacts, with optional `include_top_docs` (0–3) for single-roundtrip search + inline read.
3. `read_docs` — Batch-read 1 to 6 documentation pages, exact `#section_id` slices, or Feed v1.0.0 artifacts in one call under a bounded shared character budget, with partial-failure resilience and canonical live links.

---

## Our Products & How to Use Them

| Product | Status | Live Page | Documentation |
| --- | --- | --- | --- |
| **Git Diff Patcher (GDP)** | Live · Windows, macOS, Linux & GDP Web | [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp) | [Product Guide](./docs/en/products/product-git-diff-patcher.md) · [Help Center (64 guides)](./docs/en/INDEX.md#help-center) |
| **Me the Tech Feed** | Live · v1.0.0 · 142 MIT Agent Artifacts | [feed.methe.tech](https://feed.methe.tech/) | [Product Guide](./docs/en/products/product-feed.md) · [Canonical Repo (`methetech/feed`)](https://github.com/methetech/feed) |
| **Ekobol** | R&D · Multi-Marketplace Commerce | [methe.tech/products/ekobol](https://methe.tech/products/ekobol/) | [Product Guide](./docs/en/products/product-ekobol.md) |
| **Academic Article & Media Analysis Platform** | R&D · Local Evidence Workstation | [methe.tech/products/academic-article-and-media-analysis-platform](https://methe.tech/products/academic-article-and-media-analysis-platform/) | [Product Guide](./docs/en/products/product-academic-article-and-media-analysis-platform.md) |
| **SRM Engine** | Open Source · XML Visual Blueprint | [methe.tech/source/srm-engine](https://methe.tech/source/srm-engine/) | [Source Guide](./docs/en/source/source-srm-engine.md) |

### Using the Live Surfaces
- **Main Website:** [methe.tech](https://methe.tech/) (EN) · [methe.tech/tr](https://methe.tech/tr) (TR)
- **Help Center:** [methe.tech/help/](https://methe.tech/help/) (EN) · [methe.tech/yardim/](https://methe.tech/yardim/) (TR)
- **Me the Tech Feed Catalog:** [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed) — 142 MIT artifacts indexed live in `https://mcp.methe.tech` under `collection: "feed"` (native files remain canonical in `methetech/feed` without duplication here)
- **GDP Web Workbench:** [gdp.methe.tech](https://gdp.methe.tech/) — cross-platform visual diffs, terminal cockpit, approvals, and settings for Windows, macOS, and Linux nodes
- **GDP Downloads:** [mcp.methe.tech/gdp/download](https://mcp.methe.tech/gdp/download) (Windows Microsoft Store / `winget`, macOS Apple Silicon `.dmg` / `install.sh`, Linux `.deb` / `install.sh`)
- **GDP Pricing:** [mcp.methe.tech/gdp/pricing](https://mcp.methe.tech/gdp/pricing) (Free $0 · Lite $2/mo · Plus $5/mo · Pro $10/mo — 0% model markup)

---

## Repository Structure

- [`docs/en/INDEX.md`](./docs/en/INDEX.md) — Complete English knowledge base (**118 documents**: Help Center, Products including Feed overview, Philosophy, Services, FAQ, Blog, Open Source, Cases, Team, Legal)
- [`docs/tr/INDEX.md`](./docs/tr/INDEX.md) — Eksiksiz Türkçe bilgi tabanı (**118 doküman**: Yardım Merkezi, Feed özeti dahil Ürünler, Felsefe, Hizmetler, SSS, Blog, Açık Kaynak, Vaka Çalışmaları, Ekip, Yasal)
- **Feed Native Artifacts (142 MIT):** Hosted canonically at [`github.com/methetech/feed`](https://github.com/methetech/feed) and [`feed.methe.tech`](https://feed.methe.tech/), indexed live in `https://mcp.methe.tech`
- [`MANIFEST.json`](./MANIFEST.json) — Deterministic corpus fingerprint (`9d59b820c9f6ef46...`) synchronized 1:1 with `https://mcp.methe.tech`

---

## Contact & Feedback

- Contact: [methe.tech/contact](https://methe.tech/contact/)
- Feedback: [methe.tech/feedback](https://methe.tech/feedback/)
- X / Twitter: [@me_the_tech](https://x.com/me_the_tech)
