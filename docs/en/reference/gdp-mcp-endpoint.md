# GDP MCP Endpoint & OAuth 2.1 Connection Contract

> **Canonical Live Page:** https://mcp.methe.tech/gdp/mcp  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp/mcp](../../tr/reference/gdp-mcp-endpoint.md)  
> **MCP `doc_id`:** `gdp-mcp-endpoint` · **Collection:** `reference` · **Updated:** 2026-12-26

4-step OAuth 2.1 connection contract, trust boundaries, and endpoint FAQ for https://mcp.methe.tech/gdp/mcp.

---

All hosted GDP MCP integrations share one public HTTPS endpoint: **`https://mcp.methe.tech/gdp/mcp`**

## 4-Step Connection Contract

### 1. Use a Compatible MCP Client
In your AI client, open remote MCP server or connector settings, add `https://mcp.methe.tech/gdp/mcp`, and start authorization. The client must support remote MCP and OAuth 2.1.

### 2. Authorize the Connection
GDP Free works locally without signing in. For remote access, complete the browser authorization flow via **Connect with GDP Desktop** (local handoff) or your Me the Tech account. Never place access tokens in URLs or paste credentials into chat.

### 3. Inspect the Available Surface
Return to your AI client, enable GDP for the conversation, and refresh MCP discovery if tools are missing. The exact discovered tool surface depends on your authorized context and local policy.

### 4. Resolve the Execution Context
Ensure GDP Desktop / Node is online and the target repository is approved. Select the exact device and workspace (`list_gdp_nodes` / `select_gdp_node`), start with a read-only check, and confirm target state before mutating.

## Trust & Authority Layers

1. **AI Client (Intent & Request):** Requests allowed GDP tools inside an authorized session.
2. **MCP Gateway (Identity & Routing):** Coordinates OAuth identity, target context, and bounded routing.
3. **GDP Desktop / Node (Local Policy):** Enforces your local approval and automation policy on eligible work.
4. **Evidence (Verified Result):** Structured receipts and verification outputs prove what actually happened.

## Frequently Asked Questions

Technical answers on connecting compatible AI clients to the shared GDP MCP endpoint, OAuth troubleshooting, discovery, and protocol safety.

### How do I connect my AI client to the GDP MCP endpoint?

Add https://mcp.methe.tech/gdp/mcp to your compatible AI client’s remote MCP settings and follow browser authorization. If Continue in GDP Desktop is offered, complete the handoff in the installed app; for account-linked access, use the account linked in Desktop. All compatible clients use the same endpoint. Never place access tokens in URLs or paste credentials into chat.

### What is the difference between connecting ChatGPT versus Claude Desktop to GDP?

ChatGPT uses its remote MCP app or connector settings, while Claude and Claude Desktop use Anthropic’s remote MCP connector flow. Both use the same https://mcp.methe.tech/gdp/mcp endpoint, browser authorization and local GDP Desktop execution boundary. Client-specific setup and available authorization options may differ.

### Why does opening /gdp/mcp in a web browser show a documentation page instead of JSON-RPC?

The /gdp/mcp endpoint negotiates response format by HTTP method and Accept header. Browser GET requests serve human-readable endpoint documentation, while MCP clients sending POST JSON-RPC requests hit the live protocol runtime.

### Why does my connected client show fewer tools than the public Tool Atlas?

The public Tool Atlas documents the GDP product catalog. After OAuth, use live MCP discovery to see the tools permitted for your authorized session, available GDP Desktop device and selected workspace. Visibility is not a guarantee of execution permission.

### What should I check if OAuth succeeds but repository tools are missing or fail?

Verify GDP Desktop is running, the offered authorization flow is complete, the intended repository is approved, and the client has selected the exact device and workspace. Check the linked account only for account-linked access. Refresh discovery if tools are missing.

### Why did my patch request show as queued instead of immediately applied?

A queued status is not evidence of local dispatch or execution. The request may await shared capacity, routing, device availability, local approval or an earlier conflicting operation. Inspect the exact operation status and GDP Desktop inbox before retrying.

### How do I fix an expired OAuth session or HTTP 401 error in my MCP client?

Disconnect and re-authorize the remote MCP connector in your client settings so a fresh OAuth token is issued cleanly. Avoid reusing old copied tokens or embedding parameters directly into the endpoint URL.

### Does the /gdp/mcp endpoint ever receive unrestricted access to my local filesystem?

No. The hosted endpoint coordinates identity, discovery, and bounded routing only. File reads, diffs, terminal runs, and Git publication remain strictly gated by GDP Desktop’s local workspace boundary and your approval policy.
