# Plan and verify Azure VM execution

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-authorized-azure-vms/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/yetkili-azure-sanal-makineleri-yonetme/](../../tr/help/help-azure-vm-execution.md)  
> **MCP `doc_id`:** `help-azure-vm-execution` · **Collection:** `help` · **Updated:** 2026-12-28

Discover allowlisted virtual machines, plan commands, obtain human approval when required, and reconcile execution receipts.

---

## Discover the authorized Azure target

When available, `manage_azure_vms` exposes the Azure Execution Bridge via its action-discriminated contract. Use `list_connections`, `list_targets` and `inspect_target` to confirm the exact connection, subscription, resource group, OS and logical VM target. An online GDP device and appropriate Azure permissions are necessary for connected execution. Registering a connection or target is a separate mutation; it does not grant arbitrary subscription access.

## Plan the command and ask for human approval

Use `plan_execution` for a bounded script or command and its risk classification (R0–R5). Check the target, guest user, command profile, timeout and expected receipt markers. If approval is required, use `request_approval` and wait for the human operator; `grant_approval` is human-only and rejected for agents. Use the required `approval_ref` for R2+ runs and a unique idempotency key. A plan or approval request is not a VM run.

## Execute and reconcile the real outcome

Use `submit_execution` for the approved target or `execute_on_targets` for an explicitly authorized fleet; inspect parallelism and the failure strategy (including canary or rolling batches) before execution. Check `get_execution` and paged `get_execution_output` for exact execution IDs and expected markers. Use `reconcile_execution` for uncertain results before considering `retry_execution`. A queued run or a successful request is not proof that the intended guest effect occurred. Verify the actual VM state and never broaden the target or repeat a possibly completed mutation automatically.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
