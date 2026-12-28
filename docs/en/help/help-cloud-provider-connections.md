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

After the user completes browser authorization, use get_provider_connection_status and, for Cloudflare enrollment, get_cloudflare_enrollment_status through `inspect_cloud`. Reuse request_id only for the same exact intent; confirm connection ID, target project/account, allowed operations and local policy. If authorization is incomplete or expired, stop and reconcile. For a cloud mutation, inspect the typed preview and exact approval SHA-256, obtain local approval and apply only the matching intent; then read the corresponding receipt. This is separate from Google Web/Commerce hosted authorization and from Azure VM execution.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
