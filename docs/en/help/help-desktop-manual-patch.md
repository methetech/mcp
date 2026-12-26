# Edit and apply a patch in GDP Desktop

> **Canonical Live Page:** https://methe.tech/help/gdp/edit-a-patch-in-gdp-desktop/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktopta-yamayi-duzenlemek/](../../tr/help/help-desktop-manual-patch.md)  
> **MCP `doc_id`:** `help-desktop-manual-patch` · **Collection:** `help` · **Updated:** 2026-12-07

Patch Input is the editable incoming-patch panel. Paste or browse a patch, inspect the target and use Apply only after reviewing the current content.

---

## Open Patch Input in the right repository

Select the target repository tab in Inspect. Use Paste or Browse to load a supported patch. Review the file paths and current text. In the native Windows workbench, selecting incoming rows can show the selected diff fragments in Patch Input; deselect rows to review the full incoming content. Copy any unsaved edits you need before changing selection.

## Review and preflight the diff

Use the Patch Input context menu's Run Patch Doctor (Preflight Check) to inspect the current diff before applying it. Read the result. Patch Doctor does not write repository files.

The native text menu also offers Paste & Replace All, Format & Clean Diff (Strip Fences), Save Edited Patch and Lock Diff Headers or Unlock Diff Headers when applicable. Saving an edited patch updates the review item, not the working tree. Formatting a diff does not repair stale file content.

## Apply or reject the current incoming patch

Review the exact repository, patch and selection. Use Apply for the reviewed patch or Apply Selected File(s) for selected incoming paths. Reject updates the queue item; it does not roll back work already applied. Review Apply All and Reject All separately when several items are queued.

If you want manual review, check Auto-Apply and the effective automation profile before relying on a confirmation prompt.

## Recheck the patch base before retrying

If Patch Doctor or Apply reports a mismatch, refresh repository state, read the affected file and compare the hunk with the current contents. Retry only after addressing the cause. Verify the resulting diff and checks separately.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
