# GDP Release Notes & Changelog

> **Canonical Live Page:** https://mcp.methe.tech/gdp/releases  
> **Turkish Version:** [https://mcp.methe.tech/gdp/surum-notlari](../../tr/reference/gdp-releases.md)  
> **MCP `doc_id`:** `gdp-releases` · **Collection:** `reference` · **Updated:** 2026-12-31

Complete changelog across all 14 published GDP releases including v1.0.14.0 (new features, improvements, fixes, security).

---

Official Git Diff Patcher (GDP) release history (14 published releases). Latest release: **v1.0.14.0**.

## v1.0.14 (Build 1.0.14.0 · 2026-12-31 · 21.5 MB)

*GDP Core for Windows — 1.0.14.0 (synchronized with macOS & Linux 1.0.14.0)*

### New

- Persistent Hibernating WebSocket Wake: Account-mode resident loops now hold a pure-stdlib TLS WebSocket wake channel with 45s edge-handled keepalive pings, 55m clean rotation, instant wake-on-work push, and automatic fail-open to 80s HTTPS long-poll—sharply cutting idle network wakeups and cloud overhead across Windows, macOS, and Linux.
- 80s Idle Long-Poll Window: extended Account and Gateway idle long-poll windows to 80 seconds while keeping sub-10 ms local shutdown/abort interruption and strict lease safety margins.
- Cloudflare Pages GitHub Integration & Diagnostics: preview_pages_create_project supports GitHub repository source and build configuration, pages_delete_domain supports safe domain removal, and Pages deployment failure logs expose richer allowlisted diagnostics.

### Fixed

- Cross-Platform Runtime Boundary Parity: removed Windows-only core imports from gdp_node CLI and GCP console operations so Windows, macOS arm64, and Linux x86_64 share identical strict runtime boundaries.

### Security

- Preserved fail-closed OS kernel isolation (Windows PSEC, macOS Seatbelt, Linux bubblewrap), DPAPI/Keychain/Secret Service custody, zero secret exposure over WebSocket or logs, and zero-dev-leak tri-platform packaging.

## v1.0.13 (Build 1.0.13.0 · 2026-12-29 · 21.3 MB)

*GDP Core for Windows — 1.0.13.0 (synchronized with macOS & Linux 1.0.13.0)*

### New

- Safe Cloud Autopilot & Unified Settings: configure Cloudflare Safe Prod Autopilot, timed leases, 24h default preview TTL (up to 7d via preview_ttl_seconds), and circuit-breaker limits in GDPShell Settings, GDP Web, or gdp cloud autopilot.
- Persistent Cloudflare API Token & Multi-Op Approvals: enroll a local DPAPI-sealed scoped Cloudflare token via gdp cloud token-connect, extend OAuth TTL to 30m, and approve pending Cloudflare + GCP previews together on one local 127.0.0.1 review screen.
- Conditional Atomic D1 SQL Mutations: preview and apply parameterized single-statement D1 INSERT/UPDATE/DELETE queries with DB-clock guards, multi-table EXISTS, just-in-time preconditions, and automatic Time Travel bookmarks.
- Google Cloud Console & On-Device Secret Sync: inspect multi-project GCP Billing, Services, ETag-guarded IAM, Cloud Run, Secret Manager metadata (names only), OAuth brands, Apps Script, and rotate shared secrets on-device across GCP Secret Manager, Cloudflare Pages, and Apps Script without MCP secret exposure.

### Fixed

- Native workerd/Miniflare/esbuild Tests in Kernel PSEC: scoped virtual roots and short AppContainer scratch temp pass local workerd D1 suites with zero PSEC weakening.
- Clean Quit GDP & Smaller Package: flush outbox before shutdown quiesce and prune unused runtime modules (39 files, 21.31 MB MSIX).

### Security

- Preserved fail-closed Kernel PSEC isolation, zero secret exposure, DPAPI/Keychain/Secret Service custody, and zero-dev-leak packaging.

## v1.0.12 (Build 1.0.12.0 · 2026-12-29 · 21.1 MB)

*GDP Core for Windows — 1.0.12.0*

### New

- Faster Startup & Lower Idle Overhead: lazy-loaded capability executors and zero-import capability manifest cut cold resident startup latency by ~70% and avoid loading unused cloud/provider modules at idle.
- Lower Idle Cloud & Local IPC Cost: extended resident workspace re-advertise cadence (180s -> 600s) and long-poll window (35s -> 40s), throttled background-window shell polling and idle terminal refreshes, and reduced Account-mode daemon wakeups across Windows, macOS, and Linux.
- Tri-Platform Zero-Bloat Packaging: trimmed unused Python stdlib extensions from Windows MSIX, excluded Windows-only Core/Release modules from macOS & Linux bundles, and replaced Linux SecretStorage + cryptography wheel with pure jeepney + OpenSSL 3 ctypes across all three platforms.

### Fixed

- Reliable Quit GDP & Faster Filesystem Reads: hardened local shutdown teardown so Quit GDP exits cleanly without hanging, and expanded bounded multi-file read and repo intelligence capabilities.

### Security

- Preserved fail-closed OS kernel isolation (Windows PSEC, macOS Seatbelt, Linux bubblewrap), OS-attested MSIX package identity, DPAPI / macOS Keychain / FreeDesktop Secret Service (RFC 2409 DH + HKDF-SHA256 + OpenSSL 3 AES-128-CBC) secret protection, and zero-dev-leak packaging across all platforms.

## v1.0.11 (Build 1.0.11.0 · 2026-12-27 · 21.2 MB)

*GDP Core for Windows — 1.0.11.0*

### New

- Unified Single-Runtime Package (~70% Smaller): consolidated GDP Core, control, and Node runtimes into one shared runtime backed by bundled OpenSSL 3—cutting installed disk footprint from ~180 MB to ~55 MB, shrinking Store downloads from ~68 MB to ~21 MB, speeding up startup, and enabling shared RAM pages across GDP processes.
- External Agent Runtime V2 (Codex & Antigravity): multi-home disk indexer and read-only timeline observer sorted by real timestamps, surfacing session titles, message counts, published thought summaries, and masked tool/command timelines without sending a message.

### Fixed

- Local Page Capture on Windows 11 & Chrome 159+: resolved Python 3.12+ temporary-directory ACL restrictions and modern Chrome launcher-stub timing races so local preview PNG captures succeed reliably while preserving exact loopback origin isolation.
- Clearer Local Preview Diagnostics: unreachable preview ports and non-2xx responses now return explicit precondition messages instead of generic internal errors.

### Security

- Preserved fail-closed OS kernel isolation (Windows PSEC, macOS Seatbelt, Linux bubblewrap), OS-attested MSIX package identity, DPAPI/Keychain secret protection, and zero-dev-leak Store packaging.

## v1.0.10 (Build 1.0.10.0 · 2026-12-27 · 68.3 MB)

*GDP Core for Windows — 1.0.10.0*

### New

- First-Class Unity & Blender Local App Bridge: exact project-version matching (prevents unintended Unity upgrades), Unity C# Domain Reload port recovery, crash-safe .cs/.meta cleanup, expanded safe app script extensions, and Blender/Unity export provenance manifests.
- Unified Cloudflare Platform v2: additive OAuth scopes and controlled D1, Pages, Workers, R2, KV, DNS, WAF, Cache, and Turnstile operations with production SHA-256 approvals and trigger-aware atomic D1 migrations.
- C# Patch Guard: deterministic offline C# syntax validation, corruption/conflict detection, and per-file SHA-256 provenance during patch apply.

### Fixed

- Windows PSEC Virtual Root: scoped temporary drive roots allow Wrangler/esbuild builds inside the kernel AppContainer without granting parent-directory traversal.
- GitHub Remote Bootstrap: uses host-side gh credential helper with idempotent origin reuse and clear auth diagnostics.
- D1 Atomic Migrations: removes D1-forbidden PRAGMA calls and supports zero-replay receipt reconciliation.
- Desktop Theme Isolation: eliminates RichEdit color leakage across Diff Preview, Patch Input, Terminal, and detached windows.

## v1.0.9 (Build 1.0.9.0 · 2026-12-25 · 67.3 MB)

*GDP Core for Windows — 1.0.9.0*

### New

- Universal Local Application Bridge (local.app_bridge.v1): zero-dependency local execution layer enabling GDP’s hosted MCP tools to discover, launch, attach to, inspect, and automate locally installed desktop and engine apps across Windows, macOS, and Linux without per-app Node updates.
- Zero-Plugin Blender Integration (3.x–5.x): run live GUI or headless sessions, inspect scenes, execute undo-safe Python scripts, import/export workspace assets, and capture native viewport renders with no third-party add-ons or uvx.
- Cross-App Extensibility: supports inline CLI arguments, PathFenced staged workspace files, async single-instance handoffs, slow-boot sessions, already-running attach, multi-image PNG/JPEG/WebP capture, and loopback HTTP, TCP, and WebSocket RPC.
- Local Policy CLI: manage app permissions via gdp app-bridge list|grant|revoke, with frictionless execution when Hold My Beer is enabled.

### Security

- Enforces non-overridable guardrails even under Hold My Beer: Emergency Pause always blocks, shells/terminals/interpreters remain forbidden, child environments strip secrets, workspace access stays PathFenced, loopback RPC stays pinned to 127.0.0.1 with zero redirects, and Windows Job Objects prevent orphan processes.

## v1.0.8 (Build 1.0.8.0 · 2026-12-25 · 66.7 MB)

*GDP Core for Windows — 1.0.8.0*

### New

- Authorized WSL2 & NOCA Broker: opt-in, repository-scoped, non-root WSL2 preflight, NOCA CLI, and allowlisted repository script execution managed through gdp wsl-broker CLI and Core IPC.
- Initial GitHub Publication & Private Remote Bootstrap: raised initial publication review capacity to 250 paths for new repositories with sensitive-file screening and host-brokered private GitHub creation.
- Live Check Streaming & Preview Services: added live output streaming for running checks, per-command timeouts, confined repo-relative working directories, persistent repo caches, and approved-port loopback preview services.

### Improved

- Cross-Platform 1.0.8.0 Alignment: unified Windows, macOS, and Linux node reporting with explicit platform/channel metadata, macOS/Linux repository removal, native gdp:// activation consent, and clean in-place Linux service upgrades.
- Workspace & Git Inspection: fs.list.v1 now includes bounded non-ignored empty directories, and read-only git symbolic-ref is allowed without enabling ref mutations.

### Fixed

- Fixed PowerShell UnauthorizedAccess ExecutionPolicy errors on repo-local scripts inside the Windows PSEC sandbox.
- Fixed CLI-to-Core state-root routing and dispatcher policy verification for authorized WSL broker commands.

### Security

- Preserved fail-closed OS kernel isolation (Windows PSEC, macOS Seatbelt, Linux bubblewrap), WSLENV="" secret isolation, Job Object process custody, fortress/emergency-pause enforcement, and zero-dev-leak Store packaging.

## v1.0.7 (Build 1.0.7.0 · 2026-12-23 · 66.0 MB)

*GDP Core for Windows — 1.0.7.0*

### New

- Unified Home & Updates Hub: merged Overview, Connections, and Updates into one workspace with direct Sign In or accountless setup, live diagnostics, and a read/unread inbox.
- Web Terminal Approval & Full Settings: approve or reject pending checks in GDP Web, run Web terminal commands in the local sandbox, and configure full device policies remotely.
- Greenfield Package Bootstrap: install npm, pnpm, yarn, or bun packages in new repos under Hold My Beer without a pre-existing lockfile.
- Read-Only Plan Runner & Shared Core: added bounded fs.plan.v1 execution for faster AI analysis on a unified 1.0.7.0 core shared with macOS and Linux.

### Improved

- Fast Inspect & Lazy Diffs: instant cached tab switches and diff previews with lazy loading instead of truncating long diffs.
- Streamlined Desktop Shell: matching GDP Web icon toggles with tooltips, dynamic window titles, compact collapsible sidebar, and cleaner keyboard navigation.
- Lower Idle Overhead: longer idle polling, endpoint backoff, and fairer outbox scheduling cut background traffic and CPU use.

### Fixed

- Fixed Inspect bugs where uncommitted files vanished on large repos or rapid tab switches snapped back to prior tabs.
- Fixed Open GDP CLI launch, lane dropdowns, exit-status icons, and per-repo Hold My Beer overrides.

### Security

- Preserved fail-closed PSEC isolation, DPAPI secret storage, emergency-pause and blocklist checks on Web runs, and zero-dev-leak packaging.

## v1.0.6 (Build 1.0.6.0 · 2026-12-17 · 66.4 MB)

*GDP Core for Windows — 1.0.6.0*

### New

- Inspect All Files & Clean Source Preview: switch between uncommitted Git changes and the full repository tree, preview committed source files in-place, and open files in your default editor.
- Synchronized Workbench Bridge & Check Status: added CAS-fenced remote workbench intents and single-RPC node verification status to keep Desktop, Web, and CLI aligned.
- Terminal Lane Control & CLI Parity: added lane and bulk terminal cancellation, preserved Git porcelain status columns, added read_patch inspection, and expanded gdp CLI parity.

### Improved

- Unified Settings Sync: refined Desktop/Web/CLI settings classification, offline cache resilience, and instant policy/layout updates.
- Inspect & Native Shell: bounded 2-pane file/patch splits, cleaner overflow menus, UTF-8 decoding fixes, and smoother Win32 rendering.
- Authorized Chrome Broker: improved consent lifecycle handling, live native target-creation checks, and background tab reliability.

### Fixed

- Fixed packaged Store discovery of GDPSandbox.exe so isolated execution works reliably on clean Windows 10 and Windows 11 installs.
- Fixed same-repository read permissions under PSEC + Hold My Beer automation and hardened fs_deny coalescing.
- Fixed 20+ audited edge cases across IPC validation, sandbox Unicode paths, and runtime recovery.

### Security

- Preserved fail-closed PSEC kernel isolation, Windows DPAPI secret protection, and zero-dev-leak Store packaging.

## v1.0.5 (Build 1.0.5.0 · 2026-12-13 · 63.7 MB)

*GDP Core for Windows — 1.0.5*

- Hold an Inspect navigation arrow to keep scrolling through repository tabs.
- Terminal, diff preview, and patch input keep their zoom level. Diff preview and patch input have a word wrap toggle.
- Patch preparation preserves trailing blank context lines, and repository checks report temporary access failures more clearly.
- Background Chrome research keeps its work tab off the tab strip.
- Updated the bundled Windows Python runtime and dependencies.

## v1.0.4 (Build 1.0.4.0 · 2026-12-11 · 61.4 MB)

*GDP Core for Windows — 1.0.4*

### Fixed

- Long terminal output keeps its scroll position as new output arrives.
- In Inspect, hold a dragged repository tab at either edge to move it past tabs that are off-screen.
- The resident client recovers when an outbox item can no longer be looked up, so older items do not keep blocking newer work.

## v1.0.3 (Build 1.0.3.0 · 2026-12-11 · 61.3 MB)

*GDP 1.0.3.0 introduces local LLM inference integration, multi-profile browser broker support, and major Inspect Workbench reliability and security improvements.*

### New

- Local LLM Runtime & Secure Local Inference Broker (Ollama support with model digest pinning, durable checkpointed batch execution, hard cancellation, GPU concurrency limits, and Desktop Settings controls) while keeping PSEC sandbox isolation intact.
- Multi-profile Authorized Chrome Broker with per-profile tab isolation.
- Locally approved Cloudflare Pages deployment diagnostics and binding inventory reads over scoped OAuth grants.
- Fenced Git publication reconciliation and unresolved-publication retention pinning.
- Native bounded projections for Git status, activity summaries, check history, and task-context history.

### Improved & Fixed

- Fixed Inspect Workbench queue compaction ordering (newest-first), cross-process blob GC locking, blob reuse timestamp refresh, and repository-isolated missing-blob recovery while keeping SHA-256 tamper and rollback verification strictly fail-closed.
- Inspect Workbench audit fixes: per-file Unapply targeting, rollback snapshot ordering, terminal toolbar layout, and responsive Win32 shell geometry.
- Eliminated privacy placeholder leakage across hunk restore, patch queue persistence, and literal aliasing.
- Transport batch codec validation and PSEC sandbox fs_deny coalescing.

## v1.0.2 (Build 1.0.2.0 · 2026-12-07 · 59.2 MB)

*GDP 1.0.2.0 focuses on layout responsiveness, lower disk I/O, real-time Settings consistency, and runtime reliability.*

### Improved

- Responsive multi-DPI and compact-window layouts across Overview, Connections, Inspect, Settings, and Updates (including collapsed and expanded sidebar states).
- Streamlined Connections toolbar with balanced button rows and removal of the redundant Copy MCP URL button.
- Migrated the local operation journal to SQLite WAL storage with sidecar blobs to reduce disk writes and improve responsiveness.
- Improved native cloud settings sync and scoped reset behavior.
- Web settings shortcuts now open directly at https://gdp.methe.tech/settings.

### Fixed

- Real-time sync between the system tray menu and Settings when hiding or showing the tray icon, preserving unrelated unsaved edits.
- Multi-field numeric validation and reliable Settings Apply/Reset refreshes.
- Better status responsiveness under load, clearer timeout vs stopped Core reporting, improved automatic recovery, and smarter transport backoff.
- Live terminal output, expanded toolbar layout, and sandboxed check environment reliability.

## v1.0.1 (Build 1.0.1.0 · 2026-12-03 · 52.7 MB)

*GDP Core for Windows — 1.0.1.0*

### New

- First public Microsoft Store signed MSIX release with lightweight Web Installer (GDP Installer.exe) and winget support.
- Local Git diff preview, selective patch review, and safe apply workflow with no account required.
- Optional account linking for compatible remote MCP clients. Local coding agent support depends on the installed runtime, configuration, and policy.

### Compatibility

- Supports Windows 10 (build 19041 or later) and Windows 11 on 64-bit (x64) systems.
- Package updates are delivered through Microsoft Store.
