# Runtime and Connection Settings Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-runtime-and-connection/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-calisma-zamani-ve-baglanti/](../../tr/help/help-settings-runtime.md)  
> **MCP `doc_id`:** `help-settings-runtime` · **Collection:** `help` · **Updated:** 2026-12-26

Control how GDP Node schedules background health checks, preserves explicit stops, and maintains a low-latency authenticated channel to GDP Gateway.

---

## Tune power profile and stop preservation

The **Settings → Runtime** category controls the lifecycle and energy footprint of your local GDP Node worker without altering workspace security policies:

- **`runtime.idle_profile`** — *Idle Power Profile* (`Cloud Sync v1`, default: `Balanced`). Options: `Balanced (2s - Recommended)`, `Economy (5s - Battery Saver)`. Balanced checks local status every 2 seconds for responsive UI updates; Economy widens the interval to 5 seconds to reduce background wakeups on laptops running on battery.
- **`node.startup_behavior`** — *Node Startup & Stop Preservation* (`Cloud Sync v1`, default: `Background worker`). Options: `Background worker (Default)`, `Keep paused after explicit stop`. When you explicitly stop Node from the tray, CLI, or Home panel, GDP records a durable pause marker so your linked credentials stay intact without auto-relaunching until you start Node again.

## Configure Gateway transport and reconnect timers

When your device is linked to GDP Cloud for remote MCP clients (ChatGPT, Claude, Gemini) or GDP Web, three keys govern transport responsiveness and idle session reminders:

- **`node.gateway_poll_seconds`** — *Gateway Fallback Poll Interval (seconds)* (`Cloud Sync v1`, default: `5`, valid range: `3` to `60`). Controls how frequently GDP Node polls GDP Gateway if the persistent long-poll stream temporarily falls back to periodic polling on restrictive networks.
- **`node.gateway_keep_alive_enabled`** — *Keep persistent Gateway connection alive* (`Cloud Sync v1`, default: `On`). Maintains a warm authenticated channel to GDP Gateway so incoming patches, tool calls, and GDP Web commands arrive with minimal latency.
- **`node.reconnect_window_minutes`** — *Session Reconnect Reminder Threshold (minutes)* (`Cloud Sync v1`, default: `1440` [24 hours], valid range: `1` to `43200`). Sets the persisted idle duration before GDP prompts you to refresh an interactive cloud session policy.

> Lowering `node.gateway_poll_seconds` below `5` increases fallback polling frequency when long-poll transport drops, but keeping `node.gateway_keep_alive_enabled` on is the primary way to ensure fast remote delivery.

## Distinguish Safe Restart from Windows reboot

GDP Desktop never reboots your computer or bypasses operating system update pipelines when recovering local workers:

- **`node.restart_distinction`** — *Application Restart vs. Windows Reboot* (`Local Security Policy · Pinned`, default: `Safe Quiesce`). Clicking **Restart Safely** or running `gdp restart` quiesces local GDP Core and GDP Node workers, drains in-flight IPC frames cleanly, and relaunches the runtime without rebooting Windows or overwriting Microsoft Store package ownership.
- **When to use `gdp doctor` first:** If **Home → Health & Diagnostics** shows Core online but Transport offline, inspect network connectivity and `node.gateway_keep_alive_enabled` before restarting workers so you preserve active check logs and patch queue state.

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-26
