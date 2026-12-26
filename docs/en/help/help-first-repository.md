# Open your first repository in GDP

> **Canonical Live Page:** https://methe.tech/help/gdp/open-and-target-your-first-repository/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ilk-repositoryyi-acma-ve-hedefleme/](../../tr/help/help-first-repository.md)  
> **MCP `doc_id`:** `help-first-repository` · **Collection:** `help` · **Updated:** 2026-12-25

Approve only the intended repository root on your device and verify the active tab or remote client target separately before making changes.

---

## Approve a repository or project folder

- **Windows (GDP Desktop):** Open **Inspect**, select **+** next to the repository tabs, and choose **Add Workspace Folder**. Select the root of the Git repository (or a regular project folder before initializing Git), approve only that folder, and verify the new tab name along with **Uncommitted Changes** and **All Files**.
- **macOS & Linux (GDP Node):** Choose **Add Workspace** from the native Menu Bar or System Tray, run `gdp repo approve <path>` in your terminal, or add and remove approved folders directly inside **[GDP Web](https://gdp.methe.tech)**.

> For your first run, choose a scratch repository. Always approve the exact project root rather than a broad parent folder containing unrelated repositories.

## Confirm the target before requesting work

1. Inside GDP Desktop or GDP Web, confirm the intended repository tab is active before pasting a diff, applying a patch, or running a terminal command.
2. From a connected AI client, call `list_gdp_nodes` and `list_repos`, then select the exact device and repository explicitly before asking for edits or checks.

## Recheck the target when you switch projects

Switching tabs changes your local view, but a connected AI client tracks its own active device and repository selection. Whenever you switch projects, close or reopen a workspace, or change devices, confirm the active target again before submitting work.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Click **Add Repository...** on Home or **`+`** (`Ctrl+O`) in Inspect to approve a local Git repository and assign its stable `repo_id`.
- Once approved in GDP Desktop, the same repository appears immediately in GDP Web Inspect (swipe right above).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Approve your first local folder from the macOS Menu Bar (**Depo Ekle / Add Repository...**) or via Terminal (`gdp repo approve /path/to/repo`).
- Open GDP Web Inspect (`gdp.methe.tech/inspect`) to browse uncommitted files, diffs, and incoming patches for that repository.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Approve a local repository via System Tray or CLI (`gdp repo approve /path/to/repo`) and confirm with `gdp repo list`.
- Switch to GDP Web Inspect (`gdp.methe.tech/inspect`) to review diffs, stage selective commits, and inspect patches visually.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
