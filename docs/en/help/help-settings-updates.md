# Updates and Channels Settings Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-updates-and-channels/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-guncellemeler-ve-kanallar/](../../tr/help/help-settings-updates.md)  
> **MCP `doc_id`:** `help-settings-updates` · **Collection:** `help` · **Updated:** 2026-12-30

How GDP separates in-app signed release metadata from operating-system package ownership across Microsoft Store MSIX, macOS DMG/tarball, and Linux .deb/tarball installations.

---

## Understand the two-owner update model

Windows installations distributed through Microsoft Store follow an explicit separation of duties that protects package signatures and prevents conflicting auto-updaters:

- **`updates.store_ownership`** — *Two-Owner Update & Servicing Model* (`Local Security Policy · Pinned`, default: `Metadata In-App / Store Installs`). GDP checks signed release metadata and displays structured changelogs inside **Home → Updates & Inbox**, while Windows and Microsoft Store own downloading, signature verification, and installing signed MSIX package upgrades.
- **Why GDP never self-overwrites MSIX binaries:** Running an unofficial in-place binary swap inside a Store-managed package breaks MSIX integrity and Windows startup registration. Always complete Windows Store upgrades via **Microsoft Store → Library → Get updates** or the Store button inside **Home → Updates & Inbox**.

## Configure release advisories and safe idle restarts

Two user-configurable switches (`Cloud Sync v1`) under **Settings → Updates** govern how release notices are fetched and how non-Store workers recycle when idle:

- **`updates.check_enabled`** — *Check release & metadata advisories* (`Cloud Sync v1`, default: `On`). Allows GDP Core to fetch signed release advisories, version notices, and compatibility alerts from Me the Tech so you know when a new Windows, macOS, or Linux build is available.
- **`updates.safe_auto_restart`** — *Allow safe worker restart when idle (Direct / Managed)* (`Cloud Sync v1`, default: `Off`). For direct or managed non-Store installations, permits GDP to quiesce and restart local workers automatically only when zero verification jobs, patch applications, or agent sessions are active. It never forces a Windows reboot.

> Even when `updates.check_enabled` is turned off, you can always inspect installed versions and published release metadata on demand using `gdp version`, `gdp update --check`, and `gdp changelog`.

## Compare Windows, macOS, and Linux update channels

The [GDP Download page](https://mcp.methe.tech/gdp/download) is a human-facing page, not a signed metadata API. Windows Store release metadata is served at `https://methe.tech/api/gdp/store-release`; macOS and Linux use the distinct `https://methe.tech/gdp/downloads/cross-platform.json` manifest with artifact SHA-256 values. Check the selected package and channel separately:

- **Windows 10/11 (x64):** Distributed as signed 4-part versioned Microsoft Store MSIX packages (for example `1.0.13.0`, unified ~21.3 MB single-runtime package). Updates arrive automatically through Microsoft Store.
- **macOS Apple Silicon (arm64):** Distributed as `.dmg` and `.tar.gz` bundles with a user-level `install.sh` installer that cleanly stops `GDPTray`, `GDPControl`, and `GDPNode`, replaces `~/Applications/GDP Node.app`, refreshes `~/Library/LaunchAgents/tech.methe.gdp-node.plist`, and preserves your repositories and settings.
- **Linux (x86_64):** Distributed as `.deb` packages and `.tar.gz` archives with `install.sh`. Upgrading stops the user-level `systemd` unit (`gdp-node.service`), swaps binaries cleanly under `~/.local/opt/gdp`, and restarts the service without root privileges.

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-30
