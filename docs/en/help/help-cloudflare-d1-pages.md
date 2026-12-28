# Inspect and manage Cloudflare D1 and Pages

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-cloudflare-d1-and-pages/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-d1-ve-pages-yonetimi/](../../tr/help/help-cloudflare-d1-pages.md)  
> **MCP `doc_id`:** `help-cloudflare-d1-pages` · **Collection:** `help` · **Updated:** 2026-12-28

Audit your Pages project and D1 database, inspect schema and migration state, then preview and approve bounded changes.

---

## Bind the connection and audit the stack

On an online GDP Node, discover `inspect_cloudflare_d1_pages` and `manage_cloudflare_d1_pages`. Use only a locally approved Cloudflare Platform connection; supply the exact `node_id` and connection ID (one active connection can resolve automatically for ordinary reads). With `audit_project_stack`, specify the exact Pages project and optionally its D1 database ID. Inspect project configuration, custom domains, D1 inventory, schema, migration ledger and Time Travel bookmark.

Use `query_d1_readonly` for one SELECT or WITH … SELECT, including aggregates. Writes, DDL, PRAGMA and system tables are rejected. Secret binding names may appear, never their values. If a database requires an explicit local D1 grant or an expired OAuth session needs renewal, check `gdp cloud d1-list`, grant the exact database locally with `gdp cloud d1-grant <connection_id> <database_id>`, or run `change_cloud` with `reconnect_provider` for the reported `connection_id`.

## Preview a database or deployment change

Use the matching `preview_*` operation on the inspect tool: database creation, ordered repository-fenced SQL migrations, Time Travel restore, Pages project creation, binding updates, deployment trigger/rollback or domain addition. Use a fresh UUID v4 `request_id` and explicit connection. Inspect the proposed environment, exact target, SQL files or binding changes and returned SHA-256. For existing Wrangler-managed D1 databases whose `d1_migrations` table uses `(id, name, applied_at)` without a `sha256` column, preview inspects and preserves the legacy ledger schema (`wrangler_legacy_no_sha256`) without altering existing migration history and reports `checksum_verification_supported: false` honestly; incompatible custom ledgers fail closed at preview time. Do not substitute an arbitrary SQL write or put tokens into the chat.

For an intended effect, approve the exact SHA-256 locally using `gdp cloud review` (local loopback approval UI) or `gdp cloud pending` / `gdp cloud approve <request_id> --sha256 <hash>`, then pass the same request ID and SHA-256 to the matching apply operation on `manage_cloudflare_d1_pages`. Production and destructive changes require explicit local hash approval; a preview alone never changes the provider. A rollback or deployment is a real external effect, not merely a Git patch.

## Verify the effect and recover safely

Read `get_change_receipt` for the same request, plus fresh provider schema, migration ledger, bookmark or deployment/configuration evidence. For an interrupted or applied-unverified migration, use receipt reconciliation to verify the ledger, schema counts and bookmark without replaying SQL. Do not rerun a timed-out migration blindly. If access or provider state is uncertain, stop at the preview and explain the missing evidence.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
