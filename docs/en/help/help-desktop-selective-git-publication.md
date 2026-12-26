# Publish selected Git changes with GDP

> **Canonical Live Page:** https://methe.tech/help/gdp/publish-selected-git-changes/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/secili-git-degisikliklerini-yayinlamak/](../../tr/help/help-desktop-selective-git-publication.md)  
> **MCP `doc_id`:** `help-desktop-selective-git-publication` · **Collection:** `help` · **Updated:** 2026-12-25

Use selective Git publication through a supported, linked MCP client when only specific paths should go into a commit. Decide explicitly whether that commit should stay local, push to an existing remote, or bootstrap a new private remote.

---

## Review the change in Inspect

1. Select the intended repository tab in GDP Desktop or [GDP Web](https://gdp.methe.tech). Review the working-tree diff for every path you intend to include. A selected path contributes its current file changes, including any other edits to the same file.
2. Apply a proposed patch locally if that is part of your workflow, then inspect the resulting diff. Applying a patch changes the working tree. Publishing is a separate action with its own scope, sensitive-file screening, and policy.

## Check scope and admission

1. In your linked MCP client, select the same device and workspace. When publishing an incoming patch and the connection exposes `probe_git_publication_admission`, use the exact incoming ID and selected paths. This is a read-only Lane and ownership admission check, not a complete Git preflight or a grant of publication authority. Manual changes do not need a fabricated incoming ID.
2. For a push, inspect the current branch, HEAD, configured upstream, and staged changes. GDP captures its own trusted publication snapshot and revalidates it before a Git write. Changes to the branch, files, or policy can affect a later request.

> Standard selective commits accept up to 40 paths. For initial repository publication (first commit in a new repository) or under Hold My Beer policy, the effective path limit scales up to 250 paths while automatic sensitive-file screening continues to block credential files and secret patterns. Check `inspect_limits`, the current workspace policy, and Git remote permissions.

## Choose commit, commit and push, or remote bootstrap

GDP uses a temporary Git index for selective publication. Unrelated staged paths are refused; unrelated unstaged work stays outside the commit. Review the whole diff for each selected file, and do not unstage or discard another person's work just to satisfy admission.

1. Use `request_git_publication` with the reviewed path list and explicitly choose `commit` for a local commit, or `commit_push` for a commit and an ordinary push to the reviewed remote branch. If the branch head or remote has changed, review the diff and rerun preflight before requesting publication again.
2. When a newly initialized local repository has no configured `origin` remote yet, authorized workflows can use the `bootstrap_remote` option to create a private GitHub repository through the host-brokered flow and wire `origin` before pushing—only when explicitly intended and permitted by local policy.

## Verify the recorded result

1. Keep the request ID. Use `inspect_git_publication` to read the recorded status and commit ID. For a `commit_push`, treat the result as remotely confirmed only when `status` is `completed`, `remote_confirmed` is `true`, and `remote_head` equals `commit_head`. A local `commit` does not require remote confirmation.
2. If the request fails or the connection drops, inspect the existing receipt and current branch state before retrying. Check whether a commit exists and whether the remote confirms it.

If `remote_head_changed` is reported, read the exact upstream recovery information. Another worker may already have advanced the local branch. When `sync_upstream` is available and a safe fast-forward is possible, authorize the exact repository, branch, remote, and current local and remote commit IDs. The operation rejects stale heads, divergence, and overlapping local work; it does not stash, reset, commit, push, or force anything. After synchronization, reread the selected files, verify your changes, and request publication against the new snapshot. If another worker already synchronized it, use the verified current state instead of repeating the sync.

Remote confirmation means the commit reached Git. It does not prove CI, a deployment, or a production site accepted the revision. Check the actual target separately.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
