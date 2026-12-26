# Developer, Rollback, ZIP, and MCP Limits Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-developer-and-limits/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-gelistirici-ve-limitler/](../../tr/help/help-settings-developer.md)  
> **MCP `doc_id`:** `help-settings-developer` · **Collection:** `help` · **Updated:** 2026-12-26

Configure rollback snapshot retention, ZIP archive defense limits, local MCP bridge binding (127.0.0.1:47831), read budgets, and verification lane ceilings.

---

## Configure rollback retention and ZIP archive limits

The top block of **Settings → Developer** protects disk space against snapshot bloat and blocks zip-bomb archives during workspace imports:

- **`rollback_keep`** — *Rollback snapshots to retain per repository* (`Cloud Sync v1`, default: `10`, range `1`–`100`). Controls how many recent GDP rollback snapshots are preserved per repository before pruning (at least `1` snapshot is always retained on disk).
- **`archive_max_files`** — *ZIP import max file count* (`Local Security Policy · Pinned`, default: `10000`, range `1`–`100000`). Rejects incoming ZIP snapshots exceeding this total entry count.
- **`archive_max_uncompressed_mb`** — *ZIP import max uncompressed size (MB)* (`Local Security Policy · Pinned`, default: `512`, range `1`–`4096`). Hard ceiling on total extracted archive payload size.
- **`archive_max_single_file_mb`** — *ZIP import max single file size (MB)* (`Local Security Policy · Pinned`, default: `50`, range `1`–`512`). Blocks oversized individual entries inside imported ZIP snapshots.
- **`archive_max_compression_ratio`** — *ZIP-bomb max compression ratio* (`Local Security Policy · Pinned`, default: `100`, range `5`–`1000`). Rejects archive entries whose uncompressed-to-compressed expansion ratio exceeds this safety bound.

## Bind the local MCP bridge and context read budgets

When local IDEs or CLI tools connect directly to your machine’s loopback MCP bridge, GDP enforces strict loopback isolation, mandatory bearer tokens, and explicit context budgets:

- **`mcp.enabled`** — *Enable local MCP bridge server* (`Local Policy · Persistent`, default: `On`, **requires Core restart**). Exposes the authenticated local loopback MCP endpoint for local IDEs and scripts.
- **`mcp.host`** — *Local MCP bind host (Loopback locked)* (`Local Security Policy · Pinned`, default: `127.0.0.1`, options: `127.0.0.1` or `localhost`, **requires Core restart**). Locked strictly to loopback so the local bridge can never bind to a LAN or public interface.
- **`mcp.port`** — *Local MCP bind port* (`Local Policy · Persistent`, default: `47831`, range `1024`–`65535`, **requires Core restart**). TCP port for authenticated local MCP bridge requests.
- **`mcp.require_token`** — *Bearer token required for local MCP requests* (`Local Security Policy · Pinned`, default: `Enforced (On)`). Always enforced fail-closed to isolate per-user local sessions.
- **`mcp.catalog_exposure_profile`** — *MCP Tool Catalog Profile* (`Cloud Sync v1`, default: `Compatibility`). Options: `Compatibility (Standard)`, `Efficiency Bootstrap`, `Read-Only Safe Subset`.
- **`mcp.max_read_file_kb`** — *Max single file read budget (KB)* (`Cloud Sync v1`, default: `20480` [20 MB], range `64`–`102400`). Caps file size returned by `read_file`.
- **`mcp.max_context_total_kb`** — *Max aggregated context budget (KB)* (`Cloud Sync v1`, default: `4096` [4 MB], range `128`–`32768`). Caps combined payloads returned by multi-file pack and folder reads.
- **`mcp.max_search_results`** — *Max repository search matches* (`Cloud Sync v1`, default: `1000`, range `10`–`10000`). Caps total line matches returned by `search_repo`.
- **`mcp.page_capture_extra_port`** — *Additional preview port* (`Local Policy · Persistent`, default: `0`, range `0`–`65535`). Approves one custom loopback port for `capture_page_image` screenshots alongside standard dev ports (`0` disables custom ports).

> Changing `mcp.enabled`, `mcp.host`, or `mcp.port` displays a restart prompt because the local loopback listener rebinds cleanly during Safe Restart.

## Tune verification plans and auxiliary terminal lanes

Five settings control multi-step test plan ceilings and how many parallel terminal lanes appear inside the Inspect Terminal Cockpit:

- **`verification_plan_max_commands`** — *Max commands per verification plan* (`Local Policy · Persistent`, default: `20`, range `1`–`250`; auto-boosted 5x to `100` under Hold My Beer).
- **`verification_plan_default_timeout_seconds`** — *Default verification command timeout (seconds)* (`Local Policy · Persistent`, default: `120`, range `5`–`3600`). Applied whenever a verification step omits an explicit timeout.
- **`verification_plan_max_timeout_seconds`** — *Max verification command timeout ceiling (seconds)* (`Local Policy · Persistent`, default: `3600`, range `30`–`7200`). Upper ceiling enforced on any requested verification timeout.
- **`auto_terminal_parallel_execution_enabled`** — *Enable parallel verification lanes* (`Local Policy · Persistent`, default: `Off`). Allows non-conflicting checks to execute concurrently within the global process cap.
- **`auto_terminal_global_process_limit`** — *Global concurrent verification process cap* (`Local Policy · Persistent`, default: `6`, range `1`–`64`; auto-boosted 5x to `30` under Hold My Beer).
- **`developer.auxiliary_terminal_count`** — *Auxiliary Terminal Lanes (Alongside Primary)* (`Cloud Sync v1`, default: `2`, range `0`–`20`; auto-boosted to `10` under Hold My Beer). Sets how many auxiliary parallel terminal lanes sit beside the primary lane in Inspect Terminal.

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-26
