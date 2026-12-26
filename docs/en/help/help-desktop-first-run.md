# Start GDP for the first time

> **Canonical Live Page:** https://methe.tech/help/gdp/start-gdp-desktop-for-the-first-time/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-ilk-acilis/](../../tr/help/help-desktop-first-run.md)  
> **MCP `doc_id`:** `help-desktop-first-run` · **Collection:** `help` · **Updated:** 2026-12-25

Start with a local repository or folder and a read-only status check; signing in links your Windows, macOS, or Linux node to GDP Web and remote AI clients.

---

## Launch GDP on your platform

- **Windows:** Open **Git Diff Patcher** from the Start menu. You land on the unified **Home** screen with Workspaces, Account, Health & Diagnostics, and Updates in one view.
- **macOS (Apple Silicon) and Linux:** Launch GDP from Applications or start the background service (`gdp doctor` confirms health). Use the native **Menu Bar** (macOS) or **System Tray** (Linux) to check daemon status, sign in, and manage workspaces, then open **[GDP Web](https://gdp.methe.tech)** for the full browser workbench.

## Choose local or signed-in mode

Local repository work does not require a Me the Tech account—on Windows **Home**, choose **Continue without Account** to work locally right away.

When you want **[GDP Web](https://gdp.methe.tech)** or a remote AI client (ChatGPT, Claude, or another MCP client) to reach your machine, choose **Sign In** in **Home → Account** (Windows), in the Menu Bar / System Tray (macOS and Linux), or via `gdp login`. Complete browser OAuth with your Me the Tech account and confirm any `gdp://` handoff prompt so your local node binds cleanly. See the [general MCP connection guide](https://mcp.methe.tech/gdp/mcp) for client setup.

## Open a practice repository or folder

On Windows, switch to **Inspect**, click **+** on the repository tab bar, and choose **Add Workspace Folder** to approve a practice Git repository—or even a regular project folder before running `git init`. On macOS and Linux, choose **Add Workspace** from the Menu Bar / System Tray, run `gdp repo approve <path>`, or manage folders from GDP Web. Start with a scratch repository containing no production secrets or irreplaceable data.

After connecting an AI client, list available nodes and repositories and select the exact device and workspace explicitly—tool discovery alone never selects your target.

## Verify the first session

Start with a read-only `git_status` check and verify that it reports the practice workspace you approved. Then run one simple verification command whose expected output you know (such as `git diff --check`) and inspect the result in **Inspect** or **GDP Web** before applying any proposed change.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Open GDP Desktop from Start and pick **Continue without Account** for offline/local review or **Sign In** to connect GDP Web and multi-device cloud sync.
- Swipe right above to compare with the GDP Web Overview once your Windows node is signed in and online.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Launch **Git Diff Patcher** from Applications to start the Menu Bar runtime, then click **Sign In** (or run `gdp login`) to bind your Mac.
- Open **GDP Web** (`gdp.methe.tech`) from the Menu Bar to verify your `MacBook` node appears Online and ready.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Verify the user service is active (`systemctl --user status gdp-node`) and sign in via System Tray or `gdp login` (or use local mode with `gdp status`).
- Open **GDP Web** (`gdp.methe.tech`) to confirm your Linux workstation is Online and synchronized.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
