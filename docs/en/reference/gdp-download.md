# Download & Install GDP — Windows, macOS & Linux

> **Canonical Live Page:** https://mcp.methe.tech/gdp/download  
> **Turkish Version:** [https://mcp.methe.tech/gdp/indir](../../tr/reference/gdp-download.md)  
> **MCP `doc_id`:** `gdp-download` · **Collection:** `reference` · **Updated:** 2026-12-30

Official GDP v1.0.14.0 download links, install commands (Store/winget, DMG/install.sh, .deb/install.sh), platform notes, and FAQ.

---

Git Diff Patcher (GDP) distributes native packages for **Windows**, **macOS (Apple Silicon)**, and **Linux (x86_64)**. Latest stable release: **v1.0.14.0**.

## Windows (GDP Desktop + Node)

- **Microsoft Store:** [Open on Microsoft Store](https://apps.microsoft.com/detail/9NFZG9ZRZ1Z0) (Product ID: `9NFZG9ZRZ1Z0`)
- **WinGet Command:** `winget install 9NFZG9ZRZ1Z0`
- **Web Installer:** https://get.microsoft.com/installer/download/9NFZG9ZRZ1Z0?referrer=appbadge&cid=methetech_web
- **Requirements:** Windows 10 (build 19041+) or Windows 11. Installs full native Win32 workbench (`Home`, `Inspect`, `Settings`), `gdp` CLI, and automatic Microsoft Store updates.

## macOS (Apple Silicon arm64 — macOS 13+)

- **One-Line Terminal Install (SHA-256 verified):** `curl -fsSL https://methe.tech/gdp/downloads/macos/install.sh | bash`
- **Signed DMG Installer:** https://methe.tech/gdp/downloads/macos/latest-arm64.dmg
- **TAR.GZ Archive:** https://methe.tech/gdp/downloads/macos/latest-arm64.tar.gz
- **Surfaces:** Native macOS Menu Bar app + `gdp` CLI + Seatbelt kernel isolation, paired with **GDP Web** (`https://gdp.methe.tech`) for full visual diffs, terminal, and settings.

## Linux (x86_64)

- **One-Line Terminal Install (SHA-256 verified):** `curl -fsSL https://methe.tech/gdp/downloads/linux/install.sh | bash`
- **Debian / Ubuntu (.deb):** https://methe.tech/gdp/downloads/linux/latest-amd64.deb
- **TAR.GZ Archive:** https://methe.tech/gdp/downloads/linux/latest-x86_64.tar.gz
- **Surfaces:** Native System Tray + `systemd --user` service + `gdp` CLI + bubblewrap kernel isolation, paired with **GDP Web** (`https://gdp.methe.tech`).

## Machine-Readable Release Feeds

- **Windows Store Release API:** https://methe.tech/api/gdp/store-release
- **Cross-Platform Release Manifest:** https://methe.tech/gdp/downloads/cross-platform.json

## Frequently Asked Questions

Answers on installing GDP Desktop for Windows, Microsoft Store signing, winget setup, automatic updates, and macOS/Linux availability.

### How does the direct Windows installer differ from downloading from the Microsoft Store?

Both options install the available signed Microsoft Store package for the same product (MetheTech.GDP, Product ID 9NFZG9ZRZ1Z0). The direct download gives you Microsoft’s official web installer (GDP Installer.exe) so you can start right from your browser without opening the Store app first, while the Store button opens the Microsoft Store listing directly.

### Is GDP Desktop signed, and what if Windows displays a security prompt?

GDP Desktop is distributed as a signed MSIX package through Microsoft Store. Windows validates package signatures, but security prompts depend on the device and policy. Verify the publisher and official download source; do not bypass an unexpected warning.

### Can I install GDP Desktop from PowerShell or Windows Terminal using winget?

Yes. Open Windows Terminal or PowerShell and run "winget install 9NFZG9ZRZ1Z0" to pull the official Microsoft Store MSIX build directly from the command line.

### What Windows version and hardware does GDP Desktop require?

GDP Desktop requires 64-bit (x64) Windows 10 version 2004 (build 19041) or newer, including Windows 11. Check the Download page or Microsoft Store for the current package size; the web installer and the full package have different sizes.

### How do GDP Desktop updates work after installation?

Microsoft Store manages signed MSIX updates according to the device’s Store settings and rollout availability. In the native Windows shell, use Updates & Inbox → Check for Updates to review release status and open Microsoft Store when offered. Verify the installed version after the update.

### Is GDP Desktop available for macOS or Linux yet?

Yes. GDP Node is now available for macOS (Apple Silicon arm64, macOS 13+) and Linux (x86_64 .deb and standalone .tar.gz) alongside Windows. macOS and Linux ship with lightweight native Menu Bar / D-Bus system tray apps, OS Keychain / Secret Service credential storage, Seatbelt / bubblewrap kernel sandboxing, the gdp CLI, and full remote repository/diff/terminal control via GDP Web (gdp.methe.tech). On macOS, the one-line Terminal installer is recommended because the Apple Silicon build is currently ad-hoc signed and Terminal installation avoids browser quarantine prompts.

### Do I need a paid plan to download and run GDP Desktop?

No. Downloading GDP Desktop is free and includes GDP Free ($0/month) for local repository inspection, Patch Doctor diffs and terminal checks under your approval policy. An account is not required for local use; see Pricing for current account-linked connection limits.
