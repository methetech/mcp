# GDP with Cloudflare D1

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/cloudflare/d1  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/cloudflare/d1](../../tr/integrations/gdp-with-cloudflare-d1.md)  
> **MCP `doc_id`:** `gdp-with-cloudflare-d1` · **Collection:** `integrations` · **Updated:** 2026-12-30

Inspect the D1 schema and migration ledger, preview ordered repository SQL migrations or guarded single-statement D1 mutations (DB-clock, multi-table EXISTS, and CAS preconditions), and review Time Travel recovery.

---

**Schema, migrations, conditional SQL & recovery** — Inspect the D1 schema and migration ledger, preview ordered repository SQL migrations or guarded single-statement D1 mutations (DB-clock, multi-table EXISTS, and CAS preconditions), and review Time Travel recovery.

## Technical Connection Profile

- **Direction:** GDP Node → Cloudflare
- **Channel:** `Cloudflare API`
- **Authentication:** Cloudflare OAuth and scoped permissions
- **Authority:** Connection policy and exact local approval for production or destructive changes
- **Key GDP Tools:** `inspect_cloudflare_d1_pages`, `manage_cloudflare_d1_pages`
- **D1 documentation:** https://developers.cloudflare.com/d1/ (Cloudflare’s documentation covers the product. The workflow below covers what GDP can inspect and change.)

## How It Works

### 1. Inspect schema metadata

Read the selected database’s tables, indexes and relationships before planning a change.

### 2. Review migration history

Compare the migration ledger with the ordered SQL files in your repository.

### 3. Preview recovery

Inspect the current Time Travel bookmark and preview a restore to the exact intended bookmark.

### 4. Recheck the schema

Read the change receipt, then check the resulting schema and the migration ledger.

## Step-by-Step Setup

### 1. 1. Choose your GDP Node

Use a connected GDP Node that offers Cloudflare Platform. In your MCP client, start the connection on that node with change_cloud and start_cloudflare_connection.

### 2. 2. Authorize in your browser

Open the authorization link, select the Cloudflare account and grant only the permissions your workflow needs. Confirm the connection settings on the GDP device.

### 3. 3. Start with a read

Check the connection status and inspect the target resource. For a change, review its exact preview and verify the resulting state after apply.

## Example Starter Prompts

- **Inspect schema and history:** "Use GDP to inspect the schema and migration history for D1 database [database ID]. Report the tables and latest recorded migration without making changes."
- **Preview a migration:** "Preview the ordered SQL migrations [paths] in [repository] for D1 database [database ID]. Report the target and the preview receipt, then stop for review."

## Cross-Tool Handoff Recipes

### Check the Pages environment
- **Flow:** Database ID → Inspect → Pages bindings
- Match the database ID against the Pages binding for the intended environment.

### Coordinate a schema-dependent release
- **Flow:** D1 schema → Verify → Worker version
- Review the Worker version that will use the changed schema.

## Local Security & Authority Boundaries

- Production changes follow exact local SHA-256 approval or your configured Safe Cloud Autopilot lease on the GDP device; destructive and apex/MX/NS DNS actions always require explicit human approval.
- Cloudflare permissions and the node’s connection policy limit the available operations.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Cloudflare.

## Frequently Asked Questions

D1 migration and recovery workflows in GDP.

### Where do migration files come from?

GDP reads the ordered SQL files you select from an approved repository on the target node.

### What does a recovery preview identify?

It identifies the target database and the exact Time Travel bookmark for review before applying the restore.

### Can I inspect one table without changing the database?

Yes. Specify the database ID and the exact table name. GDP can show columns, indexes and foreign keys through schema inspection.

### How do I find which SQL migrations are still pending?

Inspect the migration history for the database. Give GDP the approved repository and migration directory so it can compare the recorded migrations with the SQL files.

### Can I find a Time Travel bookmark for a specific time?

Yes. Give GDP the database ID and an ISO 8601 timestamp. Review the bookmark Cloudflare returns before using it in a restore preview.

### How do I check an interrupted migration?

Look up the original change receipt and request a read-only reconciliation if the migration was interrupted or applied without confirmation. GDP checks the migration ledger, schema counts and Time Travel bookmark before you decide how to proceed.
