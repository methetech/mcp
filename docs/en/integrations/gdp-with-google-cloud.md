# GDP with Google Cloud

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google/cloud  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google/cloud](../../tr/integrations/gdp-with-google-cloud.md)  
> **MCP `doc_id`:** `gdp-with-google-cloud` · **Collection:** `integrations` · **Updated:** 2026-12-30

Discover multi-project Google Cloud connections, inspect Billing, enabled APIs, ETag-guarded IAM, Compute Engine VMs, Cloud Run, Secret Manager metadata, OAuth brands and Apps Script, and rotate shared secrets on-device without exposing secret values to MCP.

---

**Projects, IAM, Compute, Cloud Run & Secrets** — Discover multi-project Google Cloud connections, inspect Billing, enabled APIs, ETag-guarded IAM, Compute Engine VMs, Cloud Run, Secret Manager metadata, OAuth brands and Apps Script, and rotate shared secrets on-device without exposing secret values to MCP.

## Technical Connection Profile

- **Direction:** GDP Node → Google Cloud
- **Channel:** `GDP Node · Google Cloud API`
- **Authentication:** Scoped Google connection
- **Authority:** Node and project policy · exact approval for changes
- **Key GDP Tools:** `inspect_google_cloud`, `manage_google_cloud`, `inspect_cloud`, `change_cloud`
- **Google Cloud documentation:** https://docs.cloud.google.com/compute/docs/overview (Follow the GDP setup below to try this workflow on your own resource.)

## How It Works

### 1. Inspect the project

Check the connected project, available resource inventory and the billing linkage reported by Google.

### 2. Check the VM

Read its zone and status. For a new instance, inspect supported machine shapes, images and quota before planning.

### 3. Preview the change

Preview creating, starting or stopping a specific instance. Review the request and obtain local approval before applying it.

### 4. Confirm the outcome

Read the change receipt and query Compute Engine again to verify the resulting VM state.

## Step-by-Step Setup

### 1. 1. Choose a Cloud connection

Use an online GDP Node with an approved Google Cloud connection for the project you want to inspect.

### 2. 2. Identify the resource

Discover authenticated local gcloud accounts or select an approved project connection; confirm the exact project ID, IAM role/member, service, or VM zone.

### 3. 3. Run the first inspection

Run discover_local_gcp or get_project_billing / list_enabled_services / list_instances to verify live project state before preparing any preview.

## Example Starter Prompts

- **Inventory the project:** "On my approved GDP Node, list Compute Engine instances for [project]. Show names, zones and current states. Make no changes."
- **Preview a VM start:** "On [connection], preview starting [instance] in [zone]. Show the exact target and the approval receipt, then stop for review."

## Cross-Tool Handoff Recipes

### Check the public site after maintenance
- **Flow:** VM state → Same URL → Performance
- For a web service hosted on the VM, run a separate public URL performance check after verifying the instance.

### Hand off infrastructure findings
- **Flow:** Cloud inspection → GDP checkpoint → Codex
- Keep the verified instance and receipt reference with the task when a configuration or repository change is needed.

## Local Security & Authority Boundaries

- An approved Google Cloud connection on the selected GDP Node limits the project and operations available.
- Review the exact change locally. Check billing and quota separately before creating resources.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Google.

## Frequently Asked Questions

Google Cloud connections, VM changes and verification in GDP.

### Which connection do I use?

Select the approved Google Cloud connection on the online GDP Node for the intended project.

### Can I inspect VMs without changing them?

Yes. List instances through the approved connection and read their reported zone and status.

### Which VM changes can I preview?

The GDP Compute Engine workflow supports previews for creating, starting and stopping an instance.

### Does billing linkage tell me what a VM will cost?

The read shows the project’s billing linkage. Check current cost, credits and quotas separately for the intended machine and region.

### How do I verify a VM change?

Read the change receipt and query the same instance in Compute Engine again.
