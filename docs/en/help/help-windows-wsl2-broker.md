# Use the Authorized WSL2 Broker on Windows

> **Canonical Live Page:** https://methe.tech/help/gdp/use-wsl2-broker-on-windows/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/windowsta-wsl2-aracisini-kullanmak/](../../tr/help/help-windows-wsl2-broker.md)  
> **MCP `doc_id`:** `help-windows-wsl2-broker` · **Collection:** `help` · **Updated:** 2026-12-26

Resolve Wsl/E_ACCESSDENIED (exit 4294967295) cleanly on Windows by granting repo-scoped non-root WSL2 broker access via gdp wsl-broker.

---

## Why WSL2 commands fail inside Windows Kernel PSEC

When GDP runs terminal verification checks inside the default **Windows Kernel PSEC (AppContainer)** isolation cage (`windows_psec_v1`), Windows intentionally blocks AppContainer processes from reaching the WSL2 COM/ALPC service. Invoking `wsl.exe --list --verbose` or a WSL-dependent script directly inside PSEC therefore returns `Wsl/E_ACCESSDENIED` with exit code `4294967295`.

Rather than silently downgrading your entire repository out of PSEC isolation, GDP provides an opt-in, host-side authorized broker (`host_wsl_broker_v1` / contract `gdp.wsl-broker.v1`) that brokers strictly allowlisted, non-root WSL2 operations while all ordinary commands remain inside the PSEC kernel cage.

## Grant and manage repository-scoped WSL2 broker access

WSL2 broker grants are stored in private local host state (`wsl-broker-grants-v1.json`, kernel-denied from PSEC) and configured explicitly per approved repository through the `gdp wsl-broker` CLI:

```powershell
# Inspect current broker grants and runtime status
gdp wsl-broker list
gdp wsl-broker status --repo <repo_id_or_path>

# Grant non-root WSL2 broker access to one approved repository
gdp wsl-broker grant --repo <repo_id_or_path> --distro Ubuntu-24.04 --user devuser --allow-noca --allow-script .tools/noca/verify-lite.ps1

# Revoke access immediately when no longer needed
gdp wsl-broker revoke --repo <repo_id_or_path>
```

- **State-root alignment:** Ensure you run `gdp wsl-broker` using the exact GDP runtime matching your active session (standard Store/Node state root vs. Dev Mode state root) and confirm `granted: true` in `gdp wsl-broker status`.
- **Allowlisted scope options:** Grants enable read-only WSL preflight (`--status`, `--version`, `--list --verbose`, `--list --quiet`) by default; add `--allow-noca` to permit allowlisted NVIDIA NOCA commands and repeatable `--allow-script <rel.ps1>` flags for reviewed repository-confined PowerShell scripts (invoked via `-File`, never inline `-Command` or `-EncodedCommand`).

> Removing a repository grant via `gdp wsl-broker revoke` immediately returns future WSL commands in that workspace to standard fail-closed `windows_psec_v1` behavior.

## Verify non-overridable security invariants

Every brokered execution enforces hard security boundaries that cannot be bypassed even under Hold My Beer:

- **Zero silent downgrade and zero root:** Unconditionally denied under `fortress` isolation and **Emergency Pause**. Never elevates privileges and strictly rejects `root` or `uid 0` (`--user root` or `-u root` is denied at validation).
- **No WSL distro mutation:** Administrative distro actions (`--install`, `--unregister`, `--shutdown`, `--terminate`, `--import`, `--export`, `--mount`) are always denied.
- **Scrubbed environment & Job custody:** Sets `WSLENV=""`, strips host secrets/tokens into a minimal system environment with an isolated temporary scratch directory, and enforces Windows Job Object custody (`active_after_teardown=0`), bounded timeouts, and bounded output capture.
- **Safe NOCA command allowlist:** Secret-revealing or destructive NOCA flags and subcommands (`credentials read/put/delete/migrate`, `vm destroy`, `gateway destroy`, `sandbox destroy`, `--skip-image-verification`, `--api-key`, `--password-stdin`) remain permanently blocked.
- **Verify live backend routing:** After granting, run `wsl --list --verbose` from Inspect Terminal or `submit_suggested_checks` and verify the receipt reports backend `host_wsl_broker_v1` with exit code `0`.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-26
