# GDP Tools: CLOUD & INFRASTRUCTURE BRIDGES (6 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-cloud.md)  
> **MCP `doc_id`:** `gdp-tools-cloud` · **Collection:** `reference` · **Updated:** 2026-12-30

6 GDP tools in CLOUD & INFRASTRUCTURE BRIDGES: inspect_cloud, change_cloud, inspect_provider_inventory, manage_azure_vms, inspect_google_cloud, manage_google_cloud.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **6 tools** in the **CLOUD & INFRASTRUCTURE BRIDGES** group of the GDP Tool Atlas.

## inspect_cloud

Reads locally approved Google Cloud or Cloudflare connections on an online GDP Node, including D1 schemas, bounded row queries, and VM/project change previews.

- **Policy Boundary:** Read-only cloud inspection bound to local connection grants; D1 queries are capped to 50 rows and credentials stay on your device.
- **Inputs:** Optional: action (list_connections, get_provider_connection_status, query_d1_rows, preview_vm_change, preview_project_change), connection_id, columns, change, command.
- **Outputs:** Approved connection states, bounded D1 schema/rows, or SHA-256 approval preview hashes for cloud changes.
- **Workflow Role:** Inspects live Cloudflare D1 or GCP infrastructure and produces exact SHA-256 previews before any cloud mutation.
- **How-to guide:** Connect, persist and scope cloud providers on a GDP Node (`help-cloud-provider-connections`)
- **How-to guide:** Inspect and manage Google Cloud Compute Engine VMs (`help-google-cloud-compute`)
- **How-to guide:** Inspect Cloudflare D1 rows, conditional SQL and Pages deployment diagnostics (`help-cloudflare-rows-and-deployment-diagnostics`)
- **How-to guide:** Configure Safe Cloud Autopilot, persistent tokens and bundled approvals (`help-cloudflare-safe-autopilot`)

## change_cloud

Starts or disconnects locally approved cloud OAuth connections or submits SHA-256-approved Google Cloud VM and project changes.

- **Policy Boundary:** Requires prior inspect_cloud preview and local operator approval matching the exact change SHA-256; never self-authorizes cloud writes.
- **Inputs:** Optional: action, connection_id, authorization_request_id, access_mode, change, command.
- **Outputs:** OAuth handoff state or durable cloud-change receipt ID for reconciliation.
- **Workflow Role:** Executes audited, human-approved cloud infrastructure changes with deterministic receipt tracking.
- **How-to guide:** Connect, persist and scope cloud providers on a GDP Node (`help-cloud-provider-connections`)
- **How-to guide:** Inspect and manage Google Cloud Compute Engine VMs (`help-google-cloud-compute`)
- **How-to guide:** Inspect Cloudflare D1 rows, conditional SQL and Pages deployment diagnostics (`help-cloudflare-rows-and-deployment-diagnostics`)
- **How-to guide:** Configure Safe Cloud Autopilot, persistent tokens and bundled approvals (`help-cloudflare-safe-autopilot`)

## inspect_provider_inventory

Reads locally approved Google Cloud connections and Compute Engine VM instance status (up to 100 instances) on a specified online GDP Node.

- **Policy Boundary:** Read-only inventory with no workspace required; connection grants stay local and provider credentials never leave the machine.
- **Inputs:** Optional: node_id, connection_id, operation, zone, instance.
- **Outputs:** Bounded inventory of up to 100 Compute Engine instances, zones, and live status metadata.
- **Workflow Role:** Checks live GCP fleet health and instance inventory directly from an AI client.
- **How-to guide:** Connect, persist and scope cloud providers on a GDP Node (`help-cloud-provider-connections`)
- **How-to guide:** Inspect and manage Google Cloud Compute Engine VMs (`help-google-cloud-compute`)

## manage_azure_vms

Action-discriminated Azure Execution Bridge for allowlisted VM inventory, R0-R5 risk planning, approval requests, Managed Run Command execution, and reconciliation.

- **Policy Boundary:** Requires allowlisted targets and human approval references; human-only grant_approval is strictly rejected via agent MCP calls (HTTP 403).
- **Inputs:** Required: action (list_connections, list_targets, inspect_target, plan_execution, request_approval, submit_execution, reconcile_execution, get_execution_output, etc.). Optional: approval_ref, command_profile, description, actor.
- **Outputs:** VM inventory, R0-R5 preflight risk plan, approval request ticket, execution receipt, or streamed command output.
- **Workflow Role:** Brings the same plan → approve → execute → reconcile discipline from local Git repos to production Azure VM fleets.
- **How-to guide:** Plan and verify Azure VM execution (`help-azure-vm-execution`)

## inspect_google_cloud

Discovers authenticated local gcloud accounts and GCP projects on an online GDP Node; inspects project billing, enabled APIs, IAM policies, service accounts, Cloud Run services, Secret Manager metadata (names only), OAuth brands, and Apps Script projects; or previews Google Cloud and cross-provider secret rotation changes.

- **Policy Boundary:** Read-only inspection and zero-write preview; never exposes plaintext secret values to MCP and binds previews to a configurable preview_ttl_seconds (default 86400s).
- **Inputs:** Required: operation, node_id. Optional: connection_id, request_id, project_id, account, service, role, member, secret_id, script_id, preview_ttl_seconds, gcp_secret_target, cloudflare_pages_target, apps_script_target.
- **Outputs:** GCP project/account inventory, billing/IAM/service/Cloud Run/Secret Manager/OAuth/Apps Script metadata, change receipts, or 64-hex approval SHA-256 preview.
- **Workflow Role:** Audits multi-project Google Cloud Console state and prepares SHA-256-bound IAM, API, Apps Script, or secret-rotation plans before execution.
- **How-to guide:** Connect, persist and scope cloud providers on a GDP Node (`help-cloud-provider-connections`)
- **How-to guide:** Manage Google Cloud Console projects, IAM, Apps Script and on-device secret rotation (`help-google-cloud-console-and-secrets`)

## manage_google_cloud

Applies a previously previewed Google Cloud change on an online GDP Node using its exact approval SHA-256 (project enrollment, API enable/disable, ETag-guarded IAM bindings, Secret Manager containers, on-device CSPRNG cross-provider secret rotation across GCP, Cloudflare Pages, and Apps Script, or Apps Script file updates), or opens an allowlisted Console screen locally.

- **Policy Boundary:** Requires exact preview request_id and SHA-256 approval under local device policy; secret values are generated or entered exclusively on-device and never transit MCP.
- **Inputs:** Required: operation, node_id (plus request_id and sha256 for apply_*, or screen for open_console_deep_link). Optional: connection_id, environment, project_id.
- **Outputs:** Verified Google Cloud change receipt, cross-provider secret version metadata receipt, or local browser deep-link launch status.
- **Workflow Role:** Executes audited GCP Console, IAM, Apps Script, and zero-leak cross-provider secret rotations safely from the user’s GDP Node.
- **How-to guide:** Connect, persist and scope cloud providers on a GDP Node (`help-cloud-provider-connections`)
- **How-to guide:** Manage Google Cloud Console projects, IAM, Apps Script and on-device secret rotation (`help-google-cloud-console-and-secrets`)
