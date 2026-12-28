# A suggested check failed or did not run

> **Canonical Live Page:** https://methe.tech/help/gdp/suggested-check-failed-or-did-not-run/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/suggested-check-failed-oldu-veya-calismadi/](../../tr/help/help-suggested-check-failed.md)  
> **MCP `doc_id`:** `help-suggested-check-failed` · **Collection:** `help` · **Updated:** 2026-12-25

Open the exact repository in GDP Desktop or GDP Web and inspect the check ID, sandbox backend, and exit metadata to diagnose the real cause.

---

## Find the check in the selected repository

1. In GDP Desktop **Inspect** or **[GDP Web](https://gdp.methe.tech)**, select the repository that received the suggestion and open the terminal panel.
2. Check pending items and live streaming output. A queued check has not yet executed or produced a command exit status.

## Read the output, exit status, and sandbox backend

1. Inspect the exact check ID (`read_check_run_output` in MCP or the check log in Inspect / GDP Web). Separate a real test failure from a missing executable, an OS sandbox refusal, or a policy block.
2. Check the reported `sandbox_backend` and failure phase carefully:
   - **Windows WSL2 / Docker (`wsl.exe` failing inside `windows_psec_v1`):** Windows kernel AppContainer containment (`windows_psec_v1`) intentionally blocks nested WSL2 / Docker virtualization bridges. Rather than weakening sandbox security, grant repository-scoped WSL broker access (`host_wsl_broker_v1`) locally using `gdp wsl-broker` for that specific approved repository.
   - **PowerShell `ExecutionPolicy` blocks:** If a local `.ps1` script fails due to Windows PowerShell script execution policy, inspect the exact error and run the underlying explicit interpreter or signed script permitted by your local policy.
   - **Windows 10 `GDPSandbox.exe` helper errors:** Verify your Windows 10 build meets `19041+` and run `gdp doctor` to inspect kernel containment health.
   - **`ENOENT` for a sibling repo or virtual drive path in PSEC:** Check the source file inside its own approved repository. If the live check schema supports `read_only_repos`, request only the needed companion repo IDs and use explicit `@gdp-ro:<name|id>` source-root arguments. Do not assume `../sibling` works inside the isolation boundary or disable containment. See Run and read verification checks.
3. In MCP check bundles, inspect every command's admission, status, and exit code separately—sequential fail-fast stops remaining commands after an error, while parallel lanes settle independently.

## Check local policy and approvals if it did not run

1. Confirm the repository is approved and selected. If you expected unattended execution, check the repository's **Auto-Run** toggle, the active automation profile (**Manual**, **Assisted**, **Scoped Autopilot**, or **Hold My Beer**), and whether **Emergency Pause All** is active.
2. Check **Global Allowed Commands** and **Blocked Commands** in Settings (Desktop or GDP Web). Unapproved commands wait for explicit review; **Blocked Commands** always wins even if an allowlist rule also matches.

## Retry after fixing the cause—or report a reproducible bug

1. Fix the failing test, runtime environment, or narrow broker/policy requirement without bypassing GDP's security boundaries. Reconcile any still-pending check ID before re-submitting, or run a single manual check with **Run**.
2. Read the fresh result separately from patch status. Clearing the terminal (`Ctrl+L`) only clears visible output. If a check hits a reproducible GDP runtime or sandbox defect, you can send a redacted diagnostic report directly via the **Feedback** button in GDP Desktop or by explicitly asking your connected assistant to file a report through the `feedback` tool.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Inspect exact exit codes, ANSI failure output, and sandbox backend (`windows_psec_v1` PSEC kernel cage, or opt-in `host_wsl_broker_v1` via `gdp wsl-broker` for WSL2 commands) in Desktop Terminal Cockpit (`Ctrl+3`).
- Swipe right to inspect the same structured check runs and exit codes in GDP Web Terminal.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Checks on macOS execute inside the **macOS Seatbelt** (`sandbox-exec`) boundary; open GDP Web **Terminal** to expand the failing cell, inspect exit codes, and distinguish test failures from policy refusals.
- You can approve pending checks or rerun corrected commands directly from GDP Web Terminal.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Checks on Linux execute inside **bubblewrap (`bwrap`)** isolation; expand the exact check run in GDP Web **Terminal** to read stderr, exit status, and sandbox backend metadata.
- Use `gdp doctor` if `bwrap` user-namespace prerequisites need verification on your distro.

> **Surface:** `desktop` · **Category:** `troubleshooting` · **Source Reviewed:** 2026-12-07
