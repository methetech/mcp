# Me the Tech — Open Knowledge Base & Public MCP Documentation

> **English** · [Türkçe sürüm → `README.tr.md`](./README.tr.md) · [`llms.txt`](./llms.txt) · [MIT License](./LICENSE)

This repository is the versioned bilingual public knowledge base associated with **[methe.tech](https://methe.tech/)** and the zero-auth **[Me the Tech Public Docs MCP Server](https://mcp.methe.tech)** (`https://mcp.methe.tech`). It compiles Help Center guides, GDP tool contracts, AI integrations, pricing, releases, services and FAQs. Evaluate coverage and freshness against the current public source and deployed corpus.

---

## Two Me the Tech MCP Servers (Security Boundary)

| MCP Server | Endpoint | Authentication | Purpose |
| --- | --- | --- | --- |
| **Me the Tech Public Docs MCP** *(this repo)* | `https://mcp.methe.tech` | **None** (zero-auth, read-only) | This repository snapshot indexes 231 EN + 231 TR docs and 146 MIT Feed artifacts. Compare the deployed fingerprint before assuming live parity. |
| **Git Diff Patcher (GDP) Execution MCP** | `https://mcp.methe.tech/gdp/mcp` | **OAuth 2.1 / Account + Local GDP Node** | Connect AI clients to approved local repositories, Patch Doctor, OS-sandboxed terminals, typed local app tools (Blender, Unity, Unreal, Godot), Ollama inference, and authorized web/commerce/cloud integrations, subject to target readiness and policy. |

---

## Connect Any AI Client to the Public Docs MCP (`https://mcp.methe.tech`)

No account, API key, or local install required. Point any Streamable HTTP MCP client at `https://mcp.methe.tech`:

### Generic MCP JSON (Cursor, Antigravity, Windsurf, Claude Desktop/Code)
```json
{
  "mcpServers": {
    "methetech-docs": {
      "url": "https://mcp.methe.tech"
    }
  }
}
```

### Codex CLI / Claude Code / Gemini CLI
```bash
# Claude Code
claude mcp add --transport http methetech-docs https://mcp.methe.tech

# Codex CLI
codex mcp add methetech-docs --url https://mcp.methe.tech
```

### Quick Live Check via `curl`
```bash
curl -sS -X POST https://mcp.methe.tech \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

### Available Read-Only Tools (3 GDP-Standard Tools)

1. **`inspect_methetech`** — Identity, philosophy, products (including Feed v1.0.0), dual-MCP architecture, services, team, canonical EN/TR site map, and `topic: "catalog"` browsing across every collection and all 146 Feed artifacts.
2. **`search_docs`** — Fast EN/TR + Feed multi-query search (`query` + up to 4 `additional_queries` = 5 queries in 1 call) with optional `include_top_docs` (0–3) for single-roundtrip search + inline read.
3. **`read_docs`** — Partial-failure resilient batch reader for 1–6 docs, exact `section_id` slices, or Feed v1.0.0 MIT artifacts under a bounded shared character budget.

Search returns ranked source candidates (not model-generated answers). Use the question language, read relevant evidence, cite the document URL and date, and state when the public corpus is insufficient. A section ID is an MCP retrieval pointer; its constructed website anchor may not exist.

```json
// Example 1-roundtrip search + inline read across docs and Feed
{
  "name": "search_docs",
  "arguments": {
    "query": "Patch Doctor Hold My Beer",
    "additional_queries": ["GDP pricing Lite Pro", "evidence first repository skill"],
    "include_top_docs": 2
  }
}
```

---

## What Is Inside This Repository (231 EN + 231 TR + 146 Indexed Feed Artifacts)

| Collection | Docs (EN / TR) | Highlights | Entry Point |
| --- | ---: | --- | --- |
| **Help Center** | 103 / 103 | Task-first index + 102 guides with Windows, macOS & Linux platform walkthroughs | [`docs/en/help/help-getting-started-index.md`](./docs/en/help/help-getting-started-index.md) |
| **GDP Technical Reference** | 17 / 17 | **108-tool GDP Tool Atlas snapshot**, workflow recipes, 5-plan pricing matrix, cross-platform downloads, OAuth MCP contract, 13 documented release entries | [`docs/en/reference/gdp-tool-atlas-overview.md`](./docs/en/reference/gdp-tool-atlas-overview.md) |
| **GDP × AI Ecosystem** | 37 / 37 | AI clients, cloud/web and commerce services, local models, game engines and 3D tools; actual scope depends on the live connection | [`docs/en/integrations/gdp-with-ecosystem.md`](./docs/en/integrations/gdp-with-ecosystem.md) |
| **Products & MCP Gateway** | 6 / 6 | Deep architecture & FAQs for GDP, Feed v1.0.0, Ekobol, Academic Analysis Platform, and MCP Gateway | [`docs/en/products/products-catalog.md`](./docs/en/products/products-catalog.md) |
| **Services & Commerce** | 36 / 36 | Overview + 5 Domain Hubs + Commerce Hub + service pages and available page FAQs | [`docs/en/services/services-overview.md`](./docs/en/services/services-overview.md) |
| **Site-Wide FAQs** | 12 / 12 | 6 general FAQ categories + **47 page-specific FAQ suites** + **37 ecosystem integration FAQ suites** | [`docs/en/faq/faq-gdp-platform.md`](./docs/en/faq/faq-gdp-platform.md) |
| **Identity, Philosophy & Team** | 3 / 3 | About Me the Tech, "Me" is You manifesto, core team profiles & team FAQ | [`docs/en/overview/about-me-the-tech.md`](./docs/en/overview/about-me-the-tech.md) |
| **Blog, Source, Cases & Legal** | 17 / 17 | Engineering essays, SRM Engine, Kaktüs Doktoru & Minimalisfy case studies, Privacy/Terms/Refund/Cookie | [`docs/en/INDEX.md`](./docs/en/INDEX.md) |
| **Me the Tech Feed (v1.0.0)** | **146 MIT** *(indexed in this snapshot)* | Canonical in [`methetech/feed`](https://github.com/methetech/feed) & [feed.methe.tech](https://feed.methe.tech/), indexed here under `collection: "feed"`; verify the deployed corpus independently | [`docs/en/products/product-feed.md`](./docs/en/products/product-feed.md) |

---

## Live Surfaces & Links

- **Main Website:** [methe.tech](https://methe.tech/) (EN) · [methe.tech/tr](https://methe.tech/tr) (TR)
- **Help Center:** [methe.tech/help/](https://methe.tech/help/) (EN) · [methe.tech/yardim/](https://methe.tech/yardim/) (TR)
- **GDP Technical Platform:** [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp) · [Download](https://mcp.methe.tech/gdp/download) · [Pricing](https://mcp.methe.tech/gdp/pricing) · [Releases](https://mcp.methe.tech/gdp/releases) · [AI Ecosystem](https://mcp.methe.tech/gdp/with)
- **GDP Web Workbench:** [gdp.methe.tech](https://gdp.methe.tech/)
- **Me the Tech Feed:** [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- **Public Antigravity plugin (MIT):** [github.com/methetech/gdp-agy](https://github.com/methetech/gdp-agy) · Install with `agy plugin install https://github.com/methetech/gdp-agy`. Independent integration; no Google endorsement.
- **Corpus Fingerprint:** [`MANIFEST.json`](./MANIFEST.json) (`2e1c525f6a15f490...`) · **Contact:** [methe.tech/contact](https://methe.tech/contact/) · [@me_the_tech](https://x.com/me_the_tech)
