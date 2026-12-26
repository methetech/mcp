# Work with multiple repositories in Inspect

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-repository-tabs-in-gdp-desktop/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-depo-sekmelerini-yonetmek/](../../tr/help/help-desktop-repository-tabs.md)  
> **MCP `doc_id`:** `help-desktop-repository-tabs` · **Collection:** `help` · **Updated:** 2026-12-25

In Windows GDP Desktop, closing a live repository tab can remove its approval after confirmation; on macOS and Linux, manage workspaces from the Menu Bar, System Tray, CLI, or GDP Web. Repository files always remain on disk.

---

## Open and find repository tabs

On Windows GDP Desktop, select **+** on the Inspect repository tab strip to approve a Git repository root (or a regular folder before `git init`). When many repositories are open, use the **tab dropdown**, **Ctrl+K** quick switcher, or the **hold-to-scroll navigation arrows** on the tab bar to jump directly to the workspace you need. Inside any open repository tab, switch between **Uncommitted Changes** and **All Files** to inspect modified diffs or browse clean files.

On macOS and Linux, add repositories via the Menu Bar or System Tray (**Add Workspace**), `gdp repo approve <path>`, or **[GDP Web](https://gdp.methe.tech)**, and switch active repositories directly inside GDP Web.

## Switch and reorder tabs

Click any tab—or drag tabs, including **edge-drag scrolling** when your tab bar overflows—to reorder repositories smoothly. Inspect preserves each repository's view, zoom, and terminal state. Copy or save any unsaved **Patch Input** text before switching, and confirm the repository name and diff after switching tabs. A connected MCP client maintains its own selected workspace separately.

## Close or remove a repository deliberately

In Windows GDP Desktop, closing a live repository tab opens **Remove Approved Repository**. Confirm only if you intend to revoke GDP's approval for that folder—files on disk are never deleted. Cancel if you only meant to switch tabs.

On macOS and Linux, remove an approved folder from the Menu Bar / System Tray, with `gdp repo remove <path>`, or from **[GDP Web](https://gdp.methe.tech)**. Always check the confirmation prompt and verify your remaining approved workspaces afterward rather than assuming approval state from a closed window.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Switch repositories instantly in GDP Desktop using the top tab strip, `Ctrl+PgUp`/`Ctrl+PgDn`, `Ctrl+K` quick switcher, or right-click tab context menu.
- Swipe right to see the synchronized repository switcher bar in GDP Web Inspect (`Ctrl+K`).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Add or remove approved repositories via the macOS Menu Bar (or `gdp repo approve` / `gdp repo remove`), then jump between them in GDP Web using the top repo tabs or `⌘K`.
- Each repository keeps its own stable `repo_id` regardless of tab order.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Manage approved workspaces via System Tray or `gdp repo approve` / `gdp repo remove`, then switch repositories visually in GDP Web with the top strip or `Ctrl+K`.
- Tab state and uncommitted file lists stay responsive across multi-repo switches.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
