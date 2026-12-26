# Apply selected files from an incoming patch

> **Canonical Live Page:** https://methe.tech/help/gdp/apply-selected-patch-paths-and-recover-them/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/selected-patch-pathlerini-uygulamak-ve-geri-almak/](../../tr/help/help-selected-patch-recovery.md)  
> **MCP `doc_id`:** `help-selected-patch-recovery` · **Collection:** `help` · **Updated:** 2026-12-07

A selected apply affects part of a patch. The native rollback action can affect more than the currently selected rows.

---

## Select and apply the intended paths

In Inspect, select the intended repository and incoming patch. In Incoming Patch Files, select the files you want to apply and review their diff. Right-click and choose Apply Selected File(s) in the native Windows shell.

## Inspect the files that remain incoming

Check Uncommitted Changes for applied paths and Incoming Patch Files for paths still waiting. Continue with the remaining files only after confirming the current diff and queue.

## Check the scope before moving files back

In the native shell, Unapply to Incoming routes to a rollback action. Review which patch or snapshot the action will affect; the affected files may extend beyond the selected local rows. Preserve later edits and use the rollback guide when the scope is unclear.

Other Desktop builds can expose a reverse-patch action for a selected fragment. Do not treat these two behaviors as interchangeable or use a broader rollback to undo exactly one file without first verifying the scope.

## Verify the part you actually applied

Run a check covering the applied files and read its result separately. A full-patch check can remain waiting after partial application.

When prove_patch is available, it looks for matching durable full-apply evidence and patch-linked verification for the exact incoming ID and content hash. A successful selected-file check does not prove the full patch landed.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
