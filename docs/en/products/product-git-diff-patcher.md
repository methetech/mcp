# Git Diff Patcher (GDP)

> **Canonical Live Page:** https://mcp.methe.tech/gdp  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp](../../tr/products/product-git-diff-patcher.md)  
> **MCP `doc_id`:** `product-git-diff-patcher` · **Collection:** `products` · **Updated:** 2026-12-26

Connects supported AI clients to repositories, tools, terminals, and workflows on your own machine.

---

**AI-Assisted Local Work System** (LIVE · LOCAL EXECUTION)

Connects supported AI clients to repositories, tools, terminals, and workflows on your own machine.

GDP gives supported AI clients a controlled way to work with repositories, tools, terminals, and workflows on your own machine. GDP Desktop applies the local rules you set.

## Key Highlights

- Local work in GDP Desktop
- 106 tools in the GDP product catalog
- Patch Doctor & Verification

## Execution & Trust Boundary Layers

1. **AI Provider (Model & Reasoning):** Your supported AI environment (ChatGPT, Claude, Codex, Gemini, Antigravity, or local LLM). The model does not need to run locally.
2. **Managed MCP Gateway (Connection & Routing):** Coordinates OAuth 2.1 identity, target context, and bounded routing without executing repository or machine work.
3. **GDP Desktop / Node (Local Policy & Execution):** Runs eligible work on your own machine under your explicit approval and automation policy (Manual, Scoped Autopilot, Hold My Beer, Emergency Pause).
4. **Your Machine (Repos, Tools & Workflows):** Local Git repositories, sandboxed terminal, typed local application tools, local LLMs (`local_model`), and explicitly enrolled cloud connections.

## Operational Capabilities

- **Repository & Codebase Synthesis:** Deep workspace reconnaissance, bounded multi-file reading, AST/regex search, and structural diff generation grounded in live working-tree truth.
- **Patch Doctor & Recovery Planning:** Diagnoses malformed diffs, repairs rejected hunks before files are modified, builds explicit recovery plans, and proves exact applied patch SHA-256 hashes.
- **Sandboxed Terminal Execution:** OS-native kernel isolation (`windows_psec_v1`, macOS Seatbelt, Linux bubblewrap) + opt-in WSL2 broker with streamed live output and deterministic exit receipts.
- **Typed Local Application Bridge:** Discover and inspect Blender, Unity, Unreal Engine and Godot via `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets` and `run_local_app_script`. Verify the selected app, profile, runtime and local permissions before executing.
- **Multi-Node Fleet & Agent Coordination:** Target exact online devices across Windows, macOS, and Linux, preserve Task/Lane checkpoints across AI providers, and orchestrate local coding agents via `external_agent`.

## Supported Platforms & Surfaces

- **Windows (GDP Desktop + Node):** Native Win32 workbench (`Home`, `Inspect`, `Settings`) via Microsoft Store MSIX or `winget install 9NFZG9ZRZ1Z0`.
- **macOS (Apple Silicon arm64):** Native GDP Node + Menu Bar app + `gdp` CLI (`curl -fsSL https://methe.tech/gdp/downloads/macos/install.sh | bash`) paired with GDP Web.
- **Linux (x86_64):** Native GDP Node + System Tray / `systemd --user` + `gdp` CLI (`curl -fsSL https://methe.tech/gdp/downloads/linux/install.sh | bash` or `.deb`) paired with GDP Web.
- **GDP Web (`https://gdp.methe.tech`):** Browser workbench for live diffs, repository explorer, streaming terminal checks, approvals, and device settings across all three operating systems.

## Zero-Markup Guarantees

- **Your AI subscription stays yours:** Bring your own ChatGPT, Claude, Codex, Gemini, Antigravity, or local LLM with **0% AI token markup**.
- **Start free, upgrade anytime:** Free ($0/mo, 15M Gateway Tokens, 3 computers), Lite ($2/mo), Plus ($5/mo), Pro ($10/mo), Enterprise (custom). See `gdp-pricing` for full limits.
- Full Pricing: [mcp.methe.tech/gdp/pricing](https://mcp.methe.tech/gdp/pricing) · Download: [mcp.methe.tech/gdp/download](https://mcp.methe.tech/gdp/download) · Releases: [mcp.methe.tech/gdp/releases](https://mcp.methe.tech/gdp/releases) · Tool Atlas: `gdp-tool-atlas-overview`

## Frequently Asked Questions

Overview of Git Diff Patcher (GDP), how it replaces chat copy-paste workflows, and how this page relates to mcp.methe.tech/gdp.

### What does Git Diff Patcher (GDP) actually do?

Git Diff Patcher (GDP) connects supported AI clients such as ChatGPT and Claude to repositories, files, tools, and terminals on your own machine. Instead of copy-pasting fragile code snippets from chat, the AI submits structured patch and verification requests that execute locally under your approval policy.

### How is Git Diff Patcher (GDP) better than copy-pasting code from ChatGPT or Claude?

Copy-pasting from chat misses surrounding file context, drops lines on large diffs, and provides zero test verification. GDP reads live repository state, stages atomic diffs through Patch Doctor, runs your local tests or linters, and returns verifiable results before anything is committed.

### Does GDP upload my source code or execute terminal commands on Me the Tech servers?

Repository edits, patch verification and terminal checks run on your selected authorized GDP Desktop or Node on Windows, macOS or Linux under local policy. The hosted GDP Execution MCP at https://mcp.methe.tech/gdp/mcp coordinates identity and bounded routing. Approved repository reads and tool results may be returned to the connected AI client through that route; do not assume that all content stays on your device. The separate public documentation MCP has no local execution authority.

### What is Patch Doctor inside GDP and why does it matter?

Patch Doctor diagnoses malformed diffs before application and may propose bounded hunk repair or recovery. Separately check local application and verification receipts and the actual working tree; preflight is not a success guarantee.

### Does GDP include or mark up my OpenAI or Anthropic subscription?

No. GDP never resells AI model access or adds token markups. Free local GDP starts at $0/month, and optional paid Gateway plans (Lite $2/mo, Plus $5/mo, Pro $10/mo) only expand managed gateway capacity, connected sessions, and queue priority.

### What is the difference between this product page and mcp.methe.tech/gdp?

This page summarizes GDP inside the Me the Tech product portfolio. The dedicated technical platform at mcp.methe.tech/gdp hosts the interactive Tool Atlas, runtime documentation, setup guides, pricing calculator, and the production MCP endpoint.

### Does GDP only apply code patches?

No. Authorized routes also support repository and batch context reads, local checks, evidence verification, visual inspection, local tool bridges and scoped cloud operations. Local policy, connection and approval apply to each capability. Current guides: https://methe.tech/help/.

### What do I need to install to start using Git Diff Patcher (GDP)?

Install GDP Desktop on Windows or the native GDP Node on supported macOS or Linux; use GDP Web for visual review on macOS/Linux. GDP Free supports local use without an account. Remote AI clients use the authorized GDP execution endpoint https://mcp.methe.tech/gdp/mcp.

### How is GDP different from Cursor, Windsurf, or Claude Code?

Cursor, Windsurf, and Claude Code are AI code editors or CLI agents that bundle editing into one specific environment. GDP is a local-first AI operations control plane that lets your existing AI clients (such as ChatGPT or Claude) inspect repositories, stage verified patches via Patch Doctor, and run bounded terminal checks under explicit local approval policies.

### Which operating systems support GDP Desktop and connected AI clients?

GDP supports Windows 10 (build 19041+) and Windows 11 with native GDP Desktop, macOS Apple Silicon (macOS 13+) with GDP Node and Menu Bar, and Linux x86_64 with GDP Node and system tray. On macOS and Linux, use GDP Web with the native node and gdp CLI for visual workbench functionality. Remote clients can target authorized online nodes; platform, runtime and local policy govern available capabilities.

### How does GDP Desktop control what an AI client is allowed to execute?

Every repository and workspace stays inside explicit GDP Desktop boundaries. Depending on the execution policy you choose (such as Approval, Active, AFK, Custom, or Run Everything), eligible actions wait for review or proceed inside strict target, risk, timeout, and verification checks.

### Why does GDP separate requested, queued, completed, and Git publication states?

In GDP, a queued or dispatched tool call is never treated as proof that code changed safely. GDP records machine-observable evidence from local verification checks before marking work complete, and Git commit or push publication remains an explicit separate step.

### How is Patch Doctor different from running plain git apply?

Plain git apply fails abruptly on minor line shifts or malformed hunks and gives the AI no structured recovery path. Patch Doctor diagnoses hunk mismatches before mutation, supports hunk repair and rollback planning, and validates stability before changes land.

### Can GDP work across multiple repositories or multiple Windows machines?

Yes. You can authorize multiple repositories locally and link multiple GDP Desktop devices to your Me the Tech account through browser authorization. In your AI client, you select the exact device and workspace before running repository tools; account-linked plans differ in registered and concurrently connected computers, account-wide active job capacity and queue priority. See Pricing for current limits.

### What happens if my Windows machine is offline when an AI client sends a request?

Remote gateway requests cannot execute local repository mutations while GDP Desktop is offline. Depending on the operation, the request remains explicitly visible as pending or reports the node unavailable rather than faking completion.

### Which AI environments and coding agents work with GDP?

GDP works bidirectionally across OpenAI (ChatGPT via the live plugin or custom MCP, and Codex), Anthropic (Claude and Claude Code), and Google (Gemini and Antigravity). You can start a mission in one provider, preserve structured Task and Lane checkpoints in GDP, and continue cleanly in another under your local GDP Desktop policy.

### Can GDP inspect and manage connected cloud services and local creative engines?

Where the effective catalog and scoped provider authorization permit, GDP offers typed Cloudflare D1/Pages, Workers/KV/R2 and DNS/edge tools, Google web measurement and commerce tools, Wix, scoped Google Cloud Compute Engine/guest operations, Azure VM execution and Blender/Unity/Unreal/Godot tooling. Start with read-only discovery and the source-reviewed guides at https://methe.tech/help/. A connection or preview is not authorization to apply an external effect; verify the matching receipt and actual state.

### How can I install GDP in Antigravity?

Install the independently distributed plugin with agy plugin install https://github.com/methetech/gdp-agy and complete browser OAuth. See https://methe.tech/help/gdp/connect-antigravity-to-gdp/. GitHub distribution does not imply Google endorsement.

### How does GDP Cloud pricing work alongside my AI subscription?

You keep your existing AI subscription with zero token markup. Free ($0/month) includes local GDP Desktop execution. For account-linked use, the plans differ in shared monthly Gateway Tokens, registered and connected computers, active jobs and queue priority. See Pricing for current values.

### Does seeing a GDP tool guarantee it can run?

No. Check the effective account, node, route, compiler, policy, provider and approval prerequisites with inspect_server, inspect_tool and inspect_authority. https://methe.tech/help/gdp/diagnose-mcp-identity-and-authority/

### Can GDP read context across several repositories in a batch?

Yes, through authorized repository IDs, read_files, read_context and bounded read-only execute_plan/scout_read_batch workflows. Partial output is not complete evidence. https://methe.tech/help/gdp/collect-bounded-repository-context/

### How do I know a patch or command really finished, and what if the result is uncertain?

Inspect exact operation and check receipts using inspect_operation, verify_operation and prove_patch. A timeout does not justify automatic replay; review evidence with build_recovery_plan and semantic_idempotency_check. https://methe.tech/help/gdp/recover-uncertain-gdp-operations/

### Can GDP inspect and manage Google Cloud VMs?

On a suitable authorized node and explicitly scoped connection, inspect the inspect_cloud and change_cloud contracts for Compute Engine inventory, VM lifecycle and supported guest work. Local approval and result verification are required. https://methe.tech/help/gdp/inspect-and-manage-google-cloud-compute/

### Can GDP compare images and screenshots?

Supported routes offer visual reads such as read_image_region, compare_images and capture_page_image. Transforming an image or queueing an asset for application has separate authority; catalog visibility is not execution readiness. https://methe.tech/help/gdp/inspect-images-and-local-preview-pages/

### Can GDP coordinate teams and prepare evidence-based release drafts?

Supported routes expose Agora coordination, discussions, Chronicle and Newsroom/Wire drafts. A draft or internal record is not external publication; separate publication authorization is required. https://methe.tech/help/gdp/prepare-evidence-based-release-drafts/
