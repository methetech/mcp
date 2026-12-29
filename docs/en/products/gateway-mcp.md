# Me the Tech MCP Gateway & Dual-MCP Architecture

> **Canonical Live Page:** https://mcp.methe.tech/  
> **Turkish Version:** [https://mcp.methe.tech/tr](../../tr/products/gateway-mcp.md)  
> **MCP `doc_id`:** `gateway-mcp` · **Collection:** `products` · **Updated:** 2026-12-30

Me the Tech’s hosted MCP layer connects supported AI clients to authorized capabilities, while GDP connects intelligence to local execution.

---

The hosted Gateway handles identity, authentication, tool discovery and routing for supported clients. When a request reaches your repositories, terminal or other local resources, the work moves through GDP Desktop and follows the local policy you control there.

## Two Distinct MCP Endpoints

Me the Tech operates two purpose-built MCP servers with a clean security boundary:

1. **Public Docs & Knowledge MCP (`https://mcp.methe.tech`)** — No account authentication; read-only knowledge tools (`inspect_methetech`, `search_docs`, `read_docs`) provide indexed bilingual public documentation, Help, GDP Tool Atlas, integrations, pricing, releases, services, FAQs and Feed artifacts. Check the deployed corpus fingerprint and catalog to verify current coverage.
2. **Git Diff Patcher (GDP) Execution MCP (`https://mcp.methe.tech/gdp/mcp`)** — Account-linked OAuth 2.1 workbench connecting compatible clients to approved repositories, Patch Doctor, sandboxed checks, selective Git publication, typed local application tools, Ollama inference and enrolled cloud/web services. Discover live tools and check target authority and node readiness before execution.

## Search, read and verify answer evidence

The public MCP retrieves ranked sources; it does not invoke a language model or generate a standalone answer. Ask in English or Turkish using `search_docs`, select the matching language and inspect the relevant excerpts with `read_docs`. Cite the document URL and date; section IDs are MCP retrieval pointers, not guaranteed website anchors. No sufficiently relevant match is not proof of absence. See the [public information guide](https://methe.tech/help/gdp/find-authoritative-public-information-and-updates/).

## Quick Links

- Public Docs MCP Endpoint: `https://mcp.methe.tech`
- GDP Execution MCP Endpoint: `https://mcp.methe.tech/gdp/mcp`
- GDP Product Overview: [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp)
- GDP Download (Windows, macOS, Linux): [mcp.methe.tech/gdp/download](https://mcp.methe.tech/gdp/download)
- GDP Pricing & Plans: [mcp.methe.tech/gdp/pricing](https://mcp.methe.tech/gdp/pricing)
- GDP ecosystem integration guides: [mcp.methe.tech/gdp/with](https://mcp.methe.tech/gdp/with)
- GDP Web Workbench: [gdp.methe.tech](https://gdp.methe.tech/)
- Me the Tech Feed (146 MIT Agent Artifacts): [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- Open Knowledge Repository: [github.com/methetech/mcp](https://github.com/methetech/mcp)

## Frequently Asked Questions

How mcp.methe.tech works as a hosted MCP Gateway, OAuth 2.1 security, local stdio comparison, and routing architecture.

### What is the role of mcp.methe.tech in the Me the Tech ecosystem?

The root https://mcp.methe.tech is the unauthenticated read-only public documentation MCP. The separate https://mcp.methe.tech/gdp/mcp endpoint is GDP’s OAuth-authenticated execution gateway. Only authorized GDP execution requests are routed to approved devices and workspaces under local policy.

### How is a hosted MCP Gateway like mcp.methe.tech different from a local stdio MCP server?

Local stdio MCP servers only work when an AI client runs directly on the same machine and can spawn local subprocesses. A hosted remote MCP Gateway lets cloud-based AI clients like ChatGPT or remote Claude connectors authenticate securely over HTTPS and OAuth while still delegating local work to GDP Desktop.

### Does connecting an AI client to mcp.methe.tech expose my entire computer?

No. The mcp.methe.tech Gateway never becomes your computer and never grants unrestricted filesystem, terminal, or Git permissions. Local actions run only when GDP Desktop is linked, a specific workspace is authorized, and your local execution policy permits the action.

### Which AI clients work with mcp.methe.tech right now?

GDP is provider-independent: compatible remote MCP clients use the same endpoint, https://mcp.methe.tech/gdp/mcp, with OAuth. ChatGPT and Claude are examples, not a closed list. Your client must support remote MCP and the authorization flow; consult its setup instructions.

### How does mcp.methe.tech secure OAuth sessions and access tokens?

The GDP execution endpoint /gdp/mcp uses browser-based OAuth with Desktop or account-linked authorization. Never put access tokens in URLs or chat prompts. The root public documentation endpoint does not require OAuth or an account and grants no account, device, or local execution access.

### Can mcp.methe.tech route requests across multiple machines or workspaces?

Yes. When multiple GDP Desktop nodes or authorized workspaces are linked to your Me the Tech account, the client explicitly selects the target device and workspace so tool requests never hit the wrong machine.

### How does the Gateway balance low-latency dispatch with durable queueing?

The Gateway architecture pairs fast targeted dispatch when an eligible GDP node has healthy capacity with durable queueing and polling fallbacks for busy, offline, or asynchronous work. A queued state is never reported as completed execution.

### What is live on mcp.methe.tech today versus planned for later?

The public Docs MCP and authenticated GDP Execution MCP are distinct published interfaces. The root provides public documentation only, while /gdp/mcp provides authorized GDP execution tools. Additional integrations must be described by their independently verified release status.

### What if the GDP node is offline or a tool is not admissible on this route?

Account-linked catalog visibility is not node reachability or execution authority. Queueing is not completion. Inspect the exact route and prerequisites with inspect_server, inspect_authority and inspect_tool; do not resubmit an unresolved operation.
