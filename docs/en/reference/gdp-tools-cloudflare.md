# GDP Tools: CLOUDFLARE PLATFORM (6 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-cloudflare.md)  
> **MCP `doc_id`:** `gdp-tools-cloudflare` · **Collection:** `reference` · **Updated:** 2026-12-30

6 GDP tools in CLOUDFLARE PLATFORM: inspect_cloudflare_d1_pages, manage_cloudflare_d1_pages, inspect_cloudflare_workers_storage, manage_cloudflare_workers_storage, inspect_cloudflare_edge, manage_cloudflare_edge.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **6 tools** in the **CLOUDFLARE PLATFORM** group of the GDP Tool Atlas.

## inspect_cloudflare_d1_pages

Inspect D1 schema, migrations, readonly SQL batches and Time Travel bookmarks, plus Pages projects, domains, deployments/logs and bindings; preview single-row CAS changes, parameterized conditional D1 SQL mutations (DB-clock & multi-table EXISTS guards), or Pages changes with configurable preview_ttl_seconds (default 24h).

- **Policy Boundary:** Locally approved Cloudflare connection on online node; no writes or secret values.
- **Inputs:** operation, node_id; connection_id, database_id, project_name, request_id, mutation_sql, sql_params, precondition_sql, postcondition_sql, preview_ttl_seconds as applicable.
- **Outputs:** Bounded inventory, stack audit, receipt or SHA-256 preview.
- **Workflow Role:** Audit D1/Pages stack and preview guarded SQL or deployment changes before mutation.
- **How-to guide:** Inspect and manage Cloudflare D1 and Pages (`help-cloudflare-d1-pages`)
- **How-to guide:** Inspect Cloudflare D1 rows, conditional SQL and Pages deployment diagnostics (`help-cloudflare-rows-and-deployment-diagnostics`)
- **How-to guide:** Configure Safe Cloud Autopilot, persistent tokens and bundled approvals (`help-cloudflare-safe-autopilot`)
- **How-to guide:** Run conditional atomic Cloudflare D1 SQL mutations (`help-cloudflare-d1-conditional-sql`)

## manage_cloudflare_d1_pages

Apply approved D1 database creation, repo-fenced migrations, bookmark restore, single-row CAS or conditional parameterized D1 SQL mutations, and Pages project/binding/deployment/domain actions.

- **Policy Boundary:** Exact matching preview SHA-256; follows local SHA-256 approval or scoped Safe Cloud Autopilot policy on the GDP device.
- **Inputs:** operation, node_id, connection_id, request_id, sha256; environment if applicable.
- **Outputs:** Cloud change receipt with affected-row and postcondition verification.
- **Workflow Role:** Preview, approve, apply and reconcile exact change.
- **How-to guide:** Inspect and manage Cloudflare D1 and Pages (`help-cloudflare-d1-pages`)
- **How-to guide:** Inspect Cloudflare D1 rows, conditional SQL and Pages deployment diagnostics (`help-cloudflare-rows-and-deployment-diagnostics`)
- **How-to guide:** Configure Safe Cloud Autopilot, persistent tokens and bundled approvals (`help-cloudflare-safe-autopilot`)
- **How-to guide:** Run conditional atomic Cloudflare D1 SQL mutations (`help-cloudflare-d1-conditional-sql`)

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

Inspect zones, DNS (including RFC 9460 SVCB/HTTPS DNS-AID records), cache, SSL, WAF, redirects, Turnstile sitekeys, analytics and audit logs; run hosted multi-URL AI agent readiness audits (audit_agent_readiness); preview edge changes with configurable preview_ttl_seconds.

- **Policy Boundary:** Locally approved read/preview (audit_agent_readiness runs zero-OAuth over public HTTPS); no secret values.
- **Inputs:** operation, node_id; connection_id, zone_id, target_urls, scan_profile, request_id, preview_ttl_seconds or query filters.
- **Outputs:** Zone health audit, L1-L5 agent readiness audit, bounded metadata or SHA-256 preview hash.
- **Workflow Role:** Assess edge, security, and public AI agent readiness before changes.
- **How-to guide:** Audit and manage Cloudflare DNS, cache and edge rules (`help-cloudflare-edge`)
- **How-to guide:** Configure Safe Cloud Autopilot, persistent tokens and bundled approvals (`help-cloudflare-safe-autopilot`)
- **How-to guide:** Audit Level 1-5 AI agent web readiness and DNS-AID discovery (`help-agent-ready-web-surfaces`)

## manage_cloudflare_edge

Apply reviewed DNS (including SVCB/HTTPS), cache purge/setting, zone setting, WAF, redirect and Turnstile changes.

- **Policy Boundary:** Exact preview SHA-256; follows local SHA-256 approval or scoped Safe Cloud Autopilot policy (apex/MX/NS and destructive writes always require explicit human approval).
- **Inputs:** operation, node_id, connection_id, request_id, sha256; environment if applicable.
- **Outputs:** Cloud change receipt.
- **Workflow Role:** Apply and reconcile the exact approved edge intent.
- **How-to guide:** Audit and manage Cloudflare DNS, cache and edge rules (`help-cloudflare-edge`)
- **How-to guide:** Configure Safe Cloud Autopilot, persistent tokens and bundled approvals (`help-cloudflare-safe-autopilot`)
- **How-to guide:** Audit Level 1-5 AI agent web readiness and DNS-AID discovery (`help-agent-ready-web-surfaces`)
