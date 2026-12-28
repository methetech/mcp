# GDP with Microsoft — GitHub, Azure Virtual Machines and WSL2

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/microsoft  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/microsoft](../../tr/integrations/gdp-with-microsoft.md)  
> **MCP `doc_id`:** `gdp-with-microsoft` · **Collection:** `integrations` · **Updated:** 2026-12-26

Publish selected changes to GitHub, inspect approved Azure VMs and run scoped WSL2 checks through GDP.

---

Publish reviewed changes to GitHub, inspect approved Azure VMs and run authorized WSL2 checks on Windows.

GitHub publishing, Azure VM operations and WSL2 verification through GDP.

## Connection Modes

- Local Git credentials
- Registered Azure targets
- Repository-scoped WSL2

## What you can do with Microsoft products in GDP

### Publish selected Git changes

Review the diff and tests, select the exact files to publish to GitHub and verify the remote commit.

### Plan an Azure VM operation

Inspect an authorized target, review the plan and confirm the result after an approved operation.

### Run a WSL2 check

Use the repository’s WSL2 broker grant for an allowed check and confirm the execution backend in the result.

## Product and tool pages

- **GitHub** (`gdp-with-microsoft-github`): Review exact paths, publish selected Git changes and verify the remote commit. — https://mcp.methe.tech/gdp/with/microsoft/github
- **Azure Virtual Machines** (`gdp-with-microsoft-azure-vms`): Inspect authorized VM targets and verify approved operations. — https://mcp.methe.tech/gdp/with/microsoft/azure-vms
- **WSL2** (`gdp-with-microsoft-wsl2`): Run permitted WSL2 checks in a GDP-approved Windows repository. — https://mcp.methe.tech/gdp/with/microsoft/wsl2

> GDP is an independent product by Me the Tech. Microsoft and GitHub are trademarks of their respective owners.

## Frequently Asked Questions

Microsoft products you can use with GDP.

### Which Microsoft products can I use through GDP?

Use GitHub to publish reviewed changes, Azure Virtual Machines for authorized target operations, and WSL2 for scoped checks on a Windows GDP device.

### Who authorizes Azure VM operations?

A human operator must approve the specific plan before execution. The Azure connection also needs permission for the target.

### Does a WSL2 grant apply to all repositories?

The grant belongs to a specific approved repository, distribution and non-root user.

### Whose permissions control a push?

GDP checks the repository’s local publication policy. GitHub checks whether the local Git credentials can write to the target remote and branch.

### How do I confirm the publication?

Read the GDP publication receipt and compare its verified remote HEAD with your intended commit.
