# Run and read verification checks in Inspect

> **Canonical Live Page:** https://methe.tech/help/gdp/run-tests-and-checks/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/testleri-ve-kontrolleri-calistirma/](../../tr/help/help-run-checks.md)  
> **MCP `doc_id`:** `help-run-checks` · **Collection:** `help` · **Updated:** 2026-12-28

Run executes the typed command; Run All executes pending suggested checks for the selected repository. Both Desktop Inspect and GDP Web stream live check output and never replace diff review.

---

## Run a command or review pending checks

1. Open **Inspect** in Windows GDP Desktop or **[GDP Web](https://gdp.methe.tech)** (essential for macOS, Linux, and remote work), select the intended repository, and open the terminal panel.
2. For a manual check, type a command such as `git diff --check` and choose **Run**.
3. For queued suggestions from an AI client, review the pending list for the selected repository—approving or rejecting items directly from Desktop or GDP Web—and choose **Run All** when ready.

> **Run** requires a non-empty command. **Run All** executes pending suggested checks for the selected repository; it does not execute text typed in the manual input field.

## Read live streaming output and exact check evidence

1. Long-running checks stream live output into the Inspect and GDP Web terminals as they execute, with per-command timeouts, optional repo-relative working directories (`cwd`), and persistent repository caches to keep repeated builds fast.
2. Check the exact repository, command, exit status, and sandbox backend in the result. An exit status of `0` indicates the command passed according to its own checks (even with empty stdout). Read any nonzero exit code or policy block before retrying.
3. For local preview servers launched under bounded checks, wait for the reported loopback `service_ready` signal rather than assuming a port is open immediately. Always verify code changes in **Diff Preview** separately—a passing check proves only what that command tested.

When a connected MCP client submits `submit_suggested_checks`, group related checks in one `checks` array—using sequential fail-fast for dependent steps, or optional `execution_mode: "parallel_lanes"` for independent checks across separate local verification lanes within your node's configured concurrency, directory, and service policy. Keep the exact check IDs, wait with `await_gdp_cycle`, read full recorded stdout/stderr and metadata via `read_check_run_output`, and use `cancel_operation` (or the Inspect / GDP Web cancel control) to stop a stuck command or cancel an entire lane cleanly. A completed batch or a passing sibling check never proves a blocked, skipped, or cancelled check passed.

## Use approved read-only companion repositories

A build can run in one selected repository while reading explicit companion repositories. When `supports_read_only_repos` is reported and the live `submit_suggested_checks` schema exposes `checks[].read_only_repos`, include up to four approved companion `repo_id` values and pass each source root as a separate argv token such as `@gdp-ro:shared-library`. The target remains the only writable repository; use repo-relative output paths. A registered sibling is not implicitly readable, and this option neither transfers patch/Git permission nor disables PSEC. Recheck the actual command receipt and exit code.

For example, a check using `command: ["node", "scripts/build.mjs", "--source", "@gdp-ro:shared-library", "--out", ".tmp/preview"]` with `read_only_repos: ["<approved companion repo_id>"]` is still one check on one target repository. The build script must support a source-root argument.

## Choose whether checks should run unattended

Use **Run** for one-off commands. **Always Run** executes the current command or selected check now and, only after successful execution and policy validation, adds its extracted prefix to **Global Allowed Commands**. That allowlist is local to the device and does not grant Auto-Run consent to a repository by itself. Review the prefix and the repository's **Auto-Run** toggle before enabling unattended runs.

> Clearing the visible terminal lane (`Ctrl+L`) does not cancel running jobs or remove pending checks.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop’s Terminal Cockpit (`Ctrl+3`) streams live command output across Main and Auxiliary lanes under Windows PSEC — swipe right to view the equivalent live Terminal Cockpit in GDP Web.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Open GDP Web **Terminal** to watch live Seatbelt-sandboxed check runs on your Mac, approve queued commands, and read full stdout/stderr receipts with exit codes.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Open GDP Web **Terminal** to stream live `bubblewrap`-sandboxed test runs on your Linux machine, approve pending suggested checks, and capture structured verification receipts.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
