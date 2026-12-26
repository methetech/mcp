# General and Appearance Settings Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-general-and-appearance/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-genel-ve-gorunum/](../../tr/help/help-settings-general.md)  
> **MCP `doc_id`:** `help-settings-general` · **Collection:** `help` · **Updated:** 2026-12-26

Every General setting key, default value, allowed option, and ownership scope badge across GDP Desktop and linked Cloud Sync v1 profiles.

---

## Understand ownership and sync badges

Every setting in GDP Desktop displays an explicit ownership badge next to its key so you know whether it travels with your linked account or stays pinned on the local machine:

- **Cloud Sync v1 (Account/Device):** Saved locally and synchronized with your linked Me the Tech account when GDP Core is online. Requires a linked account for cross-device sync.
- **Local Policy (Persistent):** Stored strictly in your local device configuration (`settings.json`) and never weakened remotely from GDP Web.
- **Local Security Policy (Pinned):** A non-overridable local invariant enforced by the native runtime to protect workspace safety and operating system servicing rules.

> Use the search box in the top-right corner of **Settings** to filter all 8 categories by setting title, key name (such as `general.appearance`), or description.

## Configure language, theme, and typography

The top section of **Settings → General** controls visual presentation, readability, and surface styling without affecting patch or execution behavior:

- **`general.language`** — *Interface Language* (`Cloud Sync v1`, default: `English`). Options: `English`, `Turkish (Web / Synced)`. Controls your synced language preference across GDP Web (`EN` and `TR`); the native Windows Desktop UI currently renders in English v1 while preserving your synced preference.
- **`general.appearance`** — *Appearance Theme* (`Cloud Sync v1`, default: `System (Follow Windows)`). Options: `System (Follow Windows)`, `Light (White & Black)`, `Dark (True Black)`, `Colored (Mineral Edition)`. Dynamically follows Windows Light/Dark mode or locks a dedicated palette across every pane, modal, and syntax-highlighted diff surface.
- **`general.text_size`** — *Text Size* (`Cloud Sync v1`, default: `Default (100%)`). Options: `Default (100%)`, `Compact Text (92%)`, `Large Text (112%)`. Scales readable text height cleanly alongside Windows DPI, independent of spacing density and font choice.
- **`general.font_family`** — *Interface Font Family* (`Cloud Sync v1`, default: `Classic (Default Utility)`). Options include `Classic (Default Utility)`, `Segoe UI`, and compatible installed Windows typefaces verified through native font enumeration.
- **`general.ui_density`** — *UI Density & Spacing* (`Cloud Sync v1`, default: `Comfortable (Default)`). Options: `Comfortable (Default)`, `Compact Spacing`. Adjusts card padding, list row spacing, and header breathing room independently of text size.
- **`general.surface_style`** — *Canvas Surface Style* (`Cloud Sync v1`, default: `Flat (Default)`). Options: `Flat (Default)`, `Subtle Paper Surface`. Flat renders solid theme fills; Subtle Paper Surface caches a lightweight tonal texture with zero idle CPU cost.

## Manage system tray, announcements, and startup

The lower section of **Settings → General** controls how GDP stays resident in the background on Windows and how release messages appear in **Home → Updates & Inbox**:

- **`general.minimize_to_tray`** — *Keep running in system tray when closing window* (`Cloud Sync v1`, default: `On`). Closing the main window hides the user interface to the Windows notification area so GDP Core, GDP Node, and approved background tasks continue running safely.
- **`general.show_tray_icon`** — *Show system tray icon* (`Cloud Sync v1`, default: `On`). Displays the GDP status icon in the Windows notification area. If you previously hid the icon from the tray menu, re-enable this toggle to restore it immediately.
- **`notifications.announcements_enabled`** — *Show product announcements & release tips* (`Cloud Sync v1`, default: `On`). Controls non-critical product tips and release highlights in Updates & Inbox; critical security advisories remain active regardless of this toggle.
- **`general.startup_task`** — *Windows Sign-In Startup Ownership* (`Local Security Policy · Pinned`, default: `Windows Managed`). For Microsoft Store MSIX installations, sign-in startup is owned strictly by **Windows Settings → Apps → Startup** rather than hidden registry run keys.

> Theme, density, and tray toggles apply immediately when you click **Apply Changes**; none of the General settings require restarting GDP Core or disconnecting active MCP sessions.

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-26
