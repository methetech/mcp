# Which GDP MCP tools are available to your AI client?

> **Canonical Live Page:** https://methe.tech/help/gdp/choose-gdp-desktop-mcp-tools/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-mcp-araclarini-secmek/](../../tr/help/help-desktop-mcp-tool-exposure.md)  
> **MCP `doc_id`:** `help-desktop-mcp-tool-exposure` · **Collection:** `help` · **Updated:** 2026-12-30

The 108-tool source catalog snapshot is not the set exposed to every AI client. Node capability, caller policy and local permission affect effective visibility.

---

## Choose a tool preset on Desktop or GDP Web

Open **Settings → MCP Tools** in Windows GDP Desktop—or open **[GDP Web Settings](https://gdp.methe.tech/settings)** for full parity on **macOS**, **Linux**, and remote Windows nodes—and select an **MCP Tool Catalog Exposure Preset**: **Recommended (Read + Inspect Queue)**, **Read-Only Safe**, **Full Developer Catalog**, or **Custom Selection**. Do not infer exact tool membership from a preset name alone.

## Inspect, filter, and customize tools

Use the compact search box and inline category filters in **Settings** to narrow the **Hosted MCP Tool Catalog Explorer** quickly. Review individual tool toggles and the **Automatically enable newly added hosted MCP tools** policy (`tools.auto_enable_new`). Changing tool visibility never approves a repository, selects a workspace, or overrides execution policy.

Some tools are also **capability-gated** by your connected local node: for example, `local_model` (`local.inference.v1`), the local app family (`inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`, backed by `local.app_bridge.v1`), and node-brokered cloud surfaces (`inspect_cloudflare_*` / `manage_cloudflare_*` and `inspect_google_cloud` / `manage_google_cloud`, backed by `provider.inspect.v1` and `provider.change.v1`). Discoverability is not proof of local runtime readiness or permission to execute.

## Are all 108 tools always available to every AI client?

No. The 30 December 2026 documented catalog snapshot contains 108 entries; it is not a guarantee of caller-effective visibility or execution permission.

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

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
