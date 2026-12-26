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
- 88+ tools in the GDP product catalog
- Patch Doctor & Verification

## Execution & Trust Boundary Layers

1. **AI Provider (Model & Reasoning):** Your supported AI environment (ChatGPT, Claude, Codex, Gemini, Antigravity, or local LLM). The model does not need to run locally.
2. **Managed MCP Gateway (Connection & Routing):** Coordinates OAuth 2.1 identity, target context, and bounded routing without executing repository or machine work.
3. **GDP Desktop / Node (Local Policy & Execution):** Runs eligible work on your own machine under your explicit approval and automation policy (Manual, Scoped Autopilot, Hold My Beer, Emergency Pause).
4. **Your Machine (Repos, Tools & Workflows):** Local Git repositories, sandboxed terminal, local apps (`local_app`), local LLMs (`local_model`), and explicitly enrolled cloud connections.

## Operational Capabilities

- **Repository & Codebase Synthesis:** Deep workspace reconnaissance, bounded multi-file reading, AST/regex search, and structural diff generation grounded in live working-tree truth.
- **Patch Doctor & Recovery Planning:** Diagnoses malformed diffs, repairs rejected hunks before files are modified, builds explicit recovery plans, and proves exact applied patch SHA-256 hashes.
- **Sandboxed Terminal Execution:** OS-native kernel isolation (`windows_psec_v1`, macOS Seatbelt, Linux bubblewrap) + opt-in WSL2 broker with streamed live output and deterministic exit receipts.
- **Universal Local Application Bridge (`local_app`):** Zero-plugin local desktop & engine control (starting with Blender 3.x–5.x) without per-app Node updates.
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

No. GDP Desktop executes repository edits, patch checks, and terminal commands locally on your own Windows machine under your chosen approval rules. The hosted mcp.methe.tech Gateway coordinates OAuth identity and bounded routing without gaining unrestricted filesystem access.

### What is Patch Doctor inside GDP and why does it matter?

Patch Doctor diagnoses malformed diffs, repairs rejected hunks before files are modified, and builds explicit recovery plans. Paired with automated local verification checks, Patch Doctor prevents partial or corrupted edits from silently landing in your working tree.

### Does GDP include or mark up my OpenAI or Anthropic subscription?

No. GDP never resells AI model access or adds token markups. Free local GDP starts at $0/month, and optional paid Gateway plans (Lite $2/mo, Plus $5/mo, Pro $10/mo) only expand managed gateway capacity, connected sessions, and queue priority.

### What is the difference between this product page and mcp.methe.tech/gdp?

This page summarizes GDP inside the Me the Tech product portfolio. The dedicated technical platform at mcp.methe.tech/gdp hosts the interactive Tool Atlas, runtime documentation, setup guides, pricing calculator, and the production MCP endpoint.

### What do I need to install to start using Git Diff Patcher (GDP)?

Install GDP Desktop on Windows to run local repository, patch and terminal work under your own policy. Start with GDP Free without an account. To connect a compatible remote AI client through mcp.methe.tech, follow the available Desktop handoff or account-linked authorization flow.

### How is GDP different from Cursor, Windsurf, or Claude Code?

Cursor, Windsurf, and Claude Code are AI code editors or CLI agents that bundle editing into one specific environment. GDP is a local-first AI operations control plane that lets your existing AI clients (such as ChatGPT or Claude) inspect repositories, stage verified patches via Patch Doctor, and run bounded terminal checks under explicit local approval policies.

### Which operating systems support GDP Desktop and connected AI clients?

GDP Desktop currently targets Windows for local repository execution and policy enforcement. Remote MCP clients such as ChatGPT or Claude can initiate authorized requests from any operating system as long as a linked Windows GDP Desktop node is online for the target workspace.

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

### How does GDP Cloud pricing work alongside my AI subscription?

You keep your existing AI subscription with zero token markup. Free ($0/month) includes local GDP Desktop execution. For account-linked use, the plans differ in shared monthly Gateway Tokens, registered and connected computers, active jobs and queue priority. See Pricing for current values.
