# GDP CLI Command Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/gdp-cli-command-reference/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-cli-komut-referansi/](../../tr/help/help-gdp-cli-reference.md)  
> **MCP `doc_id`:** `help-gdp-cli-reference` · **Collection:** `help` · **Updated:** 2026-12-30

Every supported gdp subcommand, global flag (--json, --quiet, --no-color), and local zero-TCP IPC transport boundary across Windows, macOS, and Linux.

---

## Understand local IPC transport and global flags

The `gdp` CLI has parity across Windows (`gdp.exe`), macOS, and Linux with zero third-party runtime dependencies and zero open TCP ports for local Core control:

- **Windows transport:** Current-user SID Named Pipe (`\\.\pipe\MeTheTech.GDP.<SID>.v1`) in message mode (`<= 1 MiB` UTF-8 JSON).
- **macOS transport:** User-private `0600` `AF_UNIX` socket at `~/Library/Application Support/GDP/Node/core.sock` (4-byte little-endian length prefix + UTF-8 JSON, `<= 1 MiB`).
- **Linux transport:** User-private `0600` `AF_UNIX` socket at `$XDG_RUNTIME_DIR/gdp/core.sock` (fallback `~/.local/state/gdp/core.sock`).
- **Global output flags:** Append `--json` for machine-readable scripts, `--quiet` for concise single-line output, or `--no-color` to disable ANSI styling on any command.

> If `gdp --version` on Windows points to a legacy Python package instead of the installed GDP Node CLI, verify your `PATH` order so the GDP Node package shim takes precedence or launch **GDP CLI** from GDP Desktop.

## Manage Core lifecycle, workspaces, devices, and automation

Core health, account pairing, approved repositories, devices, and automation policies can all be controlled from the terminal:

```bash
# Core lifecycle and health diagnostics
gdp status
gdp start | stop | restart
gdp version
gdp doctor
gdp core doctor

# Account pairing and device sync
gdp connect
gdp free
gdp device status
gdp device rename <new-name>
gdp device sync

# Approved workspace management
gdp repo list
gdp repo status
gdp repo approve <absolute-folder>
gdp repo select <repo_id|path>
gdp repo remove <repo_id|path>

# Automation profiles, repo grants, and command rules
gdp automation status | pause | resume | audit
gdp automation profile <manual|assisted|autopilot_scoped|hold_my_beer> --confirm
gdp automation grant <repo_id|path> --auto-run --auto-apply --confirm
gdp automation revoke <repo_id|path>
gdp automation allow list | add "<prefix>" | remove "<prefix>"
gdp automation block list | add "<prefix>" | remove "<prefix>"
```

## Control patches, checks, settings, bridges, and completion

Every Inspect workbench capability, settings key, MCP tool catalog check, WSL2 broker grant, Local App Bridge grant, and shell completion generator is available directly from `gdp`:

```bash
# Patches, rollback snapshots, and workspace files
gdp patch list
gdp patch inspect <patch_id>
gdp patch doctor <patch_file>
gdp patch apply <patch_id|--all> [--file <rel>]
gdp patch unapply <patch_id> [--file <rel>]
gdp patch reject <patch_id|--all>
gdp patch rollback [<snapshot_id>]
gdp patch rollback-list
gdp files list [--all] [--prefix <dir>] [--repo <id|path>]
gdp discard <path...> [--repo <id|path>] --confirm

# Verification checks and lanes
gdp checks list [--repo <id|path>]
gdp checks run <check_id> [--always-run] [--lane <1..24|main>]
gdp checks run --cmd "<command>" [--cwd <rel>] [--lane <n>]
gdp checks output <check_id> [--full]
gdp checks cancel [<check_id>|--all|--lane <n>]
gdp checks run-all

# Settings, MCP tools, surfaces, updates, cloud approvals, and bridges
gdp settings | settings get <key> | settings set <key> <value>
gdp tools list
gdp mcp | mcp tokens [--rotate local|gateway]
gdp cloud pending [--all]
gdp cloud review [--no-browser]
gdp cloud approve <request_id> --sha256 <hash>
gdp cloud approve --all-pending [--include-destructive]
gdp cloud reject <request_id>
gdp cloud token-connect [--no-browser]
gdp cloud autopilot status | set <strict|safe_prod_auto|full_cloud_hmb> | lease [--hours 24] | revoke
gdp cloud d1-list
gdp cloud d1-grant <connection_id> <database_id>
gdp open web | open docs | open settings | open <path> [--line <n>]
gdp update --check | changelog
gdp wsl-broker list | status | grant | revoke
gdp app-bridge list | grant <app_id> [--repo <id>] [--no-code-exec] | revoke <app_id>
gdp completion powershell | bash | zsh
```

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Windows ships native C++ `gdp.exe` communicating over a per-user SID Named Pipe (`\\.\pipe\MeTheTech.GDP.<SID>.v1`)—including `gdp cloud review`, `d1-list`, and `d1-grant`.
- Append `--json` or `--quiet` on any subcommand for PowerShell scripting.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS uses a user-private `0600` `AF_UNIX` socket under `~/Library/Application Support/GDP/Node/core.sock` with zero open TCP control ports.
- Generate Zsh completions with `gdp completion zsh`.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux uses `$XDG_RUNTIME_DIR/gdp/core.sock` (fallback `~/.local/state/gdp/core.sock`) backed by the `gdp-node.service` user unit.
- Generate shell completions with `gdp completion bash` or `gdp completion zsh`.

> **Surface:** `cross-surface` · **Category:** `reference` · **Source Reviewed:** 2026-12-30
