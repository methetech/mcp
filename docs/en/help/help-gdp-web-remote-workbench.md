# Use GDP Web as Your Cross-Platform Remote Workbench

> **Canonical Live Page:** https://methe.tech/help/gdp/use-gdp-web-remote-workbench/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-web-uzak-calisma-tezgahini-kullanmak/](../../tr/help/help-gdp-web-remote-workbench.md)  
> **MCP `doc_id`:** `help-gdp-web-remote-workbench` · **Collection:** `help` · **Updated:** 2026-12-30

How GDP Web (gdp.methe.tech) acts as the primary visual workbench for macOS and Linux and as a synchronized remote console for Windows while respecting local device security pins.

---

## Connect devices and choose your target workspace

**GDP Web** (`https://gdp.methe.tech`) connects through GDP Cloud to every online device signed into your Me the Tech account. On macOS and Linux it serves as your full visual workbench; on Windows it mirrors GDP Desktop so you can monitor or intervene from any browser or phone:

- **Device selector and health ribbon:** Switch seamlessly between connected Windows, macOS, and Linux machines from the top device switcher. Each device card reports live online status, installed version, active transport state, and approved repository count.
- **Quick repository switcher (`Ctrl+K`) and layout shortcuts:** Open the command palette to jump between approved repositories across the selected device without leaving your current view, and use `Ctrl+1` / `Ctrl+2` to switch Inspect layouts cleanly.
- **Synced visual themes and language:** GDP Web automatically honors your `EN` / `TR` language choice and your `Light`, `Dark`, or `Colored (Mineral Edition)` theme preference (`general.appearance`).

## Inspect diffs, patches, and sandboxed terminal runs remotely

Inside **GDP Web → Inspect**, you can execute the complete review and verification loop against your online local machine:

- **Uncommitted Changes & Diff Preview:** Browse modified, untracked, or all repository files with full syntax highlighting, inspect per-file diffs, and perform selective Git staging, commit, or push actions when permitted by local policy.
- **Incoming Patch Queue & Patch Doctor:** Review diffs staged by ChatGPT, Claude, Gemini, or local agents, run non-mutating **Patch Doctor** preflight checks, apply whole patches or individual files, reject stale drafts, or trigger rollback recovery.
- **Live Terminal & Suggested Checks:** View pending verification suggestions, run bounded sandboxed checks, stream live output while a command is still running, open full output logs, and cancel runaway lanes remotely.

> Every diff, patch apply, and terminal run in GDP Web executes strictly on your local GDP Node — your repository source code is never stored as a permanent cloud copy.

## Understand remote safety brakes vs. local-only security pins

GDP Web is intentionally designed with an asymmetric trust boundary: it makes **stopping** work effortless from anywhere, while preventing any remote browser session from silently weakening local machine security:

- **What you CAN do remotely from GDP Web:** Engage **Emergency Pause** immediately, cancel running terminal checks, reject incoming patches, rename or disconnect devices, switch `Cloud Sync v1` preferences (theme, language, rollback retention), configure synchronized device automation settings (including **Cloudflare Safe Autopilot Mode**, timed leases, preview TTLs, and circuit-breaker thresholds for the displayed account’s device), and inspect audit logs and activity receipts.
- **What stays pinned strictly on the local device:** Local security invariants (`Local Security Policy · Pinned`) and local execution policies (`Local Policy · Persistent`) — including `gateway_approval_policy`, `privacy_context_mode`, `automation.isolation_profile`, **Hold My Beer** opt-in, **Blocked Commands**, and adding a brand-new unapproved local filesystem path — require direct confirmation on the physical machine (GDP Desktop, macOS Menu Bar, Linux Tray, or local `gdp` CLI).

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
