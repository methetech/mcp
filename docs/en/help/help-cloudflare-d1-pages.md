# Inspect and manage Cloudflare D1 and Pages

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-cloudflare-d1-and-pages/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-d1-ve-pages-yonetimi/](../../tr/help/help-cloudflare-d1-pages.md)  
> **MCP `doc_id`:** `help-cloudflare-d1-pages` · **Collection:** `help` · **Updated:** 2026-12-30

Audit Pages projects and D1 schemas, run batched read-only SQL, and preview or apply migrations, conditional D1 SQL mutations, local-only secrets and Pages deployments.

---

## Bind the connection and audit the stack

On an online GDP Node, use `inspect_cloudflare_d1_pages` and `manage_cloudflare_d1_pages` with a locally approved Cloudflare Platform connection (a single active connection auto-resolves for reads). Call `audit_project_stack` with the exact Pages `project_name` and optional D1 `database_id` to inspect project settings, recent deployments, custom domains, D1 inventory, schema, migration ledger, and Time Travel bookmark in one call—or inspect rollout logs via `list_pages_deployments`, `get_pages_deployment`, and `get_pages_deployment_logs`.

Use `query_d1_readonly` for a single parameterized `SELECT` / `WITH … SELECT` (`sql` + `bind_values`) or batch 1 to 4 read-only queries in one round trip via `queries`. Writes, DDL, `PRAGMA`, and system tables are rejected, and secret bindings expose variable names only. Manage local D1 grants via `gdp cloud d1-list` / `gdp cloud d1-grant <connection_id> <database_id>`.

## Preview a database, binding or deployment change

Generate a hash-bound plan on `inspect_cloudflare_d1_pages` using a fresh UUID v4 `request_id` (and optional `preview_ttl_seconds`, default `86400`s / 24h): `preview_d1_create_database`, `preview_d1_apply_migrations` (preserving legacy Wrangler `(id, name, applied_at)` ledgers cleanly), `preview_d1_restore_bookmark`, `preview_d1_row_change`, `preview_d1_conditional_sql` (see the dedicated **Conditional D1 SQL Mutations** guide for DB-clock guards and preconditions), `preview_pages_create_project`, `preview_pages_update_bindings` (`delete_env_vars` and local-only `local_secret_var_names`), `preview_pages_trigger_deployment`, `preview_pages_rollback_deployment`, or `preview_pages_add_domain`.

Secret values listed in `local_secret_var_names` never enter chat or MCP: GDP collects them exclusively in the local `127.0.0.1` review UI (or rotates shared secrets on-device via `manage_google_cloud`), seals them with DPAPI, transmits them directly to Cloudflare on apply, and purges the local copy immediately. Apply through `manage_cloudflare_d1_pages` with the matching `request_id` and `sha256`, either after local review or under an active **Safe Cloud Autopilot** lease for reversible non-secret changes.

## Verify the effect and recover safely

Read `get_change_receipt` for the exact `request_id`, then verify live schema, row state, Time Travel bookmark, or serving Pages URL independently. For interrupted D1 migrations, pass `reconcile=true` on `get_change_receipt` to verify the migration ledger, schema counts, and bookmark without replaying SQL.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
