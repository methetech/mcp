# Me the Tech — Open Knowledge Base & Public MCP Documentation

> **English** · [Türkçe sürüm → `README.tr.md`](./README.tr.md) · [`llms.txt`](./llms.txt) · [MIT License](./LICENSE)

This repository is the complete, unabridged, versioned bilingual knowledge base behind **[methe.tech](https://methe.tech/)** and the zero-auth **[Me the Tech Public Docs MCP Server](https://mcp.methe.tech)** (`https://mcp.methe.tech`). Every Help Center guide (with Windows/macOS/Linux notes), all **88 GDP MCP tool contracts**, all **10 AI ecosystem integration guides**, full pricing & release history, every service & domain hub, and **100% of site-wide & page-specific FAQs** are compiled deterministically from the exact same reviewed source that powers production.

---

## Two Me the Tech MCP Servers (Security Boundary)

| MCP Server | Endpoint | Authentication | Purpose |
| --- | --- | --- | --- |
| **Me the Tech Public Docs MCP** *(this repo)* | `https://mcp.methe.tech` | **None** (zero-auth, read-only) | Query all 157 EN + 157 TR docs and all 142 released MIT Feed v1.0.0 artifacts from any AI client with zero account setup. |
| **Git Diff Patcher (GDP) Execution MCP** | `https://mcp.methe.tech/gdp/mcp` | **OAuth 2.1 / Account + Local GDP Node** | Connect AI clients to approved local repositories, Patch Doctor, OS-sandboxed terminals, zero-plugin local apps (Blender), local LLMs, and bounded Cloudflare/GCP/Azure connections. |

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

1. **`inspect_methetech`** — Identity, philosophy, products (including Feed v1.0.0), dual-MCP architecture, services, team, canonical EN/TR site map, and `topic: "catalog"` browsing across every collection and all 142 Feed artifacts.
2. **`search_docs`** — Fast EN/TR + Feed multi-query search (`query` + up to 4 `additional_queries` = 5 queries in 1 call) with optional `include_top_docs` (0–3) for single-roundtrip search + inline read.
3. **`read_docs`** — Partial-failure resilient batch reader for 1–6 docs, exact `#section_id` slices, or Feed v1.0.0 MIT artifacts under a bounded shared character budget.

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

## What Is Inside This Repository (157 EN + 157 TR + 142 Live Feed Artifacts)

| Collection | Docs (EN / TR) | Highlights | Entry Point |
| --- | ---: | --- | --- |
| **Help Center** | 65 / 65 | Task-first index + 64 guides with Windows, macOS & Linux platform walkthroughs | [`docs/en/help/help-getting-started-index.md`](./docs/en/help/help-getting-started-index.md) |
| **GDP Technical Reference** | 13 / 13 | Complete **88-tool GDP Tool Atlas**, workflow recipes, 5-plan pricing matrix, cross-platform downloads, OAuth MCP contract, full 9-release changelog | [`docs/en/reference/gdp-tool-atlas-overview.md`](./docs/en/reference/gdp-tool-atlas-overview.md) |
| **GDP × AI Ecosystem** | 10 / 10 | OpenAI (ChatGPT, Codex), Anthropic (Claude, Claude Code), Google (Gemini, Antigravity) setup, bridges & handoffs | [`docs/en/integrations/gdp-with-ecosystem.md`](./docs/en/integrations/gdp-with-ecosystem.md) |
| **Products & MCP Gateway** | 6 / 6 | Deep architecture & FAQs for GDP, Feed v1.0.0, Ekobol, Academic Analysis Platform, and MCP Gateway | [`docs/en/products/products-catalog.md`](./docs/en/products/products-catalog.md) |
| **Services & Commerce** | 36 / 36 | Overview + 5 Domain Hubs + Commerce Hub + all 29 services (each embedding its own Page FAQ) | [`docs/en/services/services-overview.md`](./docs/en/services/services-overview.md) |
| **Complete Site-Wide FAQs** | 12 / 12 | 6 general FAQ categories + **all 47 page-specific FAQ suites** + **all 10 AI integration FAQ suites** | [`docs/en/faq/faq-gdp-platform.md`](./docs/en/faq/faq-gdp-platform.md) |
| **Identity, Philosophy & Team** | 3 / 3 | About Me the Tech, "Me" is You manifesto, core team profiles & team FAQ | [`docs/en/overview/about-me-the-tech.md`](./docs/en/overview/about-me-the-tech.md) |
| **Blog, Source, Cases & Legal** | 12 / 12 | Engineering essays, SRM Engine, Kaktüs Doktoru & Minimalisfy case studies, Privacy/Terms/Refund/Cookie | [`docs/en/INDEX.md`](./docs/en/INDEX.md) |
| **Me the Tech Feed (v1.0.0)** | **142 MIT** *(live in MCP)* | Canonical in [`methetech/feed`](https://github.com/methetech/feed) & [feed.methe.tech](https://feed.methe.tech/), indexed live in `https://mcp.methe.tech` under `collection: "feed"` | [`docs/en/products/product-feed.md`](./docs/en/products/product-feed.md) |

---

## Live Surfaces & Links

- **Main Website:** [methe.tech](https://methe.tech/) (EN) · [methe.tech/tr](https://methe.tech/tr) (TR)
- **Help Center:** [methe.tech/help/](https://methe.tech/help/) (EN) · [methe.tech/yardim/](https://methe.tech/yardim/) (TR)
- **GDP Technical Platform:** [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp) · [Download](https://mcp.methe.tech/gdp/download) · [Pricing](https://mcp.methe.tech/gdp/pricing) · [Releases](https://mcp.methe.tech/gdp/releases) · [AI Ecosystem](https://mcp.methe.tech/gdp/with)
- **GDP Web Workbench:** [gdp.methe.tech](https://gdp.methe.tech/)
- **Me the Tech Feed:** [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- **Corpus Fingerprint:** [`MANIFEST.json`](./MANIFEST.json) (`cc99c226575ffeeb...`) · **Contact:** [methe.tech/contact](https://methe.tech/contact/) · [@me_the_tech](https://x.com/me_the_tech)
