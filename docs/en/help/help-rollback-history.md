# Undo an applied GDP patch in Inspect

> **Canonical Live Page:** https://methe.tech/help/gdp/use-gdp-rollback-history/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-geri-alma-gecmisini-kullanmak/](../../tr/help/help-rollback-history.md)  
> **MCP `doc_id`:** `help-rollback-history` · **Collection:** `help` · **Updated:** 2026-12-06

An Inspect rollback can return files covered by a GDP patch to their pre-apply state. Review later edits in those files before you use it.

---

## Check what rollback can restore

GDP captures a pre-apply snapshot for files covered by a patch. A restore can replace the current contents of those files, and a file introduced by the patch may be removed. In the current local rollback implementation, when a recorded post-apply SHA-256 is available, a normal restore checks it against the current file before restoring. Unsafe targets and concurrent changes can cause refusal.

If concurrent_modification is reported, read the affected paths and preserve later work. Do not force the restore merely to make an error disappear. Use an explicit, reviewed corrective diff when only part of the current changes should be reversed.

> A snapshot covers the recorded patch files. Keep a separate copy of any later edits you need to preserve.

## Check the patch and target before rolling back

1. Open Inspect and select the intended repository. Review current changes and confirm which applied patch you want to undo.
2. If the selected patch has applied files, the rollback control can reverse those files. Otherwise the control can fall back to the latest available snapshot. If you cannot tell which operation it will affect, stop and inspect the current diff first.
3. When the target and scope are correct, use the control whose tooltip says Restore pre-apply rollback snapshot. Read the result in the status bar.

## Verify the restored files

1. Review Uncommitted Changes and the diff for the affected files. Confirm later work you wanted to keep is still present.
2. Check Incoming Patch Files. A reverted patch may be available for review again. Decide whether you want to review or reject it before applying anything. A local snapshot restore does not revert a remote Git commit or roll back a deployment; verify those targets separately if the change was already published.

> Use GDP rollback for an applied GDP patch. Discard operates on local Git changes and can have a broader effect.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
