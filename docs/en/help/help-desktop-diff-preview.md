# Inspect and copy changes in Diff Preview

> **Canonical Live Page:** https://methe.tech/help/gdp/use-gdp-desktop-diff-preview/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-diff-preview-kullanmak/](../../tr/help/help-desktop-diff-preview.md)  
> **MCP `doc_id`:** `help-desktop-diff-preview` · **Updated:** 2026-12-25

Diff Preview follows the selected file rows in Uncommitted Changes or All Files and streams long diffs lazily. A preview or copied fragment is never an applied patch or a Git commit.

---

## Choose the diff scope or browse All Files

In Windows GDP Desktop **Inspect** (and in **[GDP Web](https://gdp.methe.tech)** for macOS, Linux, and remote review), select one or more rows in **Uncommitted Changes** to focus their diff, or choose **Deselect All (Show All Diffs)** to restore the full change view. You can also switch to the **All Files** tree view to inspect clean, unmodified repository source files directly inside Inspect without leaving GDP.

Long diffs and large source files load lazily as you scroll instead of cutting off abruptly, and your Diff Preview zoom level and word-wrap preference persist across sessions. Row selection controls what you preview; it does not narrow a repository-wide Git action by itself.

## Copy the diff context

Right-click **Diff Preview** to copy selected text, **Copy Entire Diff**, **Copy Added Lines (+)**, or **Copy Current Hunk (@@)**. **Export as .patch File...** saves standard unified patch text. Review the copied scope before sharing it—a single hunk may not carry enough surrounding context for a standalone patch.

## Move reviewed text into Patch Input

Use **Send Diff to Patch Input** to load the displayed text into **Patch Input** for editing or verification. Confirm the target repository and the full resulting patch, then run **Run Patch Doctor (Preflight Check)** from the Patch Input context menu before applying.

## Inspect file status and row actions

The file row menu offers **Open in Default Editor**, **Show in Explorer** (or **Show Target in Explorer**), **Copy Relative Path**, and **Copy Full Path**. An incoming patch row also offers **Apply Selected File(s)**.

Keep scope boundaries clear: **Unapply to Incoming** routes through rollback snapshots and may cover more than the highlighted rows, and **Discard Local Changes** can affect broader working-tree state than a preview filter. Always read the operation result and compare the live diff before taking your next action.
