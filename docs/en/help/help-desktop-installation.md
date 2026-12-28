# Install and update GDP on Windows, macOS, and Linux

> **Canonical Live Page:** https://methe.tech/help/gdp/install-gdp-desktop-on-windows/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktopu-windowsta-kurmak/](../../tr/help/help-desktop-installation.md)  
> **MCP `doc_id`:** `help-desktop-installation` · **Collection:** `help` · **Updated:** 2026-12-28

GDP distributes native packages for Windows (Microsoft Store MSIX), macOS Apple Silicon (.dmg, .tar.gz, install.sh), and Linux x86_64 (.deb, .tar.gz, install.sh). Always confirm the installed version on your device.

---

## Verify system requirements and platform packages

Git Diff Patcher (GDP) provides native local runtimes for all three major desktop operating systems. Review live versions, package sizes, and SHA-256 verification details on the [GDP Download page](https://mcp.methe.tech/gdp/download?auto=0) rather than relying on static numbers from an older note:

- **Windows (x64):** Windows 10 build 19041 or later and Windows 11. Ships as the signed Microsoft Store MSIX package (`9NFZG9ZRZ1Z0`) containing the native GDP Desktop workbench, local GDP Node daemon, and `gdp` CLI.
- **macOS (Apple Silicon arm64):** macOS 13 or later on M1–M4 Macs. Ships as a native Menu Bar app and local GDP Node daemon via `.dmg`, `.tar.gz`, or the SHA-256 verified Terminal installer (`install.sh`), paired with [GDP Web](https://gdp.methe.tech) for full visual inspection, terminal, and device settings.
- **Linux (x86_64):** Ships as a `.deb` package, `.tar.gz` archive, or SHA-256 verified `install.sh` installer with a `systemd --user` service, optional system tray indicator, `gdp` CLI, and full [GDP Web](https://gdp.methe.tech) workbench parity.

When you open the Download page on a device where GDP is already running, the page detects your installed local version instead of starting a redundant download. If a newer version is available, it offers explicit update actions (such as Microsoft Store or the installer) without automatically starting a download.

## Choose an official installation channel

**Windows:** Open the [Microsoft Store listing](https://apps.microsoft.com/detail/9NFZG9ZRZ1Z0) for product ID `9NFZG9ZRZ1Z0`, use the official Microsoft web installer from the Download page, or run:

~~~powershell
winget install 9NFZG9ZRZ1Z0
~~~

The small web installer triggers installation of the official Store MSIX package; it is not the full package itself. On a fresh Windows machine without GDP installed, the Download page may show a brief download countdown that you can cancel or disable with `?auto=0`.

**macOS (Apple Silicon) and Linux (x86_64):** Use the SHA-256 verified one-line installer from the Download page:

~~~bash
# macOS (Apple Silicon)
curl -fsSL https://methe.tech/gdp/downloads/macos/install.sh | bash
# Linux (x86_64)
curl -fsSL https://methe.tech/gdp/downloads/linux/install.sh | bash
~~~

Alternatively, download the official `.dmg` (macOS), `.deb` (Debian/Ubuntu), or `.tar.gz` archive directly from the Download page. Because the direct macOS `.dmg` bundle is ad-hoc signed rather than App Store notarized, macOS Gatekeeper may prompt on first launch when dragged manually; the verified `install.sh` script handles installation and verification cleanly. Never install packages from unverified mirrors or disable OS security controls to force an unexpected binary.

## Confirm the installed package

On **Windows**, open Git Diff Patcher from the Start menu and confirm the installed version in the bottom-left sidebar footer, inside **Home → Updates**, or in Microsoft Store package details.

On **macOS** and **Linux**, open the Menu Bar or System Tray status menu or run `gdp version` and `gdp doctor` in your terminal. Confirm that the local Node daemon is running and reachable before connecting an AI client or opening [GDP Web](https://gdp.methe.tech). A release shown on the website is not proof that your device has installed it.

GDP Free supports local work without a Me the Tech account. The [first-run guide](https://methe.tech/help/gdp/start-gdp-desktop-for-the-first-time/) walks through launching GDP and approving your first repository.

## Recover an installation or update

On **Windows**, Microsoft Store manages signed MSIX updates according to Store rollout availability. Open **Home → Updates → Check for Updates** and follow the Microsoft Store link when offered. Do not overwrite a Store-managed package with an unrelated updater or repeatedly uninstall and reinstall to chase a staged rollout.

On **macOS** and **Linux**, trigger **Check for Updates** from the Menu Bar or System Tray (or run `gdp update check`), then update by re-running the official `install.sh` command or installing the latest `.dmg` or `.deb` package from the Download page. Before updating or troubleshooting any package on any OS, save uncommitted work and verify that no patch or publication job is mid-flight.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Install via Microsoft Store (`winget install 9NFZG9ZRZ1Z0`) or the signed MSIX package on Windows 10 (19041+) / Windows 11.
- Installs both the native Win32 GDP Desktop workbench (`Home`, `Inspect`, `Settings`) and the background `gdp` CLI/Node runtime with automatic Store updates.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Install on Apple Silicon (M1–M4, macOS 13+) using the signed `.dmg` installer or the SHA-256 verified Terminal `install.sh` script from `mcp.methe.tech/gdp/download`.
- Runs as a native macOS Menu Bar app + `gdp` CLI; once online, use GDP Web (`gdp.methe.tech`) for the full visual Inspect, Terminal, and Settings workbench.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Install on Linux `x86_64` via the `.deb` package, `.tar.gz` archive, or SHA-256 verified `install.sh` script.
- Runs cleanly via System Tray + `systemd --user` service + `gdp` CLI; manage repositories, diffs, and checks visually in GDP Web (`gdp.methe.tech`).

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
