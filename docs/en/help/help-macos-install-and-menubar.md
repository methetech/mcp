# Install and Use GDP on macOS (Apple Silicon)

> **Canonical Live Page:** https://methe.tech/help/gdp/macos-apple-silicon-setup-and-menubar/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/macos-apple-silicon-kurulum-ve-menu-cubugu/](../../tr/help/help-macos-install-and-menubar.md)  
> **MCP `doc_id`:** `help-macos-install-and-menubar` · **Collection:** `help` · **Updated:** 2026-12-28

Complete macOS Apple Silicon setup guide covering .dmg/.tar.gz installation, user LaunchAgent management, the native Menu Bar app, AF_UNIX socket security, and GDP Web pairing.

---

## Install GDP Node.app and register the user LaunchAgent

GDP distributes native Apple Silicon (`arm64`) packages as both `.dmg` disk images and `.tar.gz` archives at `https://mcp.methe.tech/gdp/download`. No `sudo` or root access is required:

1. Extract the `.tar.gz` archive (or open the `.dmg`) and run `./install.sh` from the extracted folder.
2. The installer cleanly stops any previously running `GDPTray`, `GDPControl`, and `GDPNode` processes, copies `GDP Node.app` into `~/Applications/GDP Node.app`, and creates CLI symlinks (`gdp`, `gdp-node`, `gdp-control`, `GDPTray`) inside `~/.local/bin`.
3. It writes a `0600` user-session LaunchAgent at `~/Library/LaunchAgents/tech.methe.gdp-node.plist` (with `RunAtLoad=true`, `KeepAlive=false`, and zero secrets in arguments or environment variables) and bootstraps it in your `gui/$(id -u)` domain.
4. Ensure `~/.local/bin` is on your `PATH` (for example in `~/.zshrc`), then verify health with `gdp status` and `gdp doctor`.

```bash
./install.sh
open "$HOME/Applications/GDP Node.app"
gdp status
```

## Use the native macOS Menu Bar app and GDP Web

On macOS, GDP splits local runtime control from the rich visual workbench so background overhead stays minimal:

- **Ultra-light native Cocoa Menu Bar (`GDPTray`):** Built directly on Apple `Cocoa.framework` (`NSStatusBar`, `NSMenu`, `NSOpenPanel`, `NSPasteboard`) with zero Electron or WebView memory overhead. From the Menu Bar icon you can check live Core/Gateway connection status, sign in to your Me the Tech account via browser loopback handoff (`gdp://connect?challenge=...`), approve or remove repositories with native macOS folder selection, toggle automation brakes, and open **GDP Web** (`https://gdp.methe.tech`) in one click.
- **Full visual workbench on GDP Web:** Use `https://gdp.methe.tech` in Safari, Chrome, or Arc to review syntax-highlighted diffs, inspect incoming patches, run Patch Doctor, monitor sandboxed terminal checks, and manage devices — all backed by your local macOS `GDP Node.app` authority.

> Approving or removing a repository works from both the macOS Menu Bar (`Add Repository…` / repository submenu) and the terminal (`gdp repo approve /abs/path` and `gdp repo remove <id|path>`).

## Verify macOS socket security, Seatbelt confinement, and upgrades

macOS local security mirrors Windows strictness using native Darwin primitives:

- **User-private `AF_UNIX` IPC (zero TCP):** The `gdp` CLI and Menu Bar app communicate strictly over `~/Library/Application Support/GDP/Node/core.sock` using 4-byte length-prefixed UTF-8 JSON frames (max `1 MiB`). Before connecting, GDP verifies fail-closed that neither the directory nor the socket is a symlink, the mode is `0600`, and the owner UID matches `getuid()`.
- **macOS Keychain & Seatbelt (`sandbox-exec`):** Linked account credentials are stored securely in macOS Keychain via the native keychain helper rather than plaintext files, and terminal isolation probes strictly `/usr/bin/sandbox-exec` (never a `PATH`-planted binary) for workspace-scoped Seatbelt confinement.
- **Safe in-place upgrades:** Download the newest macOS archive from `https://mcp.methe.tech/gdp/download` and re-run `./install.sh`. The script automatically runs `launchctl bootout`, replaces `~/Applications/GDP Node.app`, refreshes the LaunchAgent, and preserves your approved repositories and settings. Logs live in `~/Library/Logs/GDP/Node/` (`0700`).

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-26
