# Me the Tech MCP Gateway & Dual-MCP Architecture

> **Canonical Live Page:** https://mcp.methe.tech/  
> **Turkish Version:** [https://mcp.methe.tech/tr](../../tr/products/gateway-mcp.md)  
> **MCP `doc_id`:** `gateway-mcp` · **Updated:** 2026-12-26

Me the Tech’s hosted MCP layer connects supported AI clients to authorized capabilities, while GDP connects intelligence to local execution.

---

The hosted Gateway handles identity, authentication, tool discovery and routing for supported clients. When a request reaches your repositories, terminal or other local resources, the work moves through GDP Desktop and follows the local policy you control there.

## Two Distinct MCP Endpoints

Me the Tech operates two purpose-built MCP servers with a clean security boundary:

1. **Public Docs & Knowledge MCP (`https://mcp.methe.tech`)** — Zero authentication, strictly read-only, sub-millisecond static edge knowledge server with 3 GDP-standard tools (`inspect_methetech`, `search_docs`, `read_docs`). Any MCP client (ChatGPT, Claude, Cursor, Codex, Antigravity) can connect directly to query official Me the Tech documentation, Help Center guides, philosophy, product architecture, services, FAQ, canonical EN/TR URLs, and all 142 released MIT agent artifacts from Me the Tech Feed.
2. **Git Diff Patcher (GDP) Execution MCP (`https://mcp.methe.tech/gdp/mcp`)** — Account-linked OAuth MCP workbench connecting AI clients to authorized local repositories, Patch Doctor preflight checks, sandboxed terminal commands, selective Git publication, zero-plugin local apps (`local_app`), local LLMs (`local_model`), and explicitly enrolled cloud connections on Windows, macOS, and Linux.

## Quick Links

- Public Docs MCP Endpoint: `https://mcp.methe.tech`
- GDP Execution MCP Endpoint: `https://mcp.methe.tech/gdp/mcp`
- GDP Product Overview: [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp)
- GDP Download (Windows, macOS, Linux): [mcp.methe.tech/gdp/download](https://mcp.methe.tech/gdp/download)
- GDP Web Workbench: [gdp.methe.tech](https://gdp.methe.tech/)
- Me the Tech Feed (142 MIT Agent Artifacts): [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- Open Knowledge Repository: [github.com/methetech/mcp](https://github.com/methetech/mcp)
