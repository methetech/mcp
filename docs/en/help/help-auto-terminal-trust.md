# Choose an automation mode in GDP

> **Canonical Live Page:** https://methe.tech/help/gdp/understand-auto-terminal-trust-and-run-all/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/auto-terminal-guveni-ve-run-all-anlamak/](../../tr/help/help-auto-terminal-trust.md)  
> **MCP `doc_id`:** `help-auto-terminal-trust` · **Collection:** `help` · **Updated:** 2026-12-28

Manual, Assisted, Scoped Autopilot, and Hold My Beer define clear automation scopes across Windows, macOS, Linux, and GDP Web. Auto-Run and Auto-Apply stay separate per-repository grants.

---

## Start with Run, Run All, and Inspect icon toggles

In **Settings → Automation & Execution**—available both in Windows GDP Desktop and remotely in **[GDP Web Settings](https://gdp.methe.tech/settings)** for Windows, macOS, and Linux nodes—**Default Automation Execution Profile** offers **Manual (Confirm Everything)**, **Assisted (Bounded Auto-Run)**, **Scoped Autopilot (Opt-in Repos)**, and **Hold My Beer (Fully Autonomous)**.

In **Inspect** (both Desktop and GDP Web), **Auto-Apply**, **Auto-Run**, and **Run Everything** appear as compact icon toggles with descriptive tooltips explaining their exact effect. **Run** executes the typed terminal command; **Run All** executes pending suggested checks for the selected repository rather than the command field.

## Set command rules and opt in a repository

Select the intended repository in Inspect or GDP Web. Enable **Auto-Apply** or **Auto-Run** only for work you want that repository to perform unattended, then confirm its per-repository consent under **Settings → Automation & Execution**.

**Always Run** executes the current command or selected check immediately and, only after successful execution and policy validation, adds its extracted command prefix to **Global Allowed Commands**. That allowlist applies locally across repositories on the device, but does not by itself grant Auto-Run consent to a repository. **Blocked Commands** is a local fail-closed list that blocks matching commands across every repository—including manual runs—and always overrides an allowlisted prefix.

## Understand Run Everything and Hold My Beer

- **Run Everything** is a toggle that takes effect for repositories with explicit Run Everything and Auto-Run grants. It permits bounded verification commands without individual confirmation while remaining independent of Auto-Apply. Review Auto-Apply separately before stepping away.
- **Hold My Beer (Fully Autonomous)** expands automation defaults across approved repositories after explicit confirmation: eligible incoming patches apply automatically, bounded checks run unattended, **Greenfield Package Bootstrap** allows `npm`, `pnpm`, `yarn`, or `bun` dependency installation even in fresh repositories without an existing lockfile, and policy-governed local actions (such as authorized `local.app_bridge.v1` local app tools or explicit repository-scoped WSL2 broker grants) can execute without repeated modal prompts.
- A per-repository override inside Hold My Beer affects only that repository; switching back to another profile restores your saved per-repository settings.

> Review your approved repository list before enabling Hold My Beer. Automatic patches write files, and verification commands can still produce local side effects.

## Pause and check what actually ran

Emergency Pause, **Blocked Commands**, `PathFence` repository boundaries, and OS sandbox constraints remain strictly non-overridable even under Hold My Beer.

1. Use **Emergency Pause All** in **Settings → Automation & Execution** (on Windows Desktop or remotely in [GDP Web](https://gdp.methe.tech/settings)) to suspend unattended automation immediately across every repository. Use **Resume Automation** when you are ready to continue.
2. Verify the working-tree diff, patch receipt, and individual check outputs before closing any task. Use **Dry-Run Preview** to inspect what automation would admit without modifying files.

## Read the Effective Execution Policy

Hold My Beer raises selected execution limits—for example, allowing up to 320 command arguments (instead of 64), arguments up to 10,240 characters (instead of 2,048), and up to 250 paths for initial/HMB selective Git publication while retaining automatic sensitive-file screening. Always check `inspect_limits` and the active workspace policy because client schemas or hosted payload limits can be narrower.

The **isolation profile** is separate from the automation profile. Raw shell or inline code evaluation under Hold My Beer is admitted only when verified OS kernel containment is active (**Windows PSEC**, **macOS Seatbelt**, or **Linux bubblewrap**) and permitted by local policy. If kernel containment is unavailable, GDP never silently falls back to unrestricted shell execution. Sandboxed network egress is denied by default unless explicitly granted (and stays closed in Fortress mode); brokered Git operations and authorized host brokers follow their own separate network and consent policies.

1. Open **Settings → Automation** on Desktop or GDP Web and inspect the **Effective Execution Policy** card below the command lists to review active permissions and pinned platform guards.
2. Check **Per-Repository Consent** for the exact repository selected in Inspect, because Manual, Assisted, Scoped Autopilot, and Hold My Beer can reach different admission decisions for the same command.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Configure Manual, Assisted, Scoped Autopilot, or Hold My Beer plus Allowed/Blocked command lists locally in GDP Desktop Settings → **Automation**; swipe right to see the synchronized safety-brake controls in GDP Web.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Adjust automation profiles and Hold My Beer from the macOS Menu Bar or GDP Web **Settings**; Blocked Commands and Seatbelt OS isolation always remain locally enforced on your Mac.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Manage automation profiles and safety brakes via System Tray / `gdp` CLI or GDP Web **Settings**; local fail-closed Blocked Commands and `bubblewrap` isolation cannot be weakened remotely.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
