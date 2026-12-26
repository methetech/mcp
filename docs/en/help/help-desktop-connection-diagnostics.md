# Diagnose a GDP Desktop connection

> **Canonical Live Page:** https://methe.tech/help/gdp/diagnose-gdp-desktop-connection/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-baglantisini-teshis-etmek/](../../tr/help/help-desktop-connection-diagnostics.md)  
> **MCP `doc_id`:** `help-desktop-connection-diagnostics` · **Collection:** `help` · **Updated:** 2026-12-07

A reachable MCP server does not by itself prove that a local node or repository workspace is ready.

---

## Separate server, device and workspace state

A successful MCP connection proves that the client can reach a server. It does not prove that the intended Desktop node is responding or that the correct repository is selected.

1. If the client can reach GDP, call inspect_server. Check the server identity, protocol, connection status, effective catalog and non-secret limits.
2. Call list_gdp_nodes. Match the intended installation by its display name and exact node_id. Read both its status and lastSeenAt. An online label with an old last-seen time is not a fresh heartbeat.
3. Select the exact node_id and workspace_id with select_gdp_node. Then call get_selected_gdp_node and confirm both values. A node-only selection does not select a repository.

## Check the exact tool and target

1. Call inspect_authority for the exact tool name and repo_id. It separates runtime installation, effective visibility, policy, target readiness, consent and downstream availability. It does not execute the tool or grant permission.
2. Use inspect_limits to read the effective schema and execution-class limits. It does not reserve capacity or bypass a limit.
3. Confirm the target with a harmless read-only repository request such as git_status. Do not treat tool discovery or a positive readiness check as proof that a local operation ran.

If a request returns an op_cap_* Account Mode timeout, preserve the exact operation_id and reconcile it with inspect_operation using repo_id="@node" and the node_id in that timeout receipt. For an incoming, suggestion, run or task receipt, use its exact typed operation identity and owning repo_id. Do not resend a mutation while the original outcome is unknown.

## If the client cannot reach GDP

Check the configured MCP endpoint, network access and the authorization flow offered by the client. For compatible remote clients, follow the [general MCP connection guide](https://mcp.methe.tech/gdp/mcp). Verify a linked Me the Tech account only when using account-linked access. Refresh tool discovery after changing the connection.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Home → **Health & Diagnostics** separates Core, Worker/Node, Gateway Transport, and DPAPI credential status, with one-click **Safe Recovery**, **Copy Report**, and expandable **Details**.
- Swipe right to compare with GDP Web Devices showing live heartbeat freshness across your linked machines.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Inspect Menu Bar connection status and run `gdp doctor` in Terminal for exact transport/auth diagnostics without leaving your shell.
- Confirm online lease state, latency, and last heartbeat for your Mac inside GDP Web **Devices**.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Run `gdp doctor` alongside `systemctl --user status gdp-node` and `journalctl --user -u gdp-node -n 50` to pinpoint local daemon vs gateway transport issues.
- Verify the live lease and online badge for your Linux node in GDP Web **Devices**.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
