# GDP Tools: CLOUDFLARE PLATFORM (6 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-cloudflare.md)  
> **MCP `doc_id`:** `gdp-tools-cloudflare` · **Collection:** `reference` · **Updated:** 2026-12-26

6 GDP tools in CLOUDFLARE PLATFORM: inspect_cloudflare_d1_pages, manage_cloudflare_d1_pages, inspect_cloudflare_workers_storage, manage_cloudflare_workers_storage, inspect_cloudflare_edge, manage_cloudflare_edge.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **6 tools** in the **CLOUDFLARE PLATFORM** group of the GDP Tool Atlas.

## inspect_cloudflare_d1_pages

Inspect D1 schema, migrations and Time Travel bookmarks, Pages projects, domains and bindings; preview changes and read receipts.

- **Policy Boundary:** Locally approved Cloudflare connection on online node; no writes or secret values.
- **Inputs:** operation, node_id; connection_id, database_id, project_name, request_id as applicable.
- **Outputs:** Bounded inventory, stack audit, receipt or SHA-256 preview.
- **Workflow Role:** Audit D1/Pages stack before mutation.
- **How-to guide:** Inspect and manage Cloudflare D1 and Pages (`help-cloudflare-d1-pages`)
- **How-to guide:** Inspect Cloudflare D1 rows and Pages deployment diagnostics (`help-cloudflare-rows-and-deployment-diagnostics`)

## manage_cloudflare_d1_pages

Apply approved D1 database creation, repo-fenced migrations, bookmark restore, Pages project/binding/deployment/domain actions.

- **Policy Boundary:** Exact matching preview SHA-256; production and destructive actions require explicit local SHA-256 approval.
- **Inputs:** operation, node_id, connection_id, request_id, sha256; environment if applicable.
- **Outputs:** Cloud change receipt.
- **Workflow Role:** Preview, approve, apply and reconcile exact change.
- **How-to guide:** Inspect and manage Cloudflare D1 and Pages (`help-cloudflare-d1-pages`)

## inspect_cloudflare_workers_storage

Inspect Workers, routes, KV namespaces/keys and R2 buckets/objects; audit runtime, preview changes and read receipts.

- **Policy Boundary:** Read-only or preview under local Cloudflare connection grants.
- **Inputs:** operation, node_id; connection_id, script_name, namespace_id, bucket_name or request_id.
- **Outputs:** Runtime inventory, bounded audit, receipt or SHA-256 preview.
- **Workflow Role:** Inspect live runtime topology before changes.
- **How-to guide:** Inspect Cloudflare Workers, KV and R2 (`help-cloudflare-workers-storage`)

## manage_cloudflare_workers_storage

Apply previewed Worker version upload/activation, route upserts, KV namespace/key changes and R2 bucket creation.

- **Policy Boundary:** Exact preview SHA-256; local production/destructive approval.
- **Inputs:** operation, node_id, connection_id, request_id, sha256; operation-specific value.
- **Outputs:** Cloud change receipt.
- **Workflow Role:** Apply a reviewed runtime or storage change.
- **How-to guide:** Inspect Cloudflare Workers, KV and R2 (`help-cloudflare-workers-storage`)

## inspect_cloudflare_edge

Inspect zones, DNS, cache, SSL, WAF, redirects, Turnstile sitekeys, analytics and audit logs; preview edge changes.

- **Policy Boundary:** Locally approved read/preview; no secret values.
- **Inputs:** operation, node_id; connection_id, zone_id, request_id or query filters.
- **Outputs:** Zone health audit, bounded metadata or preview hash.
- **Workflow Role:** Assess edge and security configuration before changes.
- **How-to guide:** Audit and manage Cloudflare DNS, cache and edge (`help-cloudflare-edge`)

## manage_cloudflare_edge

Apply reviewed DNS, cache, zone, WAF, redirect and Turnstile changes.

- **Policy Boundary:** Exact preview SHA-256; apex/MX/NS, production and destructive writes require explicit local approval.
- **Inputs:** operation, node_id, connection_id, request_id, sha256; environment if applicable.
- **Outputs:** Cloud change receipt.
- **Workflow Role:** Apply and reconcile the exact approved edge intent.
- **How-to guide:** Audit and manage Cloudflare DNS, cache and edge (`help-cloudflare-edge`)
