# Your AI client says GDP is not connected

> **Canonical Live Page:** https://methe.tech/help/gdp/chatgpt-says-gdp-is-not-connected/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/chatgpt-gdp-bagli-degil-diyor/](../../tr/help/help-gdp-not-connected.md)  
> **MCP `doc_id`:** `help-gdp-not-connected` · **Collection:** `help` · **Updated:** 2026-12-07

A visible tool list, a reachable server and a ready local repository are three different states.

---

## Check the endpoint and authorization

For compatible remote MCP clients, confirm the shared endpoint is https://mcp.methe.tech/gdp/mcp and complete the authorization flow offered by that client. If the client cannot call any GDP server tool, check its endpoint, network access and authorization before changing the repository.

If inspect_server responds, the Gateway is reachable. Read the server identity, protocol, connection state and effective catalog. If it does not respond, a repository or workspace change will not repair the connection.

## Check the Desktop device and workspace

Call list_gdp_nodes and identify the intended Desktop by its exact node_id. Read status and lastSeenAt together; a reported online state with an old timestamp may be stale.

Select the exact node and workspace with select_gdp_node, then verify both with get_selected_gdp_node. Do not send a patch until the client is targeting the intended repository.

## Separate discovery from execution

If GDP tools are missing, refresh the client's tool discovery and inspect the effective catalog. If a particular tool is visible but blocked, use inspect_authority for that exact tool and repo_id. Use inspect_limits to understand the current schema and limits.

A discovered tool or successful authority inspection does not prove that a local call ran. Confirm the target with a read-only repository request. For an Account Mode timeout whose operation_id starts with op_cap_, use inspect_operation with repo_id="@node" and the node_id from that timeout receipt. For an incoming, suggestion, run or task receipt, use its exact typed operation identity and owning repo_id. Do not resend a mutation while the original outcome is unknown.

> **Surface:** `cross-surface` · **Category:** `troubleshooting` · **Source Reviewed:** 2026-12-07
