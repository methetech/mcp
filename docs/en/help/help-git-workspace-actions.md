# Use Git actions in GDP Desktop

> **Canonical Live Page:** https://methe.tech/help/gdp/use-git-actions-in-gdp-desktop/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-git-islemlerini-kullanmak/](../../tr/help/help-git-workspace-actions.md)  
> **MCP `doc_id`:** `help-git-workspace-actions` · **Collection:** `help` · **Updated:** 2026-12-07

Native Inspect Commit and Push can include changes across the repository. A highlighted file does not narrow the Git action.

---

## Check what Commit will include

In the native Windows workbench, select the intended repository and review staged, unstaged and new files. The Commit button stages repository-wide changes before creating a commit. Selecting one row in Uncommitted Changes does not limit that action to the row.

For a narrower commit, use your Git client or the supported selective Git publication workflow. Review every intended path and preserve other workers' changes.

## Choose Commit or Push

Commit records changes locally. Push attempts to stage and commit repository changes and then runs an ordinary Git push. It is not a push-only action. Verify the branch, upstream and staged scope before requesting it.

Read the commit and push results separately: a push can succeed without creating a new commit, and a failed push can leave a local commit. A Git push does not prove CI or production success.

## Check the branch before Pull

The native workbench requests a fast-forward-only pull. Review local changes, the current branch and its upstream before pulling. If Git refuses, read the error and reconcile the worktree or branch before retrying.

## Use Discard only for changes you mean to lose

In the native workbench, Discard Local Changes restores tracked working-tree files from the Git index and removes untracked files. A highlighted row does not limit this scope. Other Desktop builds may restore tracked files from HEAD instead. Read the confirmation and preserve any work you need before proceeding.

Use the separate GDP rollback workflow for an applied GDP patch. After either operation, inspect the resulting diff.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
