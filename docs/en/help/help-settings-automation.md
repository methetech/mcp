# Automation, Isolation, and Local AI Settings Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-automation-and-isolation/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-otomasyon-ve-izolasyon/](../../tr/help/help-settings-automation.md)  
> **MCP `doc_id`:** `help-settings-automation` · **Collection:** `help` · **Updated:** 2026-12-30

Every Local Policy setting under Settings -> Automation, including execution profiles, Windows Kernel PSEC modes, concurrency and timeout ceilings, and Ollama inference permissions.

---

## Choose execution profiles and Emergency Pause

All settings in **Settings → Automation** are `Local Policy · Persistent`: they live on your local device so remote web surfaces cannot silently escalate execution authority:

- **`automation.default_profile`** — *Default Automation Execution Profile* (default: `Scoped Autopilot`). Options: `Manual (Confirm Everything)`, `Assisted (Bounded Auto-Run)`, `Scoped Autopilot (Opt-in Repos)`, `Hold My Beer (Fully Autonomous)`. Hold My Beer enables autonomous execution across approved workspaces (including non-force `git push`, selective publish, and 5x execution limits) while still enforcing platform safety guards, PathFence, and your **Blocked Commands** list.
- **`automation.emergency_pause`** — *Emergency Pause (Global Automation Kill Switch)* (default: `Off`). Immediately halts all unattended Run Everything, Auto-Run, Auto-Apply, Local AI, and Local App Bridge operations across every repository until explicitly resumed.

## Configure the OS kernel isolation cage and network egress

GDP isolates verification commands and terminal checks at the operating-system kernel level whenever supported rather than relying solely on string filters:

- **`automation.isolation_profile`** — *Execution Isolation Cage (OS Kernel Sandbox)* (default: `Auto (Windows Kernel PSEC)`). Options:
  - `Auto (Windows Kernel PSEC)`: Runs verification workloads inside Windows 11 Kernel PSEC (AppContainer) whenever available, using scoped virtual drive roots and short AppContainer scratch temp directories so native `workerd`, Miniflare, Wrangler, and `esbuild` SQLite test suites run inside the kernel cage without granting parent-directory traversal.
  - `Native Kernel PSEC (Fail-Closed)`: Refuses execution if Windows Kernel PSEC is unavailable.
  - `Transactional (PSEC + Candidate)`: Isolates file writes inside a candidate workspace with object-bound promotion and tamper protection.
  - `Native Guarded (Job Object Only)`: Uses bounded Windows Job Object custody without AppContainer when legacy toolchains require host visibility.
- **`automation.sandbox_allow_network`** — *Allow Sandbox Network Egress (`network_required`)* (default: `Off`). Automatically enables when you accept Hold My Beer, permitting outbound network access only for commands that explicitly declare `network_required=true`. Turning it off restricts sandboxed commands to offline execution (Fortress mode always blocks network egress).

> Below the Isolation Cage selector sit **Allowed Commands (Global Auto-Run Allowlist)** and **Blocked Commands (Global Fail-Closed Blocklist)**; see the dedicated Command Rules guide for exact prefix matching rules.

## Set unattended switches and resource ceilings

Granular checkboxes and numeric ceilings bound every automated run so runaway processes cannot exhaust CPU, RAM, or wall-clock time:

- **`automation.run_everything_enabled`** — *Run Everything (All Bounded Terminal Checks)* (default: `Off`). Permits running all bounded verification commands automatically for explicitly granted repositories while keeping destructive Git operations, raw shells, and outside-repo paths blocked.
- **`automation.auto_run_enabled`** — *Auto-Run Verification Commands* (default: `Off`). Automatically runs bounded, shell-free verification checks inside repositories that hold an explicit Auto-Run grant.
- **`automation.auto_apply_enabled`** — *Auto-Apply Scoped Patches (Opt-in Repos Only)* (default: `Off`). Applies validated unified diffs automatically inside explicitly granted repositories with preflight checks and rollback snapshots; ungranted repositories still require manual approval.
- **`automation.stop_on_error`** — *Stop Verification Pipeline on First Failure* (default: `On`). Halts remaining verification steps as soon as any command exits non-zero.
- **`automation.dry_run_preview`** — *Dry-Run Preview Mode* (default: `Off`). Validates commands and tests unified diffs with `git apply --check` without mutating files or launching processes.
- **`automation.max_concurrency`** — *Automation Max Parallel Lanes* (default: `2`, range `1`–`40`; auto-boosted 5x to `10` under Hold My Beer).
- **`automation.command_budget_per_run`** — *Max Verification Commands per Run* (default: `10`, range `1`–`250`; auto-boosted 5x to `50` under Hold My Beer).
- **`automation.command_timeout_seconds`** — *Automation Command Timeout (seconds)* (default: `120`, range `5`–`3600`; auto-boosted 5x to `600` under Hold My Beer).
- **`automation.process_limit`** — *Automation Child Process Cap* (default: `4`, range `1`–`64`; auto-boosted 5x to `20` under Hold My Beer).
- **`provider_broker.cloudflare_autopilot_mode`** — *Cloudflare Safe Autopilot Mode* (default: `Strict (Manual Review)`). Options: `Strict (Manual Review)`, `Safe Prod Auto (Reversible + Snapshots)` (auto-executes reversible DNS, cache, zone, WAF, redirect, Pages deployment, and non-secret env updates with pre-change rollback snapshots), and `Full Cloud HMB (Requires Lease + HMB)` (covers reversible Cloudflare mutations while both Hold My Beer and an active timed lease are on; secrets, apex/MX/NS DNS, and destructive deletes always require manual review).
- **`provider_broker.cloudflare_autopilot_lease_until`** — *Cloudflare Autopilot Timed Lease* (default: `Inactive (0h)`). Presets: `Inactive / Revoke Lease`, `1 Hour`, `8 Hours`, `24 Hours (Recommended)`, or `7 Days (168h)`; automatically falls back to `Strict` on expiry.
- **`provider_broker.preview_default_ttl_seconds`** — *Cloud Change Approval Preview TTL (seconds)* (default: `86400` / 24 hours, range `300`–`604800`).
- **`provider_broker.autopilot_max_changes_per_10m`** — *Cloud Autopilot Circuit Breaker (max changes / 10 min)* (default: `30`, range `1`–`200`).

## Control the Local AI and Inference Broker

The bottom block of **Settings → Automation** governs GDP’s loopback-pinned local LLM broker (`local.inference.v1`) for Ollama (`127.0.0.1:11434`):

- **`local_inference.enabled`** — *Enable Local AI / Inference Broker* (default: `On`). Master kill switch for local model discovery, direct native inference, batch jobs, and Ollama agent sessions; disabling it stops all local AI even under Hold My Beer.
- **`local_inference.permission_mode`** — *Local AI Permission Mode* (default: `Inherit GDP Policy`). Options: `Inherit GDP Policy (HMB)` (follows Hold My Beer for approved repos), `Discovery Only` (restricts calls to read-only inventory), and `Explicit Scope Toggles` (enforces only the individual checkboxes below).
- **`local_inference.allow_discovery`** — *Allow Local Model Discovery (Ollama)* (default: `On`). Permits read-only inventory, digest inspection, and health checks on loopback `127.0.0.1:11434`.
- **`local_inference.allow_inference`** — *Allow Direct Native Local Inference* (default: `Off`). Permits single-turn local LLM inference without shell or tool execution when Hold My Beer is off or Explicit Scopes is active.
- **`local_inference.allow_batch`** — *Allow Local Batch Inference Jobs* (default: `Off`). Permits durable manifest-driven batch inference with checkpointing and resume.
- **`local_inference.allow_agent_session`** — *Allow Local LLM Agent Sessions (Ollama)* (default: `Off`). Separately gates multi-turn External Agent Runtime sessions backed by Ollama models so native inference never implicitly grants agent autonomy.
- **`local_inference.max_concurrency`** — *Local AI Max Concurrent GPU Jobs* (default: `1`, range `1`–`4`). Shared semaphore across native inference, batch jobs, and local Ollama agent sessions to prevent VRAM exhaustion.
- **`local_inference.max_keep_alive_seconds`** — *Local AI Max Keep-Alive Ceiling (seconds)* (default: `300`, range `0`–`3600`). Caps the maximum model residency `keep_alive` duration remote callers may request.

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-30
