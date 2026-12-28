# GDP with Azure Virtual Machines

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/microsoft/azure-vms  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/microsoft/azure-vms](../../tr/integrations/gdp-with-microsoft-azure-vms.md)  
> **MCP `doc_id`:** `gdp-with-microsoft-azure-vms` · **Collection:** `integrations` · **Updated:** 2026-12-26

Inspect registered Azure VMs in GDP. Review the operation plan, obtain human approval and verify the result on the selected target.

---

**Approved VM operations** — Inspect registered Azure VMs in GDP. Review the operation plan, obtain human approval and verify the result on the selected target.

## Technical Connection Profile

- **Direction:** GDP Node → registered Azure VM
- **Channel:** `Azure Managed Run Command`
- **Authentication:** Registered Azure connection and target permissions
- **Authority:** Allowed target and human approval
- **Key GDP Tools:** `manage_azure_vms`
- **Azure Run Command documentation:** https://learn.microsoft.com/en-us/azure/virtual-machines/run-command-overview (GDP uses Azure Managed Run Command for approved operations.)

## How It Works

### 1. Inspect the target

Read the registered VM details and confirm the intended target.

### 2. Review the risks

Check the target list and risk assessment in the plan.

### 3. Confirm the approval

Confirm the approval matches the proposed operation and target.

### 4. Read the execution result

Check the result and available output by execution ID.

## Step-by-Step Setup

### 1. 1. Check the connection

Confirm the Azure subscription and registered connection.

### 2. 2. Select a registered VM

List authorized targets and inspect the intended VM.

### 3. 3. Review the plan

Check the proposed operation and obtain human approval before execution.

## Example Starter Prompts

- **List registered Azure VMs:** "List the registered Azure VM targets available to this GDP session. Report the target IDs and platforms. Make no changes."
- **Read an execution record:** "Read Azure execution [execution ID]. Report the target, observed state and available output."

## Cross-Tool Handoff Recipes

### Review a VM operation
- **Flow:** Execution ID → Verify → ChatGPT
- Use the execution ID in an authorized session to review the recorded result.

### Compare the result with local code
- **Flow:** Verified result → Approved repository → Codex
- Carry the verified target and result into the approved repository.

## Local Security & Authority Boundaries

- Execution requires an authorized target and human approval. An agent can request approval.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Microsoft.

## Frequently Asked Questions

Azure VM targets, approvals and execution records.

### Which VMs can I inspect?

Targets registered for the authorized Azure connection and visible to the current GDP session.

### Who approves execution?

A human operator approves the specific operation. An agent can request approval.

### How do I verify an execution?

Read the recorded target, status and available output using the execution ID.

### What if the result is still uncertain?

Check the existing execution record and resolve its result before retrying.
