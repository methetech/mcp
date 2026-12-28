# Inspect Cloudflare D1 rows and Pages deployment diagnostics

> **Canonical Live Page:** https://methe.tech/help/gdp/verify-cloudflare-d1-rows-and-pages-deployments/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-d1-satirlari-ve-pages-dagitimlarini-dogrulama/](../../tr/help/help-cloudflare-rows-and-deployment-diagnostics.md)  
> **MCP `doc_id`:** `help-cloudflare-rows-and-deployment-diagnostics` · **Collection:** `help` · **Updated:** 2026-12-28

Use bounded row reads, compare-and-swap row previews and approved production deployment diagnostics without replaying uncertain writes.

---

## Inspect the approved table before reading data

Use `inspect_cloud` with the exact approved node and Cloudflare connection. list_d1_databases and inspect_d1_schema establish the database and schema. query_d1_rows returns at most 50 rows of locally approved table/columns, up to 16 selected columns and four equality filters. This bounded read does not authorize arbitrary SQL or exposure of private customer data. For broader SELECT inspection, use the separately scoped `inspect_cloudflare_d1_pages` contract.

## Preview one row change and verify compare-and-swap

The generic provider tool exposes preview_d1_row_change for one exact primary-key insert, update or delete. Supply a new UUID v4 request_id, exact approved table/key, values for insert/update and expected current values for update/delete. Review the projected effect and hash. Use `change_cloud` apply_d1_row_change with the same inputs and exact SHA-256 only after local approval. The compare-and-swap precondition protects against stale row values; it is not a general migration or bulk-write capability. Read get_d1_row_receipt and current row state before deciding if recovery is needed.

## Inspect deployment evidence and live serving separately

For an approved Pages project, list_pages_deployments, get_pages_deployment, get_pages_deployment_logs and get_pages_binding_inventory provide bounded production metadata and filtered build diagnostics. Binding metadata is not secret values. Match the exact deployment ID and current project; a successful provider deployment does not establish that the intended public URL serves the expected content. Verify public serving independently and do not replay a timed-out row write or deployment.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
