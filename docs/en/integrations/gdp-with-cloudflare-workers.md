# GDP with Cloudflare Workers

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/cloudflare/workers  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/cloudflare/workers](../../tr/integrations/gdp-with-cloudflare-workers.md)  
> **MCP `doc_id`:** `gdp-with-cloudflare-workers` · **Collection:** `integrations` · **Updated:** 2026-12-30

Inspect deployed Workers and their routes. Preview version uploads and activations, and inspect the R2 and KV resources used by the application.

---

**Versions, routes & storage** — Inspect deployed Workers and their routes. Preview version uploads and activations, and inspect the R2 and KV resources used by the application.

## Technical Connection Profile

- **Direction:** GDP Node → Cloudflare
- **Channel:** `Cloudflare API`
- **Authentication:** Cloudflare OAuth and scoped permissions
- **Authority:** Connection policy and exact local approval for production or destructive changes
- **Key GDP Tools:** `inspect_cloudflare_workers_storage`, `manage_cloudflare_workers_storage`
- **Workers documentation:** https://developers.cloudflare.com/workers/ (Cloudflare’s documentation covers the product. The workflow below covers what GDP can inspect and change.)

## How It Works

### 1. Inspect the runtime

Review Worker settings and bindings, then inspect the routes in the relevant Cloudflare zone.

### 2. Review upload and activation

Preview a version upload separately from activating an explicitly selected version.

### 3. Check R2 and KV

List R2 buckets and objects and KV namespaces and keys. Preview supported changes, including bucket creation and updates to specific KV keys.

### 4. Verify the rollout

Read the change receipt and check the active version and target route.

## Step-by-Step Setup

### 1. 1. Choose your GDP Node

Use a connected GDP Node that offers Cloudflare Platform. In your MCP client, start the connection on that node with change_cloud and start_cloudflare_connection.

### 2. 2. Authorize in your browser

Open the authorization link, select the Cloudflare account and grant only the permissions your workflow needs. Confirm the connection settings on the GDP device.

### 3. 3. Start with a read

Check the connection status and inspect the target resource. For a change, review its exact preview and verify the resulting state after apply.

## Example Starter Prompts

- **Inspect a Worker:** "Use GDP to report settings and bindings for Worker [script], and list its routes in [zone ID]. Make no changes."
- **Preview version activation:** "Preview activating version [version ID] for Worker [script]. Show the target and preview receipt, then stop for review."

## Cross-Tool Handoff Recipes

### Check the bound D1 schema
- **Flow:** Worker bindings → Inspect → D1 schema
- Identify the bound database and inspect its schema before approving the version.

### Verify the Pages frontend separately
- **Flow:** Worker version → Verify → Pages deployment
- Check the frontend deployment when it calls a separately deployed Worker.

## Local Security & Authority Boundaries

- Production changes follow exact local SHA-256 approval or your configured Safe Cloud Autopilot lease on the GDP device; destructive and apex/MX/NS DNS actions always require explicit human approval.
- Cloudflare permissions and the node’s connection policy limit the available operations.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Cloudflare.

## Frequently Asked Questions

Worker versions, routes and storage in GDP.

### Does uploading a version activate it?

GDP exposes upload and activation as separate operations. The activation preview identifies the exact version to deploy.

### What can I inspect in R2 and KV?

GDP can list R2 buckets and objects and KV namespaces and keys. The available resources depend on your scoped Cloudflare connection.

### What do I need to upload a Worker version?

Give GDP the Worker name, the approved repository, the path to the built ESM bundle in that repository and its expected SHA-256. The upload preview is tied to that bundle.

### How do I check which Worker handles a route?

List Worker routes for the Cloudflare zone ID and find the matching route pattern. Compare the attached Worker with its deployment information, then check the actual URL if you want to verify what is serving.

### What do I need to change a Worker route?

Preview the change with the Cloudflare zone ID, the route pattern and the target Worker name. Check the route list and the actual URL after applying the change.

### Which storage changes can I preview?

With the necessary permissions, you can preview creating an R2 bucket, creating a KV namespace, or writing or deleting a specific KV key. A KV write can include an expiration period.
