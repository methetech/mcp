# Understand GDP Cloud, GDP Web, and the managed Gateway

> **Canonical Live Page:** https://methe.tech/help/gdp/understand-gdp-cloud-and-gateway/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-cloud-ve-gatewayi-anlamak/](../../tr/help/help-cloud.md)  
> **MCP `doc_id`:** `help-cloud` · **Collection:** `help` · **Updated:** 2026-12-25

Local execution stays on your machine. Account-linked remote access uses browser OAuth, the Gateway relays requests and results, and GDP Web provides a full browser workbench for Inspect, Terminal, and Settings.

---

## Use the Gateway and GDP Web for connected work

For account-linked hosted MCP, add the shared GDP endpoint (`https://mcp.methe.tech/gdp/mcp`) to a compatible remote client and complete browser OAuth authorization with your Me the Tech account. If the authorization page offers **Continue in GDP Desktop**, open the installed app (or native Menu Bar / System Tray handler on macOS and Linux) to complete the `gdp://` handoff. Check the local Node, transport state, and account link in **Home → Health & Diagnostics** on Windows, or in the Menu Bar / System Tray and `gdp doctor` on macOS and Linux. GDP Free local work does not require an account or a managed connection.

Signed-in users also get full browser access through **[GDP Web](https://gdp.methe.tech)**—the remote workbench for reviewing diffs, approving and running terminal checks, managing repositories, toggling MCP tools, and adjusting automation policies across Windows, macOS, and Linux devices. The [GDP Cloud account workspace](https://methe.tech/profile/gdp-cloud) tracks your plan, current quota period, billing, and paired devices. Gateway Tokens measure managed Gateway usage, not AI model tokens or local per-request permission.

## Read hosted and local status separately

A request can wait for shared account capacity, device availability, local approval, or earlier work on the same repository. Inspect the exact job or operation ID and its reported reason. Check **Inspect** in GDP Desktop or [GDP Web](https://gdp.methe.tech) for the incoming patch, current diff, and live terminal output. An accepted or queued request is not proof of local execution. Reconcile uncertain outcomes before submitting again.

## Review which context can travel

Connected MCP and GDP Web workflows send selected repository context, diffs, and check results through the managed service. Approve only the repositories you intend to expose and review sensitive context before sharing it. Your local GDP Desktop or GDP Node runtime always holds final authority over repository files, sandboxed execution, and policy enforcement.

> **Surface:** `cloud` · **Category:** `product-overview` · **Source Reviewed:** 2026-12-07
