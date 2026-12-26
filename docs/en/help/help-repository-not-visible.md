# GDP cannot see my repository

> **Canonical Live Page:** https://methe.tech/help/gdp/gdp-cant-see-my-repository/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-repositorymi-goremiyor/](../../tr/help/help-repository-not-visible.md)  
> **MCP `doc_id`:** `help-repository-not-visible` · **Collection:** `help` · **Updated:** 2026-12-25

Separate an unapproved local repository from a remote client targeting a different device or workspace.

---

## Confirm the local GDP node is running and linked

1. On **Windows**, open GDP Desktop on the machine that holds the repository and inspect **Home → Health & Diagnostics** (Core, Node, and Transport status) and **Home → Account**.
2. On **macOS** or **Linux**, check the native Menu Bar or System Tray indicator, or run `gdp doctor` and `gdp status` in your terminal. For remote MCP access, confirm you signed in with the same Me the Tech account used by your AI client.

## Approve the repository on that device

1. On **Windows**, open **Inspect**, select **+** beside the repository tabs, choose **Add Workspace Folder**, select the intended Git repository root (or project folder), and confirm the new tab appears.
2. On **macOS** or **Linux**, add the folder from the Menu Bar / System Tray (**Add Workspace**), run `gdp repo approve <path>` in your terminal, or manage approved folders from **[GDP Web](https://gdp.methe.tech)**. A folder open in VS Code or another editor does not appear in GDP until you explicitly approve it.

## Refresh the remote workspace list

1. In your connected AI client (or GDP Web), refresh tool discovery, list the available nodes (`list_gdp_nodes`) and repositories (`list_repos`), and explicitly select the exact device and repository workspace.
2. Repeat this step after switching devices, adding a new folder, or restarting GDP Node if the active target looks stale.

## Check the target before changing files

1. Compare the device name and repository path selected in your AI client against the approved workspace shown in Inspect or GDP Web.
2. Start with a read-only `git_status` check. If the repository is still missing, confirm the node heartbeat is fresh, you selected the right device ID, and the folder is still approved. Never submit a patch until the intended workspace is confirmed visible.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Confirm two things locally: (1) Home shows **Node: Running** and **Connected**, and (2) the target repository is approved as a tab in **Inspect**.
- Swipe right to check in GDP Web Devices that your AI client selected the exact Windows node hosting that repository.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Verify the macOS Menu Bar shows Online and run `gdp repo list` to confirm the folder is approved on this Mac.
- Check GDP Web **Devices** to ensure your AI conversation targeted your `MacBook` node rather than another linked machine.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Run `gdp status` and `gdp repo list` (approve missing folders via `gdp repo approve <path>`) and confirm `systemd --user` is active.
- Inspect GDP Web **Devices** to confirm the Linux node is Online and reports the expected approved workspace count.

> **Surface:** `desktop` · **Category:** `troubleshooting` · **Source Reviewed:** 2026-12-07
