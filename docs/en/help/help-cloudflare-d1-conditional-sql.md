# Run conditional atomic Cloudflare D1 SQL mutations

> **Canonical Live Page:** https://methe.tech/help/gdp/conditional-d1-sql-mutations/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/kosullu-d1-sql-degisiklikleri/](../../tr/help/help-cloudflare-d1-conditional-sql.md)  
> **MCP `doc_id`:** `help-cloudflare-d1-conditional-sql` · **Collection:** `help` · **Updated:** 2026-12-30

Preview and apply parameterized single-statement D1 INSERT, UPDATE and DELETE queries with DB-clock guards, multi-table EXISTS, just-in-time preconditions and zero-row protection.

---

## Design a guarded parameterized DML statement

When single-key compare-and-swap (`preview_d1_row_change`) is not enough—such as atomic `INSERT … SELECT WHERE NOT EXISTS`, database-clock lease or expiry checks (`datetime('now')` / `unixepoch()`), or cross-table invariant guards—use `inspect_cloudflare_d1_pages(operation="preview_d1_conditional_sql")` and `manage_cloudflare_d1_pages(operation="apply_d1_conditional_sql")` instead of falling back to raw Wrangler CLI SQL.

Each preview admits exactly **one** parameterized DML statement (`INSERT`, `UPDATE`, `DELETE`, or `WITH … DML` with positional `?` bindings in `sql_params`) targeting an approved D1 `database_id`. Multi-statement scripts, DDL (`CREATE`/`ALTER`/`DROP`), `PRAGMA`, `ATTACH`, and system table writes are rejected fail-closed.

## Preview preconditions, row bounds and automatic Time Travel bookmarks

Pass a fresh UUID v4 `request_id` (and optional `preview_ttl_seconds`, default `86400`s / 24 hours) along with:

- **`precondition_sql` / `precondition_params`**: Optional read-only `SELECT` evaluated both at preview time and just-in-time immediately before executing the write, preventing stale approvals from mutating drifted state.
- **`postcondition_sql` / `postcondition_params`**: Optional read-only verification query executed right after the mutation and recorded in the receipt.
- **`expected_changes_min` / `expected_changes_max`**: Tight affected-row bounds (default minimum `1`) so a guard clause that matches zero rows cannot slip past as a silent success.

Before mutating data, GDP captures a pre-change D1 **Time Travel bookmark** and returns a target-bound 64-hex SHA-256 digest for local `127.0.0.1` review (`gdp cloud review` / `gdp cloud approve`).

## Verify outcomes and handle PRECONDITION_UNMET cleanly

Apply using `manage_cloudflare_d1_pages(operation="apply_d1_conditional_sql")` with the exact `request_id` and `sha256`, then inspect `get_change_receipt`. If the just-in-time precondition fails or the database writes fewer rows than `expected_changes_min` (for example, an already-claimed slot or expired time window), GDP classifies the receipt explicitly as **`PRECONDITION_UNMET`** rather than returning a misleading success. Never blindly replay an ambiguous or timed-out write; read `get_change_receipt` and fresh `query_d1_readonly` rows first, and use the recorded Time Travel bookmark if rollback is required.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
