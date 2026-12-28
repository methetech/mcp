# FAQ: GDP Platform, MCP Gateway, Endpoint, Download & Pricing

> **Canonical Live Page:** https://mcp.methe.tech/gdp  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp](../../tr/faq/faq-gdp-platform.md)  
> **MCP `doc_id`:** `faq-gdp-platform` · **Collection:** `faq` · **Updated:** 2026-12-26

57 page-specific answered questions across 6 source sections.

---

## GDP Product Overview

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

## GDP Technical Platform

Complete technical FAQ on GDP Desktop, Cursor/Claude Code comparison, Windows runtime, safety policies, Patch Doctor, and pricing.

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

## MCP Gateway

How mcp.methe.tech works as a hosted MCP Gateway, OAuth 2.1 security, local stdio comparison, and routing architecture.

### What is the role of mcp.methe.tech in the Me the Tech ecosystem?

The root https://mcp.methe.tech is the unauthenticated read-only public documentation MCP. The separate https://mcp.methe.tech/gdp/mcp endpoint is GDP’s OAuth-authenticated execution gateway. Only authorized GDP execution requests are routed to approved devices and workspaces under local policy.

### How is a hosted MCP Gateway like mcp.methe.tech different from a local stdio MCP server?

Local stdio MCP servers only work when an AI client runs directly on the same machine and can spawn local subprocesses. A hosted remote MCP Gateway lets cloud-based AI clients like ChatGPT or remote Claude connectors authenticate securely over HTTPS and OAuth while still delegating local work to GDP Desktop.

### Does connecting an AI client to mcp.methe.tech expose my entire computer?

No. The mcp.methe.tech Gateway never becomes your computer and never grants unrestricted filesystem, terminal, or Git permissions. Local actions run only when GDP Desktop is linked, a specific workspace is authorized, and your local execution policy permits the action.

### Which AI clients work with mcp.methe.tech right now?

GDP is provider-independent: compatible remote MCP clients use the same endpoint, https://mcp.methe.tech/gdp/mcp, with OAuth. ChatGPT and Claude are examples, not a closed list. Your client must support remote MCP and the authorization flow; consult its setup instructions.

### How does mcp.methe.tech secure OAuth sessions and access tokens?

The GDP execution endpoint /gdp/mcp uses browser-based OAuth with Desktop or account-linked authorization. Never put access tokens in URLs or chat prompts. The root public documentation endpoint does not require OAuth or an account and grants no account, device, or local execution access.

### Can mcp.methe.tech route requests across multiple machines or workspaces?

Yes. When multiple GDP Desktop nodes or authorized workspaces are linked to your Me the Tech account, the client explicitly selects the target device and workspace so tool requests never hit the wrong machine.

### How does the Gateway balance low-latency dispatch with durable queueing?

The Gateway architecture pairs fast targeted dispatch when an eligible GDP node has healthy capacity with durable queueing and polling fallbacks for busy, offline, or asynchronous work. A queued state is never reported as completed execution.

### What is live on mcp.methe.tech today versus planned for later?

The public Docs MCP and authenticated GDP Execution MCP are distinct published interfaces. The root provides public documentation only, while /gdp/mcp provides authorized GDP execution tools. Additional integrations must be described by their independently verified release status.

### What if the GDP node is offline or a tool is not admissible on this route?

Account-linked catalog visibility is not node reachability or execution authority. Queueing is not completion. Inspect the exact route and prerequisites with inspect_server, inspect_authority and inspect_tool; do not resubmit an unresolved operation.

## MCP Endpoint (/gdp/mcp)

Technical answers on connecting compatible AI clients to the shared GDP MCP endpoint, OAuth troubleshooting, discovery, and protocol safety.

### How do I connect my AI client to the GDP MCP endpoint?

Add https://mcp.methe.tech/gdp/mcp to your compatible AI client’s remote MCP settings and follow browser authorization. If Continue in GDP Desktop is offered, complete the handoff in the installed app; for account-linked access, use the account linked in Desktop. All compatible clients use the same endpoint. Never place access tokens in URLs or paste credentials into chat.

### What is the difference between connecting ChatGPT versus Claude Desktop to GDP?

ChatGPT uses its remote MCP app or connector settings, while Claude and Claude Desktop use Anthropic’s remote MCP connector flow. Both use the same https://mcp.methe.tech/gdp/mcp endpoint, browser authorization and local GDP Desktop execution boundary. Client-specific setup and available authorization options may differ.

### Why does opening /gdp/mcp in a web browser show a documentation page instead of JSON-RPC?

The /gdp/mcp endpoint negotiates response format by HTTP method and Accept header. Browser GET requests serve human-readable endpoint documentation, while MCP clients sending POST JSON-RPC requests hit the live protocol runtime.

### Why does my connected client show fewer tools than the public Tool Atlas?

The public Tool Atlas documents the GDP product catalog. After OAuth, use live MCP discovery to see the tools permitted for your authorized session, available GDP Desktop device and selected workspace. Visibility is not a guarantee of execution permission.

### What should I check if OAuth succeeds but repository tools are missing or fail?

Verify GDP Desktop is running, the offered authorization flow is complete, the intended repository is approved, and the client has selected the exact device and workspace. Check the linked account only for account-linked access. Refresh discovery if tools are missing.

### Why did my patch request show as queued instead of immediately applied?

A queued status is not evidence of local dispatch or execution. The request may await shared capacity, routing, device availability, local approval or an earlier conflicting operation. Inspect the exact operation status and GDP Desktop inbox before retrying.

### How do I fix an expired OAuth session or HTTP 401 error in my MCP client?

Disconnect and re-authorize the remote MCP connector in your client settings so a fresh OAuth token is issued cleanly. Avoid reusing old copied tokens or embedding parameters directly into the endpoint URL.

### Does the /gdp/mcp endpoint ever receive unrestricted access to my local filesystem?

No. The hosted endpoint coordinates identity, discovery, and bounded routing only. File reads, diffs, terminal runs, and Git publication remain strictly gated by GDP Desktop’s local workspace boundary and your approval policy.

## GDP Download & Install

Answers on installing GDP Desktop for Windows, Microsoft Store signing, winget setup, automatic updates, and macOS/Linux availability.

### How does the direct Windows installer differ from downloading from the Microsoft Store?

Both options install the available signed Microsoft Store package for the same product (MetheTech.GDP, Product ID 9NFZG9ZRZ1Z0). The direct download gives you Microsoft’s official web installer (GDP Installer.exe) so you can start right from your browser without opening the Store app first, while the Store button opens the Microsoft Store listing directly.

### Is GDP Desktop signed, and what if Windows displays a security prompt?

GDP Desktop is distributed as a signed MSIX package through Microsoft Store. Windows validates package signatures, but security prompts depend on the device and policy. Verify the publisher and official download source; do not bypass an unexpected warning.

### Can I install GDP Desktop from PowerShell or Windows Terminal using winget?

Yes. Open Windows Terminal or PowerShell and run "winget install 9NFZG9ZRZ1Z0" to pull the official Microsoft Store MSIX build directly from the command line.

### What Windows version and hardware does GDP Desktop require?

GDP Desktop requires 64-bit (x64) Windows 10 version 2004 (build 19041) or newer, including Windows 11. Check the Download page or Microsoft Store for the current package size; the web installer and the full package have different sizes.

### How do GDP Desktop updates work after installation?

Microsoft Store manages signed MSIX updates according to the device’s Store settings and rollout availability. In the native Windows shell, use Updates & Inbox → Check for Updates to review release status and open Microsoft Store when offered. Verify the installed version after the update.

### Is GDP Desktop available for macOS or Linux yet?

Yes. GDP Node is now available for macOS (Apple Silicon arm64, macOS 13+) and Linux (x86_64 .deb and standalone .tar.gz) alongside Windows. macOS and Linux ship with lightweight native Menu Bar / D-Bus system tray apps, OS Keychain / Secret Service credential storage, Seatbelt / bubblewrap kernel sandboxing, the gdp CLI, and full remote repository/diff/terminal control via GDP Web (gdp.methe.tech). On macOS, the one-line Terminal installer is recommended because the Apple Silicon build is currently ad-hoc signed and Terminal installation avoids browser quarantine prompts.

### Do I need a paid plan to download and run GDP Desktop?

No. Downloading GDP Desktop is free and includes GDP Free ($0/month) for local repository inspection, Patch Doctor diffs and terminal checks under your approval policy. An account is not required for local use; see Pricing for current account-linked connection limits.

## GDP Pricing & Plans

Answers about GDP Cloud plans, Gateway Tokens, choosing the right tier, cancellations, and refunds.

### Do paid GDP Cloud plans pay for or resell my OpenAI, Anthropic, or Gemini model usage?

No. Paid GDP Cloud plans never include or resell AI model tokens. You use your existing ChatGPT, Claude, or supported AI subscriptions directly, while GDP Cloud meters only managed mcp.methe.tech Gateway capacity, sessions, sync, and priority.

### What is included in the Free ($0/month) GDP plan?

GDP Free ($0/month) includes full core GDP tools, local execution in GDP Desktop under your own approval policy, up to 3 registered and simultaneously connected computers, 15,000,000 monthly GDP Gateway Tokens shared across your account (not AI model tokens), 1 guaranteed active job (up to 4 burst), and community queue priority—with no credit card and no monthly tool-call count cap.

### How do I choose between Free, Lite ($2), Plus ($5), and Pro ($10)?

All plans include full core tools and local safety controls. Choose Free ($0/mo, 15M Gateway Tokens, 3 computers, 1 guaranteed active job) to get started, Lite ($2/mo, 40M Gateway Tokens, 6 computers, 2 guaranteed active jobs) for regular cross-machine use, Plus ($5/mo, 130M Gateway Tokens, 12 computers, 4 guaranteed active jobs) for daily multi-machine development, and Pro ($10/mo, 280M Gateway Tokens, 24 computers, 8 guaranteed active jobs) for fleet-scale multi-repository workloads.

### What do monthly Gateway Tokens, connected computers, and active jobs control?

GDP Gateway Tokens are a single account-wide monthly resource budget across all your computers—never AI model tokens and never a per-tool call counter. Registered and connected computers (3 on Free, 6 on Lite, 12 on Plus, 24 on Pro) set how many machines can stay online simultaneously, while account-wide active jobs (1/2/4/8 guaranteed, up to 4/8/12/20 burst) control concurrent execution seats so staying connected across many machines never falsely multiplies queue seats.

### How much does annual billing save compared to monthly billing?

Annual GDP Cloud billing gives two months free compared to paying monthly: Lite is $2/month or $20/year, Plus is $5/month or $50/year, and Pro is $10/month or $100/year.

### How do I cancel or change my GDP Cloud subscription?

You can manage, switch, or cancel an eligible GDP Cloud subscription directly from your Me the Tech profile via the payment provider’s hosted billing portal. Normal cancellation stops future renewals while keeping paid access active until the end of the paid period.

### How does Me the Tech handle GDP Cloud refund requests?

Under Me the Tech’s published Refund & Cancellation Policy, genuine billing errors, duplicate charges, or unresolved material failures on our side are reviewed on their facts rather than rejected by a blanket no-refund rule, while unused time after normal cancellation is not automatically refunded.

### When should a team choose the GDP Enterprise plan?

Choose GDP Enterprise when your organization needs self-hosted gateway deployment, reserved capacity, custom data retention, team-wide policy controls, and dedicated audit workflows scoped to your security requirements.
