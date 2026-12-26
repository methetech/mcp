# Me the Tech MCP Gateway & Dual-MCP Architecture

> **Canonical Live Page:** https://mcp.methe.tech/  
> **Turkish Version:** [https://mcp.methe.tech/tr](../../tr/products/gateway-mcp.md)  
> **MCP `doc_id`:** `gateway-mcp` · **Collection:** `products` · **Updated:** 2026-12-26

Me the Tech’s hosted MCP layer connects supported AI clients to authorized capabilities, while GDP connects intelligence to local execution.

---

The hosted Gateway handles identity, authentication, tool discovery and routing for supported clients. When a request reaches your repositories, terminal or other local resources, the work moves through GDP Desktop and follows the local policy you control there.

## Two Distinct MCP Endpoints

Me the Tech operates two purpose-built MCP servers with a clean security boundary:

1. **Public Docs & Knowledge MCP (`https://mcp.methe.tech`)** — Zero authentication, strictly read-only, sub-millisecond static edge knowledge server with 3 GDP-standard tools (`inspect_methetech`, `search_docs`, `read_docs`). Any MCP client (ChatGPT, Claude, Cursor, Codex, Antigravity, Gemini CLI) can connect directly to query official Me the Tech documentation, Help Center guides, GDP Tool Atlas (88 tools), AI integrations, pricing, release notes, every page FAQ, philosophy, services, and all 142 released MIT agent artifacts from Me the Tech Feed.
2. **Git Diff Patcher (GDP) Execution MCP (`https://mcp.methe.tech/gdp/mcp`)** — Account-linked OAuth 2.1 MCP workbench connecting AI clients to authorized local repositories, Patch Doctor preflight checks, sandboxed terminal commands, selective Git publication, zero-plugin local apps (`local_app`), local LLMs (`local_model`), and explicitly enrolled cloud connections on Windows, macOS, and Linux.

## Quick Links

- Public Docs MCP Endpoint: `https://mcp.methe.tech`
- GDP Execution MCP Endpoint: `https://mcp.methe.tech/gdp/mcp`
- GDP Product Overview: [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp)
- GDP Download (Windows, macOS, Linux): [mcp.methe.tech/gdp/download](https://mcp.methe.tech/gdp/download)
- GDP Pricing & Plans: [mcp.methe.tech/gdp/pricing](https://mcp.methe.tech/gdp/pricing)
- GDP × AI Ecosystem (ChatGPT, Codex, Claude, Gemini, Antigravity): [mcp.methe.tech/gdp/with](https://mcp.methe.tech/gdp/with)
- GDP Web Workbench: [gdp.methe.tech](https://gdp.methe.tech/)
- Me the Tech Feed (142 MIT Agent Artifacts): [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- Open Knowledge Repository: [github.com/methetech/mcp](https://github.com/methetech/mcp)

## Frequently Asked Questions

How mcp.methe.tech works as a hosted MCP Gateway, OAuth 2.1 security, local stdio comparison, and routing architecture.

### What is the role of mcp.methe.tech in the Me the Tech ecosystem?

mcp.methe.tech is the hosted Model Context Protocol (MCP) Gateway and coordination surface for Me the Tech. It authenticates supported AI clients via OAuth, resolves authorized workspaces, and routes bounded tool calls without executing repository or terminal work on its own.

### How is a hosted MCP Gateway like mcp.methe.tech different from a local stdio MCP server?

Local stdio MCP servers only work when an AI client runs directly on the same machine and can spawn local subprocesses. A hosted remote MCP Gateway lets cloud-based AI clients like ChatGPT or remote Claude connectors authenticate securely over HTTPS and OAuth while still delegating local work to GDP Desktop.

### Does connecting an AI client to mcp.methe.tech expose my entire computer?

No. The mcp.methe.tech Gateway never becomes your computer and never grants unrestricted filesystem, terminal, or Git permissions. Local actions run only when GDP Desktop is linked, a specific workspace is authorized, and your local execution policy permits the action.

### Which AI clients work with mcp.methe.tech right now?

GDP is provider-independent: compatible remote MCP clients use the same endpoint, https://mcp.methe.tech/gdp/mcp, with OAuth. ChatGPT and Claude are examples, not a closed list. Your client must support remote MCP and the authorization flow; consult its setup instructions.

### How does mcp.methe.tech secure OAuth sessions and access tokens?

mcp.methe.tech uses browser-based OAuth with the available Desktop or account-linked authorization flow. Never put access tokens in URLs or chat prompts. Each session is scoped to authorized tools; account-linked sessions can be managed from your account settings.

### Can mcp.methe.tech route requests across multiple machines or workspaces?

Yes. When multiple GDP Desktop nodes or authorized workspaces are linked to your Me the Tech account, the client explicitly selects the target device and workspace so tool requests never hit the wrong machine.

### How does the Gateway balance low-latency dispatch with durable queueing?

The Gateway architecture pairs fast targeted dispatch when an eligible GDP node has healthy capacity with durable queueing and polling fallbacks for busy, offline, or asynchronous work. A queued state is never reported as completed execution.

### What is live on mcp.methe.tech today versus planned for later?

Git Diff Patcher (GDP) and its hosted production MCP endpoint (/gdp/mcp) are live today. Additional ecosystem connectors remain clearly labeled as planned until they pass production verification.
