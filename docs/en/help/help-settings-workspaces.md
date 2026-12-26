# Workspaces and Ignore Rules Settings Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-workspaces-and-ignore-rules/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-calisma-alanlari-ve-yoksayma-kurallari/](../../tr/help/help-settings-workspaces.md)  
> **MCP `doc_id`:** `help-settings-workspaces` · **Collection:** `help` · **Updated:** 2026-12-26

How GDP enforces .gitignore, .gdpignore, approval invariants, and sensitive-file fencing across status reads, patch exports, incoming queues, and ZIP snapshots.

---

## Review enforced workspace invariants

Six settings under **Settings → Workspaces** are marked `Local Security Policy · Pinned` because they represent hard safety invariants that cannot be disabled remotely or by an AI client:

- **`confirm_incoming_apply`** — *Global Incoming Patch Confirmation Invariant* (`Local Security Policy · Pinned`, default: `Always On Globally`). Every incoming patch requires explicit operator review unless you separately opt a specific repository into a scoped Auto-Apply grant under **Settings → Automation**.
- **`workspace.approval_invariant`** — *Folder Registration != Unrestricted Write Authority* (`Local Security Policy · Pinned`, default: `Enforced`). Approving a Git worktree or project folder grants bounded read inspection first; file writes, patch applies, and terminal runs remain separately gated.
- **`patch_respect_gitignore`** — *Respect `.gitignore` for exported patch context* (`Local Security Policy · Pinned`, default: `Enforced (On)`). Excludes `.gitignore` build outputs and dependency trees when gathering diffs or context packs.
- **`patch_respect_gdpignore`** — *Respect `.gdpignore` for exported patch context* (`Local Security Policy · Pinned`, default: `Enforced (On)`). Honors repository-local `.gdpignore` rules during read-only inspection and patch context export.
- **`zip_respect_gitignore`** — *Respect `.gitignore` in ZIP repository snapshots* (`Local Security Policy · Pinned`, default: `Enforced (On)`). Keeps build artifacts and `node_modules` out of exported workspace ZIP archives.
- **`zip_respect_gdpignore`** — *Respect `.gdpignore` in ZIP repository snapshots* (`Local Security Policy · Pinned`, default: `Enforced (On)`). Excludes `.gdpignore`-matched files from exported ZIP snapshots.

## Customize status and incoming ignore filters

Four switches under **Settings → Workspaces** are user-configurable (`Cloud Sync v1`) so you can decide whether ignored paths appear in status summaries or incoming patch queues:

- **`status_respect_gitignore`** — *Respect `.gitignore` during git status checks* (`Cloud Sync v1`, default: `On`). Filters `.gitignore` build artifacts from read-only repository status listings.
- **`status_respect_gdpignore`** — *Respect `.gdpignore` during git status checks* (`Cloud Sync v1`, default: `On`). Filters `.gdpignore` exclusions when inspecting working-tree modifications.
- **`incoming_respect_gitignore`** — *Hide incoming targets ignored by `.gitignore`* (`Cloud Sync v1`, default: `Off`). Enable this if you want incoming patch entries targeting `.gitignore` paths hidden from the review queue; leave it off if you prefer to inspect and reject unexpected targets explicitly.
- **`incoming_respect_gdpignore`** — *Hide incoming targets ignored by `.gdpignore`* (`Cloud Sync v1`, default: `Off`). Filters incoming patch targets matching local `.gdpignore` exclusions.

> Leaving `incoming_respect_gitignore` and `incoming_respect_gdpignore` **Off** makes it immediately obvious when an AI client accidentally proposes edits to generated build files or private paths.

## Understand protected files and PathFence rules

Even when a repository has an active Auto-Apply grant or Hold My Beer enabled, GDP Node enforces a fail-closed `PathFence` on every read and write:

- **Blocked path escapes:** Absolute paths, Windows drive/UNC prefixes, `..` traversal, control characters, `.git` internals, symlinks, and NTFS junctions/reparse points are rejected (while benign Windows Cloud Files / OneDrive on-demand placeholders remain supported).
- **Protected write control files:** Patches are never allowed to mutate `.gdpignore`, `.gitattributes`, or `.gitmodules` through automated flows so an untrusted diff cannot weaken ignore rules or Git hooks.
- **Built-in sensitive file protection:** Secret files such as `.env`, `.env.*`, `.dev.vars`, `id_rsa`, `id_ed25519`, `credentials.json`, `secrets.json`, `.npmrc`, `.netrc`, `kubeconfig`, `terraform.tfstate`, and private key extensions (`.pem`, `.key`, `.pfx`, `.p12`, `.kdbx`) are fenced automatically by `path_fence.py`.

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-26
