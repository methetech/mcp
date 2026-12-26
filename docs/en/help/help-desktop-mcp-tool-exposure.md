# Choose which MCP tools GDP exposes

> **Canonical Live Page:** https://methe.tech/help/gdp/choose-gdp-desktop-mcp-tools/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-mcp-araclarini-secmek/](../../tr/help/help-desktop-mcp-tool-exposure.md)  
> **MCP `doc_id`:** `help-desktop-mcp-tool-exposure` · **Collection:** `help` · **Updated:** 2026-12-25

MCP catalog settings control tool exposure on Windows Desktop and remotely in GDP Web Settings for macOS and Linux; repository approval, local node capabilities, and execution policy remain separate.

---

## Choose a tool preset on Desktop or GDP Web

Open **Settings → MCP Tools** in Windows GDP Desktop—or open **[GDP Web Settings](https://gdp.methe.tech/settings)** for full parity on **macOS**, **Linux**, and remote Windows nodes—and select an **MCP Tool Catalog Exposure Preset**: **Recommended (Read + Inspect Queue)**, **Read-Only Safe**, **Full Developer Catalog**, or **Custom Selection**. Do not infer exact tool membership from a preset name alone.

## Inspect, filter, and customize tools

Use the compact search box and inline category filters in **Settings** to narrow the **Hosted MCP Tool Catalog Explorer** quickly. Review individual tool toggles and the **Automatically enable newly added hosted MCP tools** policy (`tools.auto_enable_new`). Changing tool visibility never approves a repository, selects a workspace, or overrides execution policy.

Some tools are also **capability-gated** by your connected local node: for example, `local_model` (`local.inference.v1`) and `local_app` (`local.app_bridge.v1`) appear dynamically only when the selected GDP node version and local environment advertise those capabilities.

## Verify connection and local permission

Use `inspect_server`, when exposed, to read the effective live catalog for your session. Use `inspect_authority` for one exact tool and repository, and `inspect_limits` for the effective schema and payload limits. These are read-only checks, not grants or execution receipts.

## Compare hosted catalog presets

Check the effective enabled tools after switching presets or updating GDP Node. The hosted catalog can evolve independently of the installed package version, and different AI clients may filter or display tools differently. Verify the live enabled tool list rather than assuming a preset contains a fixed static set, and disable `tools.auto_enable_new` if you want to review every new capability manually before exposing it.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop Settings → **MCP Tools** lets you pick Recommended, Read-Only, or Full presets, search tools, toggle `tools.auto_enable_new`, and disable individual tools — swipe right for GDP Web’s synced catalog controls.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Configure cloud-synced MCP exposure presets and per-device tool overrides on macOS through GDP Web **Settings** (or inspect active tools via `gdp tools list`).

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Manage MCP catalog presets, context byte caps, and per-device tool overrides on Linux via GDP Web **Settings** or verify locally with `gdp tools list`.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
