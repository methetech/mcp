# Inspect Cloudflare Workers, KV and R2

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-cloudflare-workers-and-storage/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-workers-ve-depolama-yonetimi/](../../tr/help/help-cloudflare-workers-storage.md)  
> **MCP `doc_id`:** `help-cloudflare-workers-storage` · **Collection:** `help` · **Updated:** 2026-12-28

Audit serverless services and storage; preview scoped versions, routes, namespaces, keys and buckets before applying.

---

## Inspect the runtime and inventory first

On the exact online GDP Node with an approved Cloudflare connection, use `inspect_cloudflare_workers_storage`. `audit_runtime_overview` combines Workers, R2 buckets and KV namespaces; optionally inspect a specific Worker and routes. Read Worker metadata, KV key listings and R2 object listings within the reported scope. Listing an object is not proof of its content or permission to modify it.

## Preview and approve a bounded change

Supported previews cover Worker version upload/activation, route upsert, KV namespace creation, KV value put/delete and R2 bucket creation. Use an explicit connection and new UUID v4 request ID. Worker uploads use a repository-fenced bundle and expected file SHA-256; KV writes bind the exact UTF-8 value hash. Inspect the preview and target environment. Use `manage_cloudflare_workers_storage` with the matching request ID and SHA-256 only for the explicitly intended change. Production or destructive actions require local hash approval. Do not confuse uploading a version with activating it.

## Verify runtime and storage separately

Read `get_change_receipt` and the latest Worker metadata/routes, namespace keys or bucket inventory. A successful upload does not show that live traffic uses the new version; verify activation independently. A timeout is not evidence that a write failed. Reconcile the request before any retry. Credentials, arbitrary storage writes and unsupported operations are not implied by this catalog.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
