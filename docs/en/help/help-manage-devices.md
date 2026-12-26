# Manage your GDP devices

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-gdp-desktop-devices/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-cihazlarini-yonetmek/](../../tr/help/help-manage-devices.md)  
> **MCP `doc_id`:** `help-manage-devices` · **Collection:** `help` · **Updated:** 2026-12-25

Manage paired Windows, macOS, and Linux nodes from GDP Cloud and GDP Web. Each device reports its OS, install channel, and version; canary exports contain diagnostic metadata only.

---

## Open your account device list and GDP Web

Open the [GDP Cloud account workspace](https://methe.tech/profile/gdp-cloud) with the Me the Tech account linked to your GDP installations. Under **Your GDP devices**, review each paired Windows, macOS, and Linux node's display name, operating system, distribution channel (`store`, `macos_app`, `linux_deb`, `linux_tar`), installed version, connection status, and last-seen time before making changes.

For live day-to-day supervision—including switching active nodes, inspecting repositories, adjusting automation or MCP tool settings, and issuing remote node restarts—open **[GDP Web](https://gdp.methe.tech)**. Remember that a recent last-seen timestamp reflects the last reported heartbeat, not proof that a specific patch or check is currently executing.

## Rename or revoke one device

Use **Rename** beside the exact device in **Your GDP devices** to give each Windows, macOS, or Linux machine a clear label (such as your laptop versus workstation). Use **Revoke** only when you intend to remove that machine's account-linked access; the site asks for confirmation and immediately refreshes the device list.

Revoking account access does not uninstall GDP or delete any repository files on that computer, and it is distinct from stopping the local Node process. Check for pending patches or checks and verify the exact device ID before revoking.

## Export and review device information

Use **Export canary snapshot** in **Your GDP devices** to download `gdp-multidevice-canary-snapshot.json`. This privacy-safe projection includes node count and `routing_enforced` state; node IDs, online status, client version, source fingerprint, routing epoch, and runtime generation; and workspace IDs with active state, branch, HEAD, dirty state, and project association. It omits device display names, last-seen timestamps, repository file contents, and Activity events.

**Recent device activity** appears separately on the account page and records recent device security events. If an expected machine is missing, refresh the list and confirm that GDP on that device is running and signed into the exact same Me the Tech account.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
