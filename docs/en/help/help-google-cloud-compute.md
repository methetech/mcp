# Inspect and manage Google Cloud Compute and project resources

> **Canonical Live Page:** https://methe.tech/help/gdp/inspect-and-manage-google-cloud-compute/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/google-cloud-compute-inceleme-ve-yonetim/](../../tr/help/help-google-cloud-compute.md)  
> **MCP `doc_id`:** `help-google-cloud-compute` · **Collection:** `help` · **Updated:** 2026-12-28

Read VM resources, quota, billing linkage and images; preview exact Compute or project changes and verify receipts without cost assumptions.

---

## Inspect the exact Google Cloud project and policy

On an online node with a locally approved Google Cloud connection, use `inspect_provider_inventory` or `inspect_cloud` for list_instances and get_instance. Inspect machine types, regional quotas, nested virtualization policy, service status, billing linkage, supported public image resolution and resource lists (disks, snapshots, networks and subnets). Choose the exact zone, VM and resource identifiers. Linked billing does not prove Free Trial eligibility, credit balance or zero card spend; cost and quota must be independently checked before authorizing a change.

## Preview and authorize Compute or project changes

Use preview_vm_change for create_instance, start_instance or stop_instance. Creation requires an exact public image name (not just a family), machine type, subnet and disk size; review provisioning model and cost. Use preview_project_change for the declared service/organization-policy, disk, snapshot, network and deletion operations, or bounded configured guest actions. These are external effects with potentially material safety or cost consequences, not Git operations.

Use `change_cloud` with the matching apply_vm_change or apply_project_change and exact preview SHA-256 only after local approval. Keep the same request ID for the same intent. Never infer approval from billing linkage or a successful preview.

## Verify provider and guest effects independently

Read get_vm_change_receipt or get_project_change_receipt, then fresh resource state. Configured guest operations include bounded run_guest_command, open_guest_rdp and small guest file upload/download, subject to the exact enrolled target and local approval; opening an RDP client is not proof of an interactive connection. Do not treat provider acceptance as guest script or service success. Reconcile uncertain outcomes and do not repeat an unresolved mutation.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
