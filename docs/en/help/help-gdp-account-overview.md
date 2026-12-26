# Use your Me the Tech account in GDP

> **Canonical Live Page:** https://methe.tech/help/gdp/understand-your-gdp-account/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-hesabinizi-anlamak/](../../tr/help/help-gdp-account-overview.md)  
> **MCP `doc_id`:** `help-gdp-account-overview` · **Collection:** `help` · **Updated:** 2026-12-25

GDP Free supports local work without an account. Signing in links your Windows, macOS, or Linux node to remote MCP clients, GDP Web, and account-specific plan limits.

---

## Choose how to connect

GDP Desktop supports local repository work without signing in or linking an account—simply choose **Continue without Account** on the **Home** screen and open your repository in **Inspect**.

For account-linked remote access across ChatGPT, Claude, other MCP clients, and **[GDP Web](https://gdp.methe.tech)**, sign in with your Me the Tech account. On Windows, open **Home → Account**: use **Sign In** to complete browser OAuth (or resume a pending sign-in), open **GDP Web** or **Manage** from the bottom of the Account card, and use **Sign Out** in the top-right corner of the Account card whenever you want to unlink the device. On macOS and Linux, sign in or out from the native Menu Bar / System Tray menu or run `gdp login`. When browser authorization offers **Continue in GDP Desktop**, complete the `gdp://` handoff so your local node binds directly to your account.

## Check account, plan, and live devices on the website

Sign in to the [GDP Cloud account workspace](https://methe.tech/profile/gdp-cloud) with the same Me the Tech account. **GDP Cloud subscription** displays **Subscription details** (plan, status, billing provider, and quota-period dates), **Resource usage** (monthly Gateway Token budget, used amount, and remaining balance), and **Plan limits**. **Your GDP devices** lists every paired Windows, macOS, and Linux node along with its reported online status.

For live day-to-day repository work, terminal checks, and remote device settings across all platforms, open **[GDP Web](https://gdp.methe.tech)**. When renaming or revoking a device in Your GDP devices, inspect pending work first. For an unreachable device, confirm GDP Desktop or GDP Node is running and that the intended repository is approved. Revoking account access and stopping the local worker are separate actions; neither proves pending work completed.

## Read the local outcome in Inspect

Select the intended repository in GDP Desktop **Inspect** or [GDP Web](https://gdp.methe.tech). Read the incoming patch, working-tree diff, and terminal output directly. An active subscription or an online device does not prove what changed inside a repository.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- The sidebar **Account • Ready (Hesap Hazır)** indicator and Home **Account** card confirm whether GDP Desktop is linked to Me the Tech Cloud or running in accountless Local Mode.
- Swipe right to see your linked fleet, approved repos, and active plan state in GDP Web Overview.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Sign in or switch accounts from the macOS Menu Bar (or `gdp login` / `gdp logout`), then open **GDP Web Overview** to inspect account-wide device bindings and entitlements.
- Local repository approval authority always stays pinned on your Mac, never escalated by the cloud profile.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Authenticate via System Tray or `gdp login` (`gdp status` shows active account binding), and monitor linked nodes and usage in **GDP Web Overview**.
- Accountless Local Mode remains available on Linux whenever you only need local CLI or single-machine workflows.

> **Surface:** `cloud` · **Category:** `reference` · **Source Reviewed:** 2026-12-07
