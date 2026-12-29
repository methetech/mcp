# Connect, persist and scope cloud providers on a GDP Node

> **Canonical Live Page:** https://methe.tech/help/gdp/connect-and-scope-cloud-providers/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/bulut-saglayicilarini-baglama-ve-kapsamlandirma/](../../tr/help/help-cloud-provider-connections.md)  
> **MCP `doc_id`:** `help-cloud-provider-connections` · **Collection:** `help` · **Updated:** 2026-12-30

Inspect approved Cloudflare and Google Cloud connections, enroll scoped OAuth or persistent DPAPI API tokens, and configure 24h preview TTLs, bundle approvals and Safe Cloud Autopilot.

---

## Inspect the approved connection inventory

`inspect_provider_inventory` reads locally approved Google Cloud connections and Compute Engine inventory on an exact online node (bounded to 100 instances), while `inspect_google_cloud(operation="discover_local_gcp")` discovers authenticated local `gcloud` accounts and accessible GCP projects for multi-project enrollment. `inspect_cloud(operation="list_connections")` lists approved Google Cloud and Cloudflare connections and their permitted `connection_operations`. All credentials remain sealed on your local device; never paste API tokens or secrets into chat.

## Choose least-privilege OAuth or persistent local token enrollment

Where `connection_operations` permits, `change_cloud` starts or reconnects provider authorization in your local browser, cancels pending authorization, or disconnects an approved connection. Cloudflare OAuth enrollment (`start_cloudflare_connection` with a fresh UUID v4 `request_id`) uses a 30-minute window and narrow `access_mode` presets (`pages_read`, `d1_pages_full`, `workers_read`, `storage_read`, `edge_read`, or `custom_packs`). For long-running sessions where short-lived OAuth tokens expire without refresh tokens, enroll a scoped Cloudflare API token locally via `gdp cloud token-connect` (DPAPI / Keychain / Secret Service sealed).

## Verify consent, grants and autopilot controls

After enrollment, confirm `effective_status`, `ready_for_api_calls`, allowed operations, and local D1 grants (`gdp cloud d1-list` / `gdp cloud d1-grant <connection_id> <database_id>`) via `inspect_cloud`. If an OAuth token expires mid-task, refresh that exact connection with `change_cloud(operation="reconnect_provider")`. For 24h–7d `preview_ttl_seconds`, bundled `127.0.0.1` approvals (`gdp cloud approve --all-pending`), and timed **Safe Cloud Autopilot** leases, see the dedicated **Cloudflare Safe Autopilot and Approvals** guide.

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

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
