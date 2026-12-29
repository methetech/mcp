# Inspect and manage Google Cloud Compute Engine VMs

> **Canonical Live Page:** https://methe.tech/help/gdp/inspect-and-manage-google-cloud-compute/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/google-cloud-compute-inceleme-ve-yonetim/](../../tr/help/help-google-cloud-compute.md)  
> **MCP `doc_id`:** `help-google-cloud-compute` · **Collection:** `help` · **Updated:** 2026-12-30

Inspect Compute Engine fleets, machine types, disks and quotas, preview SHA-256-bound VM or project changes, and verify provider and guest effects independently.

---

## Inspect Compute Engine inventory and cost boundaries

On an online GDP Node, use `inspect_provider_inventory` or `inspect_cloud` (`list_instances`, `get_instance`) with your approved Google Cloud connection to inspect Compute Engine VM fleets, machine types, regional quotas, nested virtualization policy, public images, disks, snapshots, networks, and subnets. For multi-project `gcloud` discovery, Billing, IAM, Cloud Run, Secret Manager metadata, Apps Script, and on-device cross-provider secret rotation, use the dedicated **Google Cloud Console & Secret Rotation** guide (`inspect_google_cloud` / `manage_google_cloud`). Linked billing never proves Free Trial eligibility, credit balance, or zero card spend; confirm quota and cost independently before authorizing changes.

## Preview and authorize VM or project infrastructure changes

Use `inspect_cloud` (`preview_vm_change`, `preview_project_change`) with a fresh UUID v4 `request_id` (and optional `preview_ttl_seconds`, default `86400`s / 24 hours) to generate a target-bound 64-hex SHA-256 approval digest before mutating VMs, disks, snapshots, or networks. Review the exact target on the local `127.0.0.1` approval screen (pending Cloudflare and GCP previews can be approved together via `gdp cloud review`) and apply via `change_cloud` (`apply_vm_change`, `apply_project_change`) with the matching `request_id` and `sha256`.

## Verify guest and provider effects independently

Read `get_vm_change_receipt` or `get_project_change_receipt` on `inspect_cloud`, then re-read live instance state. Configured Compute guest operations (`run_guest_command`, `open_guest_rdp`, bounded guest file transfers) remain subject to the exact enrolled VM target and local approval; launching an RDP client or receiving an API `200` is not proof that a guest service is healthy. Reconcile interrupted operations via their exact `request_id` before retrying any mutation.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
