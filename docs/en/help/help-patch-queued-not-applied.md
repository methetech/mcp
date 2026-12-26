# A patch is queued but has not been applied

> **Canonical Live Page:** https://methe.tech/help/gdp/patch-is-queued-but-not-applied/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/patch-kuyruga-alindi-ama-uygulanmadi/](../../tr/help/help-patch-queued-not-applied.md)  
> **MCP `doc_id`:** `help-patch-queued-not-applied` · **Collection:** `help` · **Updated:** 2026-12-06

Open the target repository in GDP Desktop and follow the patch from Incoming Patch Files to the working tree.

---

## Find the queued patch

1. In Inspect, select the repository that received the patch. Check Incoming Patch Files for the proposal.
2. If the client said it was queued, read that as an intake result. Look for a separate apply result before concluding that the files changed.

## Check the repository and apply policy

1. If the patch is waiting, review its files and diff. With manual review enabled, use Apply when you are ready to write the change.
2. If you expected automation, check Auto-Apply for this repository in Inspect. Check Settings under Automation & Execution for the current profile and Emergency Pause All.
3. Keep the current approval policy if you want to apply only this patch manually.

## Check what actually changed

1. Read the apply result in the status bar. Under Uncommitted Changes, open the affected files and compare their diff with the proposed change.
2. If only some files were applied, check which files are still incoming. Read any verification check separately.

## Check before resubmitting

1. If the connector timed out or reported a failure, check both Incoming Patch Files and the current diff first. Preserve the original incoming ID or capability operation ID when returned. Use inspect_operation when available; for a cloud timeout follow the exact node-scoped receipt lookup described in the operation proof guide. A missing result does not prove the submission never happened.
2. Continue with the existing item if it is still waiting. If the status bar reports an apply error, use the rejected-patch guide to diagnose it.

> **Surface:** `desktop` · **Category:** `troubleshooting` · **Source Reviewed:** 2026-12-07
