# Who can act, and how to verify the result

> **Canonical Live Page:** https://methe.tech/help/gdp/gdp-authority-and-evidence/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-yetki-ve-kanit/](../../tr/help/help-authority-and-evidence.md)  
> **MCP `doc_id`:** `help-authority-and-evidence` · **Collection:** `help` · **Updated:** 2026-12-06

A connected client can request work. GDP Desktop evaluates the workspace and local rules. Inspect shows what happened on the computer.

---

## Check the requested action and workspace

Before requesting a change, confirm the device and workspace. In GDP Desktop, review the selected repository and the settings that govern patches and checks. Account access and the list of available tools do not replace local permission.

When exposed by the connection, inspect_authority separates tool visibility, runtime capability, target readiness, policy, consent and downstream availability for one exact tool. Inspecting authority is not granting it. A positive gateway admission decision is not an execution receipt; local fences and policy still apply when the work executes. Review inspect_limits for the applicable connection and execution-class limits instead of treating a catalog entry as unconditional access.

## Read the queue, the diff, and the check separately

1. Look in Incoming Patch Files to see whether the proposal is waiting.
2. Read the apply result and compare the affected paths in Uncommitted Changes and Diff Preview. If only some files were applied, check what remains incoming.
3. Open the check result in the Inspect terminal. Match the command and repository, then read the exit status and output.

> If a connection drops after submitting work, inspect the current queue and diff before repeating the request.

## Choose which work may run automatically

Scoped Autopilot uses explicit repository grants. Hold My Beer changes the default for approved repositories after confirmation. Repository boundaries and blocked command rules still apply.

1. Use the automation guide to review Auto-Apply and Auto-Run. If you need to pause unattended work across repositories, use Emergency Pause All.

> **Surface:** `cross-surface` · **Category:** `reference` · **Source Reviewed:** 2026-12-07
