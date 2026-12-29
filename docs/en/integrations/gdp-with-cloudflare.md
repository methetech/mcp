# GDP with Cloudflare — Pages, D1 & Workers

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/cloudflare  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/cloudflare](../../tr/integrations/gdp-with-cloudflare.md)  
> **MCP `doc_id`:** `gdp-with-cloudflare` · **Collection:** `integrations` · **Updated:** 2026-12-30

Inspect Cloudflare Pages, D1 and Workers through GDP. Preview changes, review production approvals and verify deployment, storage and edge settings.

---

Use GDP to inspect Cloudflare projects, preview changes and verify the result. Keep track of what was requested, approved and actually applied.

Manage deployments in Pages, schema changes in D1 and versions in Workers through a scoped Cloudflare connection on your GDP Node.

## Connection Modes

- Scoped OAuth
- Read & preview
- Local production approval

## Roll back a Pages deployment

### Find the active deployment

Inspect the Pages project. Note the active deployment ID and choose the version you want to return to.

### Preview the rollback

Check the project and target deployment in the preview. Approve that exact request on the GDP device for a production rollback.

### Check what is serving

Read the change receipt, check the active deployment again and open the address users visit.

## Pages ↔ D1 Bridge

Review a Pages project and, when you provide a D1 database ID, see its schema and recovery bookmark alongside project configuration.

- **Pages:** Project, deployments and bindings (`gdp-with-cloudflare-pages`)
- **GDP project inspection:** `audit_project_stack`
- **D1:** Database schema and recovery point (`gdp-with-cloudflare-d1`)

## Product and tool pages

- **Pages** (`gdp-with-cloudflare-pages`): Inspect releases, project settings and bindings. Preview a deploy or rollback. — https://mcp.methe.tech/gdp/with/cloudflare/pages
- **D1** (`gdp-with-cloudflare-d1`): Inspect schemas and migration history. Preview ordered SQL migrations, conditional parameterized D1 mutations, or Time Travel recovery. — https://mcp.methe.tech/gdp/with/cloudflare/d1
- **Workers** (`gdp-with-cloudflare-workers`): Inspect Workers, routes and storage. Preview a version upload or activation. — https://mcp.methe.tech/gdp/with/cloudflare/workers

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Cloudflare.

## Frequently Asked Questions

Cloudflare access and approval in GDP.

### Which Cloudflare products can I use with GDP?

The integration supports Pages, D1, Workers, R2, KV and selected zone, DNS, cache, security and analytics operations. Availability depends on the permissions of your connection.

### Can I connect with read-only permissions?

Yes. Choose read permissions for the Cloudflare products you want to inspect. If you later need to make changes, review and authorize the additional permissions for those operations.

### How do I know the OAuth connection is ready?

After granting access in your browser, check the connection status for the same GDP Node. Once the connection is active, use it to list a resource you expect to see in that Cloudflare account.

### Can I use more than one Cloudflare account?

Yes. List the connections on your GDP Node and select the connection ID for the intended account. If there is only one active Cloudflare Platform connection, GDP can choose it automatically for read operations. Change previews require the connection ID.

### When is local approval required?

Production changes follow exact local SHA-256 approval or your configured Safe Cloud Autopilot lease on the GDP device; destructive and apex/MX/NS DNS actions always require explicit human approval.

### Does a preview change Cloudflare?

A preview records the operation to review. Applying the matching request is a separate action.

### What if I change the target after reviewing a preview?

Generate a new preview for the updated request. The apply call uses the request ID and exact SHA-256 from its matching preview, and any required local approval applies to that exact change.

### What should I check if an operation stops responding?

Look up the change receipt using the original request ID, then read the target resource again to see what Cloudflare reports. Use both results to decide whether any work remains before sending another request.

### Can I purge the cache for selected URLs?

Yes. Preview a URL-scoped purge by supplying the Cloudflare zone and the exact URLs. Review that list before applying the request.
