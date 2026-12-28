# Install and Run GDP on Linux (systemd and bubblewrap)

> **Canonical Live Page:** https://methe.tech/help/gdp/linux-setup-systemd-and-bubblewrap/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/linux-kurulum-systemd-ve-bubblewrap/](../../tr/help/help-linux-install-and-systemd.md)  
> **MCP `doc_id`:** `help-linux-install-and-systemd` · **Collection:** `help` · **Updated:** 2026-12-28

Complete Linux setup guide covering ~/.local/opt/gdp installation, hardened user systemd unit, bubblewrap/Landlock isolation, user-private AF_UNIX sockets, and GDP Web.

---

## Install GDP Node and enable the user systemd service

GDP distributes Linux `x86_64` packages as both `.deb` installers and zero-root `.tar.gz` archives containing `install.sh` at `https://mcp.methe.tech/gdp/download`:

1. Extract the `.tar.gz` archive and run `./install.sh` (or install the `.deb` package on Debian/Ubuntu systems with the privileges required by your package manager; the archive installer is the rootless option).
2. `install.sh` installs binaries cleanly into `~/.local/opt/gdp` (override with `GDP_INSTALL_DIR`), symlinks `gdp`, `gdp-node`, `gdp-control`, and `gdp-tray` into `~/.local/bin`, and registers a hardened `0600` user-level `systemd` unit at `~/.config/systemd/user/gdp-node.service`.
3. The `systemd` unit never runs as root and enforces `NoNewPrivileges=yes`, `PrivateTmp=yes`, `ProtectSystem=full` (keeping `/usr`, `/boot`, and `/etc` read-only while allowing patches inside user-approved repositories under `$HOME`), and `UMask=0077`, with zero secrets in `Environment=` or `ExecStart=`.

```bash
./install.sh
systemctl --user status gdp-node.service
gdp status
gdp doctor
```

## Enable bubblewrap kernel confinement and verify socket security

Linux verification commands use `bubblewrap` (`bwrap`) for kernel namespace isolation alongside Landlock telemetry (`gdp.posix-isolation-probe.v1`):

- **Install `bubblewrap` for kernel isolation:** GDP probes `bwrap` fail-closed using `--unshare-user --unshare-net --unshare-pid --ro-bind / / --dev /dev --proc /proc -- /bin/true`. If `bwrap` is missing or unprivileged user namespaces are disabled (`/proc/sys/kernel/unprivileged_userns_clone == 0`), strict kernel isolation refuses to run rather than downgrading silently; install `bubblewrap` via your distribution package manager (`sudo apt install bubblewrap` / `sudo dnf install bubblewrap`) or choose `native_guarded` when intentionally running inside restricted containers.
- **User-private `AF_UNIX` IPC (zero TCP):** On Linux, `gdp` resolves `$XDG_RUNTIME_DIR/gdp/core.sock` (falling back to `~/.local/state/gdp/core.sock` if `XDG_RUNTIME_DIR` is unavailable or fails ownership checks). Before every request, GDP validates non-symlink parents, `S_ISSOCK`, `0600` permissions, and matching `getuid()`.
- **Credential storage:** Linked Me the Tech account tokens are stored via your desktop Secret Service keyring rather than plaintext environment variables.

> On headless Linux servers without a desktop keyring or GUI session, enable `loginctl enable-linger "$USER"` if you want `gdp-node.service` to remain running after SSH logout, and manage repositories and patches remotely via **GDP Web** (`https://gdp.methe.tech`).

## Use the Linux tray, protocol handler, and upgrade cleanly

When running on a Linux desktop environment (GNOME, KDE Plasma, or Wayland/X11 sessions):

- **Autostart tray and `gdp://` links:** `install.sh` installs `~/.config/autostart/gdp-tray.desktop` and registers `~/.local/share/applications/gdp-protocol.desktop` via `xdg-mime` for `x-scheme-handler/gdp` so browser account sign-in links route back cleanly to `gdp-control --protocol-url`.
- **Full workbench via GDP Web:** Open `https://gdp.methe.tech` to inspect diffs, review incoming patches, run checks, and toggle automation brakes backed by your local Linux `gdp-node.service`.
- **Upgrade without losing state:** Download the latest Linux `.tar.gz` and re-run `./install.sh`. The installer stops `gdp-node.service` and `gdp-tray` gracefully, replaces ELF binaries atomically under `~/.local/opt/gdp`, reloads `systemd`, and restarts the service while keeping your approved repositories and policies intact.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-26
