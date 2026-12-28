# Diagnose GDP account identity, routing and authority

> **Canonical Live Page:** https://methe.tech/help/gdp/diagnose-mcp-identity-and-authority/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/mcp-kimlik-ve-yetki-teshisi/](../../tr/help/help-mcp-connection-authority.md)  
> **MCP `doc_id`:** `help-mcp-connection-authority` · **Collection:** `help` · **Updated:** 2026-12-28

Distinguish the signed-in account, caller identity, effective catalog, selected node and local execution authority before acting.

---

## Identify the account and exact node

Use `get_profile` to identify the Me the Tech account linked to the call. `inspect_caller_identity` returns a privacy-bounded diagnostic projection, not raw credentials, account/session IDs or permission. On account-linked connections, list authorized devices with `list_gdp_nodes`, choose the intended one with `select_gdp_node`, then read `get_selected_gdp_node` and the available repository IDs. Never assume that the active device or workspace matches another chat.

## Discover the effective tool contract

`inspect_server` describes the caller-effective catalog and route; `search_tools` finds exposed capabilities; `inspect_tool` gives exact schemas, annotations and availability for one tool without invoking it. Use `inspect_authority` to separate descriptor visibility, compiler/runtime readiness, workspace policy, consent and downstream availability. `inspect_limits` reports effective limits. A catalog entry or compatible schema is not a promise that every route, plan or device can execute it.

## Explain and resolve blockers

`explain_policy_decision` explains static visibility, policy and target preconditions for one exact request. It neither validates every argument nor obtains consent, executes a tool or guarantees success. For static argument validation use the Flight Deck tools. If the account, node, repository, capability or approval differs from the intended target, stop and correct that binding before any mutation. Record the exact blocker rather than selecting a different device by guesswork.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
