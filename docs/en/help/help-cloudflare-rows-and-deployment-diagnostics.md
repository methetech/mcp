# Inspect Cloudflare D1 rows, conditional SQL and Pages deployment diagnostics

> **Canonical Live Page:** https://methe.tech/help/gdp/verify-cloudflare-d1-rows-and-pages-deployments/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-d1-satirlari-ve-pages-dagitimlarini-dogrulama/](../../tr/help/help-cloudflare-rows-and-deployment-diagnostics.md)  
> **MCP `doc_id`:** `help-cloudflare-rows-and-deployment-diagnostics` · **Collection:** `help` · **Updated:** 2026-12-30

Use bounded row reads, compare-and-swap row or conditional SQL previews and approved production deployment diagnostics without replaying uncertain writes.

---

## Inspect the approved table before reading data

Use `inspect_cloud` or `inspect_cloudflare_d1_pages` with the exact approved node and Cloudflare connection. `list_d1_databases` and `inspect_d1_schema` establish the database UUID, columns, indexes, and keys. On `inspect_cloud`, `query_d1_rows` returns at most 50 rows of locally approved table/columns (up to 16 selected columns and four equality filters); on `inspect_cloudflare_d1_pages`, `query_d1_readonly` supports parameterized `SELECT` / `WITH … SELECT` aggregates or batches of up to 4 read-only queries in one call. Neither read surface permits writes, DDL, `PRAGMA`, or secret exposure.

## Preview single-row CAS or conditional parameterized SQL changes

For single-key mutations, `preview_d1_row_change` (available on both `inspect_cloud` and `inspect_cloudflare_d1_pages`) previews one primary-key or unique-key `insert`, `update`, or `delete` with compare-and-swap `expected` current column values and a local `127.0.0.1` diff review. When atomic multi-table conditions, database-clock checks (`datetime('now')` / epoch comparisons), or `INSERT … SELECT WHERE NOT EXISTS` guards are required without falling back to raw Wrangler CLI, use `inspect_cloudflare_d1_pages` (`preview_d1_conditional_sql`) with positional `sql_params`, optional `precondition_sql` / `postcondition_sql`, and `expected_changes_min` / `expected_changes_max`. Apply via `manage_cloudflare_d1_pages` (`apply_d1_row_change` or `apply_d1_conditional_sql`) with the exact `request_id` and 64-hex `sha256`. A query that writes zero rows when a guard fails returns `PRECONDITION_UNMET` rather than a false write receipt; inspect `get_change_receipt` and live row state before retrying.

## Inspect deployment evidence and live serving separately

For an approved Pages project, `list_pages_deployments`, `get_pages_deployment`, `get_pages_deployment_logs` (on `inspect_cloudflare_d1_pages` or `inspect_cloud`), and `get_pages_binding_inventory` provide bounded production deployment commit hashes, stage statuses, filtered build logs, and binding names (never secret values). Match the exact `deployment_id` and `source_commit`; a completed Cloudflare deployment stage does not prove that custom-domain CDN caches or live routes serve the expected payload. Verify the public HTTPS URL independently and never replay an ambiguous row write or deployment blindly.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
