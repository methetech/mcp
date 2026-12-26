# Use Updates in GDP Desktop

> **Canonical Live Page:** https://methe.tech/help/gdp/use-gdp-desktop-updates-and-inbox/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-guncellemeler-ve-gelen-kutusu/](../../tr/help/help-desktop-updates-inbox.md)  
> **MCP `doc_id`:** `help-desktop-updates-inbox` · **Collection:** `help` · **Updated:** 2026-12-25

Updates lives directly inside Home on Windows and in the Menu Bar or System Tray on macOS and Linux. Release notices use a simple Read/Unread state and remain separate from actual package installation.

---

## Check the installed release status

In native Windows GDP Desktop, **Updates** is built directly into the **Home** page rather than a separate sidebar menu. Your currently installed version is also displayed in the bottom-left sidebar footer. Use **Check for Updates** inside the Home Updates card to compare your installed package against the latest published release, or open Microsoft Store when an update is offered. Microsoft Store manages signed MSIX package updates on Windows.

On macOS and Linux, use the **Check for Updates** option in the Menu Bar or System Tray app, or run `gdp update check` in your terminal to compare your installed node against the signed cross-platform release manifest. If a release check is unavailable, read the status message and verify your channel directly on the [GDP Download page](https://mcp.methe.tech/gdp/download?auto=0). A newer published version is not proof that your device has installed it.

## Read release notes and notices

The Home **Updates** list displays release notes and operational notices in one clean feed without category filter bars or announcement toggles. Select an item to inspect its release notes and details right in place without shifting the surrounding Home layout.

Double-clicking a notice opens it and automatically marks it as **Read**. Unread notices stay visually distinct until you open them or change their state.

## Manage Read and Unread state

Notices use only two states: **Unread** and **Read**. Right-click any notice in the list to switch it manually between **Mark as Read** and **Mark as Unread** whenever you want to keep a release note flagged for later review.

When unread notices are present, a compact eye icon button (**Mark all read**) appears at the top-right of the Updates list to clear all unread items in one click. Once every notice is marked read, the eye button hides automatically to keep the panel clean. After completing an update through Microsoft Store or the macOS/Linux installer, reopen GDP and verify the installed version—marking a notice read is never an installation result.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Home → **Updates** shows your installed version, Microsoft Store channel status, and release notices; **Mark All as Read** automatically hides once every notice is read.
- Swipe right to inspect synced update preferences and safe-restart policies in GDP Web Settings.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Check for macOS updates from the Menu Bar (**Güncellemeleri Denetle / Check for Updates**) or run `gdp update check` in Terminal; use GDP Web Settings → **Updates** to manage cloud-synced preferences.
- Installed runtime version (`v1.0.9.0+`) is also reported per device inside GDP Web Devices.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Run `gdp update check` (or re-run the SHA-256 verified installer / `.deb` package) and verify release preferences in GDP Web Settings → **Updates**.
- Your Linux node’s reported version and safe-restart policy sync automatically with GDP Web.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
