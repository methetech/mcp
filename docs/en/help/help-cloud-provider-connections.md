# Connect and scope cloud providers on a GDP Node

> **Canonical Live Page:** https://methe.tech/help/gdp/connect-and-scope-cloud-providers/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/bulut-saglayicilarini-baglama-ve-kapsamlandirma/](../../tr/help/help-cloud-provider-connections.md)  
> **MCP `doc_id`:** `help-cloud-provider-connections` · **Collection:** `help` · **Updated:** 2026-12-28

Inspect locally approved provider inventory, authorize exact scopes in the user's browser and reconcile connection status before applying cloud changes.

---

## Inspect the approved connection inventory

`inspect_provider_inventory` reads locally approved Google Cloud connections and Compute Engine inventory on an exact online node; instance results are bounded to 100. `inspect_cloud` with list_connections covers locally approved Google Cloud and Cloudflare connections and their available connection_operations. These node-scoped operations require the explicit node ID, not a guessed repository. Credentials remain on the device; no token needs to be pasted into chat.

## Choose the least-privilege enrollment

Where connection_operations permits, `change_cloud` can start or reconnect provider authorization in the user's local browser, cancel pending authorization or disconnect an approved connection. Cloudflare enrollment uses start_cloudflare_connection and a fresh UUID v4 request_id. Select the smallest access_mode: for example pages_read, d1_pages_full, workers_read, storage_read, edge_read, or custom_packs with explicit capability_packs. Broad read_write or platform_full scope is not necessary for every task. An upgrade or refresh request is not the same as user consent and must not be silently broadened.

## Verify consent, target and effective scope

After the user completes browser authorization, use get_provider_connection_status and, for Cloudflare enrollment, get_cloudflare_enrollment_status through `inspect_cloud`. Reuse request_id only for the same exact intent; confirm connection ID, target project/account, `effective_status`, `ready_for_api_calls`, allowed operations, and local D1 grants (`gdp cloud d1-list` / `gdp cloud d1-grant <connection_id> <database_id>`). If authorization is incomplete or `token_expired` is reported, reconnect that exact connection with `change_cloud(operation="reconnect_provider")` instead of guessing. For a cloud mutation, inspect the typed preview and exact approval SHA-256, complete local approval via `gdp cloud review` or `gdp cloud approve`, and apply only the matching intent; then read the corresponding receipt. This is separate from Google Web/Commerce hosted authorization and from Azure VM execution.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- On Windows, Cloudflare and Google Cloud credentials stay DPAPI-protected on your machine; review pending production hashes via `gdp cloud review` or `gdp cloud pending`.
- Verify online node status and connected surfaces from GDP Desktop **Home** or **GDP Web**.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- On macOS Apple Silicon, browser OAuth enrollment and local `gdp cloud review` approvals run against your local Keychain-backed GDP Node without pasting tokens into chat.
- Inspect connected device status and activity receipts in **GDP Web**.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- On Linux `x86_64`, use `gdp cloud pending`, `gdp cloud review --no-browser`, and `gdp cloud d1-grant` over SSH or local terminals while keeping provider tokens on the node.
- Verify fleet reachability and change receipts in **GDP Web**.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
