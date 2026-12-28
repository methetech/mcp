# GDP with WSL2

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/microsoft/wsl2  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/microsoft/wsl2](../../tr/integrations/gdp-with-microsoft-wsl2.md)  
> **MCP `doc_id`:** `gdp-with-microsoft-wsl2` · **Collection:** `integrations` · **Updated:** 2026-12-26

Use GDP on Windows to run permitted WSL2 checks. The local operator sets the repository, distribution, non-root user and allowed operations.

---

**Repository-scoped verification** — Use GDP on Windows to run permitted WSL2 checks. The local operator sets the repository, distribution, non-root user and allowed operations.

## Technical Connection Profile

- **Direction:** Windows GDP Node → local WSL2
- **Channel:** `host_wsl_broker_v1`
- **Authentication:** Repository grant for a distribution and non-root user
- **Authority:** Local operator and repository policy
- **Key GDP Tools:** `gdp wsl-broker`, `submit_suggested_checks`
- **Microsoft WSL documentation:** https://learn.microsoft.com/en-us/windows/wsl/basic-commands (GDP checks use the repository’s approved WSL2 broker scope.)

## How It Works

### 1. Confirm the repository scope

Identify the approved Windows repository and read its WSL2 broker grant.

### 2. Check WSL2 readiness

Inspect the distribution status using a permitted check.

### 3. Run a reviewed check

Use a reviewed repository script only within its explicit grant.

### 4. Verify the result

Confirm the reported backend and exit code in the GDP record.

## Step-by-Step Setup

### 1. 1. Confirm the Windows device

Check the installed WSL2 distribution and non-root user.

### 2. 2. Confirm the broker grant

Check whether the selected repository has a grant for that distribution and user.

### 3. 3. Run a read-only check

Use a permitted distribution check and read its recorded result.

## Example Starter Prompts

- **Check WSL2 readiness:** "For [repository] on the selected Windows GDP device, check the WSL2 broker status. Report the approved distribution and user."
- **Read a WSL2 check result:** "Read GDP check [check ID] and report the execution backend, exit code and observed distribution."

## Cross-Tool Handoff Recipes

### Review a check in its repository
- **Flow:** WSL2 check → Approved repository → Codex
- Use the check ID and recorded output in the same approved repository.

### Summarize a verification result
- **Flow:** Check ID → Verify → ChatGPT
- Use the recorded backend and exit code to describe the result.

## Local Security & Authority Boundaries

- The broker uses an explicit repository grant for permitted non-root operations. Distribution administration is blocked.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Microsoft.

## Frequently Asked Questions

Repository-scoped WSL2 checks on Windows.

### What does a WSL2 grant cover?

An approved repository, a distribution, a non-root user and a set of permitted operations.

### Who manages the grant?

The operator of the Windows GDP device manages the grant locally.

### How do I verify the backend?

Check the result record for host_wsl_broker_v1 and read the exit code.

### Which scripts can I use?

Reviewed scripts inside the approved repository, when explicitly listed in the grant.
