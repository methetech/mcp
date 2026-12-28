# What is Git Diff Patcher?

> **Canonical Live Page:** https://methe.tech/help/gdp/what-is-gdp/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-nedir/](../../tr/help/help-what-is-gdp.md)  
> **MCP `doc_id`:** `help-what-is-gdp` · **Collection:** `help` · **Updated:** 2026-12-28

Git Diff Patcher (GDP) is a local-first verification and control plane for Git repositories on Windows, macOS, and Linux. You keep repository, terminal, and policy authority on your machine.

---

## Start locally on Windows, macOS, or Linux

Git Diff Patcher (GDP) runs natively on **Windows** (GDP Desktop workbench + local Node) and on **macOS Apple Silicon** and **Linux x86_64** (GDP Node + native Menu Bar / System Tray + CLI), paired with **[GDP Web](https://gdp.methe.tech)** for full cross-platform visual inspection, live terminal checks, and device settings. Open an approved Git repository—or even a regular project folder before Git initialization—paste or receive a diff, inspect what it changes, apply it safely, and run focused checks. GDP Free supports local work without a Me the Tech account.

## Connect an AI client when you need one

To work from ChatGPT, Claude, or another compatible remote MCP client, follow the [general MCP connection guide](https://mcp.methe.tech/gdp/mcp) and complete browser OAuth or the local Desktop handoff. The managed Gateway routes requests and results between your AI client and your authorized GDP node, while every file write, sandboxed check, selective Git publication, local model call (`local_model`), or zero-plugin local app action (`inspect_local_app` / `manage_local_app_*` / `run_local_app_script`, such as Blender or Unity) remains governed by local policy on your machine.

## Follow the change from proposal to verification

Select the exact device and workspace, review the proposed diff with Patch Doctor preflight checks, and apply only when ready. Then inspect the working-tree diff, full repository files, and live check output in GDP Desktop or GDP Web. If you enable Scoped Autopilot or Hold My Beer automation, you explicitly control which repositories and actions are covered and can pause everything immediately with Emergency Pause.

## Read the result on your machine

A queued proposal, a patch written to disk, a passing sandboxed check, and a confirmed Git push are four separate events. Always use the local GDP evidence, working-tree diff, and exact check or publication receipts—never an assistant's summary alone—to determine what actually happened.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Windows ships with both the native C++20 Win32 **GDP Desktop** workbench and full browser access via **GDP Web** (`gdp.methe.tech`) — swipe right above to preview both surfaces side by side.
- Works in accountless Local Mode or account-linked Cloud Mode with PSEC kernel isolation and optional WSL2 broker.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS (Apple Silicon) pairs a lightweight native **Menu Bar runtime + `gdp` CLI** with **GDP Web** as your full visual Inspect, Terminal, and Settings workbench.
- Enforces macOS Seatbelt isolation and local approval boundaries on your Mac while AI clients connect via `https://mcp.methe.tech/gdp/mcp`.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux (`x86_64`) pairs a native **System Tray / `systemd --user` runtime + `gdp` CLI** with **GDP Web** for full visual diff review, terminal streaming, and remote supervision.
- Enforces `bubblewrap` process isolation locally without exposing unrestricted shell access to remote AI clients.

> **Surface:** `cross-surface` · **Category:** `concept` · **Source Reviewed:** 2026-12-28
