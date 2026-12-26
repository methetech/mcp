# Review and verify your first change in GDP Desktop

> **Canonical Live Page:** https://methe.tech/help/gdp/understand-gdp-desktop/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktopi-anlamak/](../../tr/help/help-desktop.md)  
> **MCP `doc_id`:** `help-desktop` · **Collection:** `help` · **Updated:** 2026-12-25

Use a scratch Git repository to go from a one-line patch to a verified local change. Local work works without a Me the Tech account.

---

## Prepare a practice workspace

Start GDP Desktop and open **Inspect** (or, on macOS and Linux, start GDP Node, approve the folder from the Menu Bar, System Tray, or `gdp repo approve`, and open [GDP Web](https://gdp.methe.tech)). Use a scratch Git repository with a clean working tree—or even a fresh folder before initializing Git. In its first commit, put one line, `GDP Desktop practice`, in a root-level `README.md` and save it with a final line break.

On Windows, select **+** on the repository tab strip and choose **Add Workspace Folder**. Select the repository root, approve only that folder, and confirm the new tab is active before continuing. On the **Home** screen, choose **Continue without Account** if you only want local work—no Me the Tech account is required for local patch review and verification.

## Review and apply the patch in Inspect

This patch changes only `README.md`. Copy the diff below, including the file headers.

~~~diff
diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -1 +1 @@
-GDP Desktop practice
+GDP Desktop practice complete
~~~

Paste the diff into **Patch Input** in the selected repository tab. Right-click **Patch Input** and choose **Run Patch Doctor (Preflight Check)** to read the diagnostic result. Patch Doctor validates the diff without writing to disk. After reviewing the diff and target, use **Apply** in the **Incoming Patch Files** header. Your active automation profile and incoming-apply settings determine whether an explicit confirmation prompt appears.

## Verify the workspace and the check result

Select `README.md` in **Uncommitted Changes** and read **Diff Preview** (you can also switch to **All Files** to browse clean repository files directly). It should show the original line replaced by `GDP Desktop practice complete`. In the Inspect terminal, enter `git diff --check` and choose **Run**. Review the result for this run; a passing whitespace check exits cleanly even with empty command output.

Keep the diff and check result separate. The diff confirms the expected edit is present. The check confirms Git found no whitespace errors in the changes it inspected. If Apply or the check reports an error, read that exact result before retrying.

## Check for GDP updates

In native Windows GDP Desktop, open **Home** and check the **Updates** card (your installed version also appears in the bottom-left sidebar footer). Use **Check for Updates** to compare your installed package with the latest published release and open Microsoft Store when offered. On macOS and Linux, use **Check for Updates** in the Menu Bar or System Tray, or run `gdp update check`. After updating, reopen GDP and verify the installed version.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
