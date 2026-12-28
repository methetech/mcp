# MCP Tools Catalog Settings Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-mcp-tools-catalog/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-mcp-arac-katalogu/](../../tr/help/help-settings-mcp-tools.md)  
> **MCP `doc_id`:** `help-settings-mcp-tools` · **Collection:** `help` · **Updated:** 2026-12-28

Control which hosted and local GDP MCP capabilities are exposed to ChatGPT, Claude, Gemini, and local IDE clients through exposure presets and per-tool switches.

---

## Choose an exposure preset and auto-enable policy

The **Settings → MCP Tools** panel manages tool availability across every connected AI client without requiring manual JSON editing:

- **`tools.exposure_preset`** — *MCP Tool Catalog Exposure Preset* (`Cloud Sync v1`, default: `Recommended`). Options:
  - `Recommended (Read + Inspect Queue)`: Exposes repository reading, diff inspection, patch staging, verification checks, and safe diagnostics while keeping high-impact mutations bounded.
  - `Read-Only Safe`: Restricts connected AI clients to non-mutating inspection, search, status, and proof-reading capabilities.
  - `Full Developer Catalog`: Exposes the complete hosted and local capability surface, including the typed local app tools (`inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`), `local_model`, `external_agent`, image transforms, and selective Git publication.
  - `Custom Selection`: Automatically selected whenever you toggle individual tools on or off in the catalog list below.
- **`tools.auto_enable_new`** — *Automatically enable newly added hosted MCP tools* (`Local Policy · Persistent`, default: `On`). When enabled, newly deployed GDP Cloud MCP capabilities become immediately discoverable without waiting for a Desktop package update; disable this if your workflow requires manually auditing every new tool before exposing it.

## Understand per-tool toggles and immutable safety boundaries

Below the two catalog controls, **Settings → MCP Tools** lists every live capability with its category badge (`core`, `repo`, `patch`, `checks`, `git`, `agents`, `apps`, `ai`) and read-only indicator:

- **Core orientation tools stay enabled:** Essential inspection tools such as `inspect_server`, `inspect_authority`, and `list_repos` remain available so AI clients can always read active constraints instead of guessing.
- **Toggling a tool on does not bypass local policy:** Enabling `request_git_publication`, `local_model`, `run_local_app_script`, or `submit_suggested_checks` makes the schema discoverable; actual execution still enforces workspace approval, PathFence, Emergency Pause, Blocked Commands, and applicable per-repo automation grants.
- **Hosted catalog expansion:** The current local app family is `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script` (`local.app_bridge.v1`); `local_app` is an unadvertised legacy compatibility name. Hosted catalog changes need not require a Desktop update, but execution requires the relevant installed node capability, application and local policy.

> Changing a preset or individual tool toggle updates your active tool filter immediately after clicking **Apply Changes**; some AI clients cache their tool list until you start a fresh chat or refresh the connector.

## Verify the active catalog from CLI or MCP

Confirm that your AI client and local runtime agree on the exact enabled tool set before starting a multi-step workflow:

```powershell
gdp tools list
gdp tools list --json
```

From inside an AI conversation, ask the assistant to call `search_tools` or `inspect_authority` to verify the exact live capability roster and active profile (`manual`, `assisted`, `autopilot_scoped`, or `hold_my_beer`).

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-28
