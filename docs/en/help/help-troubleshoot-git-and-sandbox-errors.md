# Troubleshoot Sandbox, PathFence, and Git Errors

> **Canonical Live Page:** https://methe.tech/help/gdp/troubleshoot-sandbox-and-git-errors/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/sandbox-ve-git-hatalarini-gidermek/](../../tr/help/help-troubleshoot-git-and-sandbox-errors.md)  
> **MCP `doc_id`:** `help-troubleshoot-git-and-sandbox-errors` · **Collection:** `help` · **Updated:** 2026-12-30

Exact causes and verified fixes for Wsl/E_ACCESSDENIED (4294967295), invalid_argv0, bubblewrap probe failures, PathFence blocks, hunk mismatches, and blocked Git push/publish checks.

---

## Fix Windows PSEC, WSL2, and Linux/macOS sandbox errors

GDP never masks a kernel-sandbox refusal as a generic command failure. Read the exact backend tag and error phase in the check receipt:

- **`Wsl/E_ACCESSDENIED` (exit `4294967295`) on `windows_psec_v1`:** Windows blocks AppContainer processes from reaching the WSL2 COM/ALPC service. Do not weaken your global isolation profile; instead grant narrow, non-root repo access via `gdp wsl-broker grant --repo <id|path> --distro <name> --user <linux-user>` and verify the check runs under `host_wsl_broker_v1`.
- **`Kernel sandbox refused launch (phase=invalid_argv0)`:** Happens when a shell builtin (such as `clear`, `cd`, `dir`, or shell pipelines `&&` / `|`) is passed directly instead of a real executable binary. GDP executes bounded, shell-free binaries directly; use explicit executable commands (for example `git status`, `npm test`, `pytest`) or clear the terminal lane with `Ctrl+L` / `gdp checks clear`.
- **`bubblewrap (bwrap) not installed` or `unprivileged user namespaces disabled` (Linux):** Install `bubblewrap` through your package manager and verify `/proc/sys/kernel/unprivileged_userns_clone` allows user namespaces, or deliberately select `native_guarded` inside unprivileged container environments.
- **`LOCAL_POLICY_DENIED` or `network_required` blocked:** Verify **Emergency Pause** is off, the command prefix is not in **Blocked Commands**, and if the command requires internet access (for example package downloads), confirm `automation.sandbox_allow_network` is enabled and `fortress` isolation is not active.
- **Native `workerd`, Miniflare, Wrangler, or `esbuild` SQLite tests inside `windows_psec_v1`:** Update to GDP `1.0.13.0+`, which provisions a scoped virtual drive root and a short AppContainer-writable scratch temp path automatically so local Cloudflare Workers/Pages D1 test suites execute inside Kernel PSEC without weakening parent-directory isolation. If a custom test runner hardcodes an unapproved host temp folder outside `%TEMP%`, point its temp flag to a repo-relative scratch directory.

## Resolve PathFence and protected-file rejections

When a file read, staged asset, or incoming patch fails with a `PathFence` error before touching disk, check these exact causes:

- **Blocked sensitive file or extension:** Files matching `.env`, `.env.*`, `.dev.vars`, `id_rsa`, `credentials.json`, `.npmrc`, `kubeconfig`, or private key extensions (`.pem`, `.key`, `.pfx`, `.p12`, `.kdbx`) are fenced automatically and cannot be read or patched remotely.
- **Protected Git/GDP control file:** Automated patches are never permitted to modify `.gdpignore`, `.gitattributes`, or `.gitmodules`. Edit those control files manually in your local editor.
- **Path traversal, symlink, or NTFS junction blocked:** Relative paths containing `..`, absolute paths, Windows drive/UNC prefixes, symlinks, or NTFS mount points outside the approved worktree root are rejected fail-closed. Keep every target inside the approved repository root.
- **`.gdpignore` exclusion:** Confirm the file is not matched by a rule inside your repository’s `.gdpignore`.

## Recover from Git patch, hunk, and publication errors

When a patch or selective Git publication fails preflight validation, inspect the exact error instead of retrying blindly:

- **`Hunk #N failed` / context mismatch (`patch_rejected`):** The target file changed on disk after the diff was generated (for example from a manual edit or another commit). Read the current file state via `read_file`, regenerate a clean unified diff against the live working tree, and verify with **Patch Doctor** (`git apply --check`) before applying.
- **`blocked_by_profile` on `git push` or `request_git_publication`:** Non-force `git push` and unattended selective publication require **Hold My Beer** (`hold_my_beer`) or explicit local operator confirmation. Destructive commands (`git push --force`, `git reset --hard`, `git clean -fdx`) remain permanently blocked under every profile.
- **Dirty working tree or staged-index collision during selective publish:** Check `git status` in Inspect or via `gdp repo status`, make sure your exact intended `paths` match modified files without overlapping unrelated uncommitted edits, and verify `probe_git_publication_admission` before calling `request_git_publication`.
- **`gateway_result_timeout`:** A remote call timed out waiting for the relay response, which does **not** prove the local command failed or stopped. Always call `inspect_operation` or `gdp checks list` to reconcile live local state before retrying any mutating action.

> **Surface:** `cross-surface` · **Category:** `troubleshooting` · **Source Reviewed:** 2026-12-30
