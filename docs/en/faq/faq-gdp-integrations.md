# FAQ: GDP With OpenAI, Anthropic & Google (ChatGPT, Codex, Claude, Gemini, Antigravity)

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile](../../tr/faq/faq-gdp-integrations.md)  
> **MCP `doc_id`:** `faq-gdp-integrations` · **Collection:** `faq` · **Updated:** 2026-12-26

102 page-specific answered questions across 10 source sections.

---

## GDP Ecosystem Hub

How GDP connects multiple AI providers, preserves Task and Lane continuity across sessions, supports bidirectional local agent control, and protects local machine authority.

### Why does GDP say "With" instead of only "AI clients"?

Because GDP is bidirectional. Remote AI environments like ChatGPT, Claude, and Gemini call GDP over MCP, and GDP Desktop can also discover, launch, observe, and coordinate local coding agents like Codex, Antigravity, Claude Code, Gemini CLI, and OpenCode through external_agent under your local policy.

### Can I start a task in ChatGPT and continue it in Codex, Claude, or Antigravity?

Yes. GDP organizes substantive work into Tasks, Lanes, and Segments. When you save a structured checkpoint with checkpoint_context (capturing goal, constraints, decisions, changed file paths, and next step), another authorized AI connected to the same account and workspace can call discover_contexts and resume_context to continue the same Lane.

### Does a saved GDP checkpoint automatically transfer write permissions to another AI?

No. A saved context carries structured knowledge and evidence pointers, not silent execution authority. Before any new AI mutates files or runs commands, GDP still verifies the selected device, approved repository, active branch, and your local GDP Desktop policy.

### Do I need to buy model tokens through Me the Tech?

No. Your existing OpenAI, Anthropic, and Google subscriptions stay completely yours with zero token markup. GDP Cloud plans only govern hosted MCP Gateway capacity, registered computers, concurrent active jobs, and queue priority.

### Can I use GDP for free without creating an account?

Yes. GDP Free ($0/month) supports local repository inspection, Patch Doctor, and local policy enforcement in GDP Desktop without a Me the Tech account. Account-linked hosted access unlocks remote MCP gateway continuity, multi-device routing, and cloud capacity tiers.

### What is the single MCP endpoint URL for all supported providers?

All hosted MCP integrations share one public HTTPS endpoint: https://mcp.methe.tech/gdp/mcp. Authentication uses OAuth 2.1 in your browser so you never paste static machine tokens into third-party chats.

### Can multiple AI agents work on the same repository without overwriting each other?

GDP provides workspace coordination, file-scope visibility, and chronicle logs (inspect_workspace_coordination, inspect_workspace_chronicle) alongside Patch Doctor preimage checks so parallel or sequential agents can see active claims and avoid clobbering uncommitted work.

### Will GDP support local LLMs in the future?

Yes — local and sovereign model continuation is part of GDP’s architecture roadmap. Because Task, Lane, checkpoint, and policy rules live in GDP rather than inside a cloud vendor’s chat history, the same control plane is designed to hand off cleanly to self-hosted local models.

### Which operating system runs GDP Desktop?

GDP Desktop currently targets Windows 10 (build 19041+) and Windows 11 as a signed Microsoft Store MSIX package. Remote MCP apps such as ChatGPT or Claude can connect from macOS, Linux, iOS, Android, or any browser as long as your authorized Windows GDP Desktop node is online.

### How does GDP prevent an AI from silently committing or pushing code?

GDP separates repository reading, patch staging, local verification checks, and Git publication into distinct stages. Even after a patch passes tests, Git commit and push remain explicit separate actions governed by GDP Desktop’s local authority.

### What happens if an AI hits a rate limit or context compaction mid-task?

Instead of losing progress or guessing what finished, GDP records durable operation receipts and checkpoints. You can inspect exact operation outcomes with inspect_operation or verify_operation and resume the next step in a fresh session or a different provider.

### Is Me the Tech affiliated with OpenAI, Anthropic, or Google?

No. Git Diff Patcher (GDP) is an independent product built by Me the Tech. It integrates through standard protocols such as MCP, OAuth 2.1, and local agent runtimes while keeping you free from vendor lock-in.

## OpenAI

Answers on connecting ChatGPT and OpenAI Codex to GDP, official Plugin vs. custom MCP setup, plan compatibility, and handing off work beyond OpenAI.

### How do ChatGPT and Codex complement each other inside GDP?

ChatGPT excels at remote planning, mobile triage, architecture discussion, and reviewing verified diffs from anywhere. Codex excels at fast local branch implementation and test iterations. GDP connects both through the exact same Task, Lane, and local policy.

### Does GDP have an official approved ChatGPT Plugin?

Yes. Git Diff Patcher is live in ChatGPT Plugins and connects directly to https://mcp.methe.tech/gdp/mcp over OAuth 2.1. Eligible Business, Enterprise, and Edu workspaces can also add it as a custom MCP server.

### Do I need Developer Mode enabled in ChatGPT to use GDP?

No. Neither the approved ChatGPT Plugin nor the standard custom MCP server plugin flow requires turning on Developer Mode.

### Can ChatGPT Free or Plus accounts use GDP?

Access depends on OpenAI’s current plugin and MCP eligibility per plan. Full custom MCP write capabilities on web are currently plan-dependent (such as Business, Enterprise, and Edu), while the live ChatGPT Plugin provides the smoothest entry path where ChatGPT Apps/Plugins are enabled.

### Can GDP orchestrate my local Codex CLI or app sessions?

Yes. When your account-linked connection exposes external_agent and Codex is installed and qualified on your Windows machine, GDP Desktop can discover, launch, observe, and message bounded local Codex sessions under your explicit permission policy.

### What happens if I start a refactor in ChatGPT and switch to Codex?

Ask ChatGPT to save a structured checkpoint using checkpoint_context with affected file paths and next steps. Open Codex, call inspect_task_context and resume_context, and Codex immediately inherits the verified mission state.

### Can I hand off a Codex branch to Claude or Antigravity for a second review?

Yes. GDP checkpoints and proof receipts are completely provider-neutral. You can finish an implementation in Codex and immediately have Claude, Claude Code, Gemini, or Antigravity audit the diff and check runs.

### Does GDP see or store my OpenAI API key or ChatGPT password?

Never. Your OpenAI authentication stays strictly inside OpenAI’s apps and CLI. GDP only handles its own OAuth 2.1 session and local GDP Desktop authorization.

### Can Codex bypass GDP Desktop’s blocked commands or Emergency Pause?

No. Any action executed through GDP Desktop or coordinated via external_agent obeys your approved repository boundaries, blocked-command rules, and Emergency Pause.

### Why does GDP require separate Git publication even after Codex tests pass?

Because passing a test check and publishing commits to a remote branch are separate risk boundaries. GDP keeps Git commit and push under explicit local Desktop authority so nothing ships silently.

## Anthropic

Answers on connecting Claude and Claude Code to GDP, remote MCP connector permissions, local external_agent orchestration, and cross-provider handoffs.

### How do Claude and Claude Code work together through GDP?

Claude handles architectural reasoning, design specs, and independent code review from web or Claude Desktop, while Claude Code executes rapid terminal edits and test suites locally. GDP ties both together on one Task and Lane with verifiable receipts.

### Which Claude plans support connecting GDP over remote MCP?

Remote MCP custom connectors are available on Claude, Cowork, and Claude Desktop across Free, Pro, Max, Ultra, Team, and Enterprise plans (with Free accounts limited to one custom connector and Team/Enterprise connectors managed by organization admins).

### How does Claude reach my Windows repository if Claude runs in Anthropic’s cloud?

Claude connects over HTTPS to GDP’s managed MCP gateway at https://mcp.methe.tech/gdp/mcp. Your local Windows GDP Desktop maintains an outbound authenticated link to the gateway — you never open inbound firewall ports.

### Why pair Claude Code with GDP if Claude Code already edits files locally?

Because GDP adds cross-provider continuity (hand off to ChatGPT, Codex, Gemini, or Antigravity), multi-agent workspace collision guards, Patch Doctor rollback history, remote monitoring via GDP Web, and separate Git publication gates.

### Can I launch or observe a local Claude Code session from ChatGPT or Claude web?

Yes, when your account-linked connection exposes external_agent and Claude Code is installed and qualified on your authorized Windows machine. Every message uses explicit session_id, runtime generation, and idempotency guards.

### What if a long Claude or Claude Code session hits compaction or usage limits?

Before switching chats or providers, save a bounded GDP checkpoint via checkpoint_context. A fresh Claude session — or Codex, Gemini, or Antigravity — can resume the exact goals, invariants, and evidence pointers.

### Can Claude Desktop and Claude Code share the same approved repository safely?

Yes. GDP Desktop enforces repository boundaries and exposes workspace coordination state so concurrent or sequential sessions stay aware of active scopes and uncommitted changes.

### Does GDP charge extra for Anthropic token usage?

No. Your Claude subscription or Anthropic API billing stays entirely between you and Anthropic with zero markup from Me the Tech.

### Can an organization publish GDP once for all Claude Team or Enterprise members?

Yes. Organization Owners, Primary Owners, or authorized Library managers add https://mcp.methe.tech/gdp/mcp under Organization settings → Connectors → Add → Custom → Web, after which members connect with their own Me the Tech OAuth authorization.

### Does authorizing the Claude connector automatically give Claude write access?

No. Connector authorization only establishes authenticated MCP access. Every repository still requires explicit approval in GDP Desktop Inspect and obeys your chosen local policy mode.

## Google

Answers on pairing Gemini, Gemini CLI, and Antigravity with GDP Desktop, multi-node routing, continuity checkpoints, and handing off across AI providers.

### How do Gemini and Antigravity fit together in a GDP workflow?

Gemini excels at wide-context repository analysis, tracing cross-file dependencies, and synthesizing logs. Antigravity excels at IDE and CLI execution with multi-step tool use. GDP connects both via structured file packs, shared checkpoints, and local verification.

### How do I connect Antigravity IDE or CLI to GDP?

Configure the hosted GDP MCP endpoint https://mcp.methe.tech/gdp/mcp in Antigravity (or install the GDP plugin), complete browser OAuth authorization, and keep GDP Desktop open with your approved local repositories.

### Does GDP replace Antigravity’s native file and terminal tools?

No. In a verified local workspace, Antigravity continues using its fast native editor and terminal tools while GDP serves as the shared control plane for continuity checkpoints, Agora workspace coordination, proof verification, multi-node routing, and gated Git publication.

### Can GDP orchestrate local Antigravity or Gemini CLI sessions via external_agent?

Yes. GDP Desktop can describe and coordinate installed, qualified Antigravity and Gemini CLI runtimes under your local permission mode, with explicit session IDs, event cursors, and Emergency Pause.

### How does GDP help Gemini read large repositories cleanly?

Tools like suggest_file_pack, search_repo, and read_files assemble targeted, current repository context directly from your approved machine instead of relying on stale manual uploads.

### Can I start a project in Antigravity and hand off a slice to Codex or Claude Code?

Yes. Record your verified progress and exact file scope with checkpoint_context, check workspace coordination claims, and let Codex or Claude Code resume the exact same GDP Lane cleanly.

### Can Antigravity control a different Windows computer through GDP?

Yes. With multi-node routing (list_gdp_nodes, select_gdp_node, get_selected_gdp_node), Antigravity can target another authorized GDP Desktop machine on your account without hardcoding private IPs or opening SSH ports.

### Does GDP resell Google AI or Gemini quotas?

No. Your Google, Gemini, and Antigravity plans remain completely separate from GDP with zero token markup.

### What protects uncommitted changes when multiple Antigravity agents run in parallel?

GDP’s workspace coordination, Agora chronicle, and Patch Doctor preimage checks make active scopes visible and prevent silent overwrites of concurrent local work.

### Is GDP Desktop required on macOS or Linux if I run Antigravity there?

GDP Desktop currently runs on Windows for local policy execution. An Antigravity or Gemini client running on macOS or Linux can connect remotely through https://mcp.methe.tech/gdp/mcp to any online, authorized Windows GDP Desktop node on your account.

## ChatGPT

Practical answers on the official ChatGPT Plugin, custom MCP setup, OAuth sign-in, plan limits, and safe local repository control.

### Should I use the official ChatGPT Plugin or Add custom MCP server?

Start with the official approved Git Diff Patcher plugin in ChatGPT Plugins whenever available — it points directly to https://mcp.methe.tech/gdp/mcp with zero manual configuration. On Business, Enterprise, or Edu workspaces that manage private apps, admins can also configure the same endpoint via Add custom MCP server.

### Why does ChatGPT say GDP is not connected even after I authorized?

OAuth links your ChatGPT account to the GDP gateway, but repository work requires GDP Desktop to be running online on your Windows PC with at least one repository opened and approved in Inspect. Refresh tool discovery in ChatGPT if tools appear stale.

### Can ChatGPT read my entire hard drive?

No. ChatGPT can only interact with repositories you explicitly opened and approved inside GDP Desktop Inspect. All other folders on your machine remain invisible and inaccessible.

### How does ChatGPT apply code changes safely without breaking files?

ChatGPT submits structured patches through submit_patch and doctor_patch. Patch Doctor checks preimages and hunk context before writing, and GDP Desktop records rollback history for every applied change.

### Can I approve every single patch from ChatGPT manually?

Yes. Set GDP Desktop to Approval mode so every incoming patch and terminal check waits for your explicit review in Inspect before touching disk.

### Can I use ChatGPT on my phone while my Windows PC runs GDP Desktop?

Yes. As long as your Windows GDP Desktop node stays online and your chosen policy permits the requested action (such as read-only inspection or AFK-scoped checks), you can inspect repos and queue tasks from ChatGPT mobile.

### Why did my ChatGPT Pro account only get read/fetch MCP tools?

OpenAI currently ties full write-capable custom MCP server permissions to eligible workspace plans (such as Business, Enterprise, and Edu). Check OpenAI’s current custom MCP plan matrix or use the approved ChatGPT Plugin flow where enabled.

### How do I move a ChatGPT session to Codex or Antigravity?

Ask ChatGPT to call checkpoint_context with the current goal, verified changes, and next step. Then open Codex or Antigravity and call resume_context on the same repository.

### Does GDP send my repository source code to train OpenAI models?

GDP only returns the exact files or diffs requested by your active tool calls inside your own ChatGPT session. Data retention and training settings follow your own OpenAI account or workspace privacy policy.

### How do I revoke ChatGPT’s access to my machine?

You can revoke connected sessions anytime from your Me the Tech profile or GDP Desktop Connections, or pause local execution instantly with Emergency Pause in GDP Desktop.

## Codex

Questions on connecting Codex to GDP MCP, orchestrating local Codex sessions via external_agent, workspace claims, and cross-provider handoffs.

### What are the two ways Codex works with GDP?

Inbound: Codex connects to https://mcp.methe.tech/gdp/mcp as an MCP client to read checkpoints, coordinate workspace claims, and prove patches. Outbound: GDP Desktop can also discover and orchestrate local Codex sessions through external_agent when triggered from another AI.

### Why does Codex sometimes show "Your AI App" during OAuth if misconfigured?

Always connect Codex using standard OAuth MCP discovery against https://mcp.methe.tech/gdp/mcp. GDP’s OAuth gateway recognizes Codex client metadata directly so your authorization screen clearly identifies Codex before you approve.

### How does GDP prevent Codex from clobbering uncommitted edits from my IDE?

Codex can call inspect_workspace_coordination and inspect_workspace_chronicle before editing, and GDP Desktop surfaces every modified file in Inspect with rollback history and selective Git publication.

### Is a completed Codex turn automatically considered verified by GDP?

No. In GDP’s contract, turn_complete is never proof of task success. Always verify real git diffs, check runs, and exit codes through GDP before marking a Task complete or publishing.

### How does GDP protect against duplicate tasks if a Codex request times out?

external_agent dispatches carry an explicit idempotency_key, target session_id, and expected_runtime_generation. If a caller times out, GDP reconciles the live operation instead of blindly re-running a duplicate write.

### Can Codex resume a mission started in Claude or Antigravity?

Yes. Because GDP stores checkpoints in a provider-neutral Task/Lane ledger, Codex can call discover_contexts and resume_context to pick up verified work started in Claude, ChatGPT, Gemini, or Antigravity.

### Can I limit Codex to read-only inspection or one repository?

Yes. GDP Desktop enforces per-repository approval and explicit external-agent permission modes (per-action approval, selected repository only, or all approved repositories).

### Does GDP replace my local Codex CLI installation?

No. Codex stays installed and authenticated locally under your own OpenAI account. GDP coordinates continuity, proof, and local policy around it.

### How do I inspect what Codex changed before committing?

Open the repository tab in GDP Desktop Inspect to review clean file diffs, verify check run outputs, edit hunks if needed, and selectively stage only the exact paths you intend to publish.

### Can I pause an active Codex external_agent session immediately?

Yes. You can cancel a running turn cleanly through GDP or trigger Emergency Pause in GDP Desktop to halt local agent work immediately.

## Claude

Answers on connecting Claude and Claude Desktop to GDP over remote MCP, organization connectors, local approval boundaries, and cross-provider handoffs.

### How do I add GDP to Claude web or Claude Desktop?

Open Customize → Connectors → + Add → Add custom connector, name it Git Diff Patcher, enter https://mcp.methe.tech/gdp/mcp, and complete browser OAuth with your Me the Tech account.

### Does Claude Free work with GDP’s remote MCP connector?

Yes. Anthropic supports remote custom MCP connectors on Free, Pro, Max, Ultra, Team, and Enterprise plans, with Free accounts limited to one custom connector.

### Why are GDP tools missing in my Claude conversation after connecting?

Open the + menu → Connectors inside that specific conversation and toggle Git Diff Patcher on. If tools still look outdated, refresh tool discovery and verify that GDP Desktop is running online.

### Can Claude apply edits directly without my review?

Only if you explicitly configure a permissive local policy mode in GDP Desktop. In Approval mode, every patch and check proposed by Claude waits for your manual review in Inspect.

### How do Team and Enterprise admins deploy GDP for their workspace?

Owners, Primary Owners, or admins with Manage access to Libraries add https://mcp.methe.tech/gdp/mcp under Organization settings → Connectors → Add → Custom → Web. Each member then authorizes their own Me the Tech account and local Desktop nodes.

### Can Claude verify patches created by Codex or Antigravity?

Yes. That is one of GDP’s strongest patterns: let an implementation agent build and test locally, then have Claude inspect the live diff, proof receipts, and check outputs on the same GDP Lane.

### How do I hand off a Claude design conversation to Claude Code?

Ask Claude to save a structured checkpoint with checkpoint_context (including invariants, file paths, and next steps), then open Claude Code and call resume_context.

### Does Claude need local network access to my Windows computer?

No. Claude talks exclusively to https://mcp.methe.tech/gdp/mcp over HTTPS, and GDP Desktop pulls approved jobs over its own encrypted outbound connection.

### What happens if my PC goes to sleep while Claude is waiting for a check?

GDP never fakes completion. The operation explicitly reports pending or node unavailable, and once your machine is back online you can inspect the exact receipt before deciding whether to retry.

### Can I link multiple Windows machines to one Claude connector?

Yes. On multi-computer GDP plans, you link each GDP Desktop device to your Me the Tech account and pick the exact target device with list_gdp_nodes and select_gdp_node inside Claude.

## Claude Code

Answers on connecting Claude Code to GDP MCP, external_agent coordination, avoiding merge collisions, and preserving checkpoints across compactions.

### How do I add GDP’s hosted MCP server to Claude Code?

Register https://mcp.methe.tech/gdp/mcp as an HTTP MCP server in Claude Code (for example via claude mcp add --transport http gdp https://mcp.methe.tech/gdp/mcp) and complete OAuth sign-in in your browser.

### Why use GDP with Claude Code when Claude Code already has local terminal access?

GDP gives Claude Code persistent cross-provider Task/Lane checkpoints, multi-agent collision guards, remote visibility via GDP Web, Patch Doctor rollback snapshots, and explicit Git publication separation.

### Can ChatGPT or Claude web kick off a local Claude Code task through GDP?

Yes. When external_agent is available and Claude Code is installed and qualified on your Windows node, a remote AI can discover, create, observe, and message a bounded Claude Code session under your local policy.

### How does GDP help when Claude Code hits context compaction?

Save a structured GDP checkpoint before compaction or at major milestones. Afterward, inspect_continuity and resume_context restore the exact goal, constraints, verified changes, and open step without hallucinating history.

### How does GDP stop Claude Code and Antigravity from editing the same file simultaneously?

Both agents can query inspect_workspace_coordination and inspect_workspace_chronicle to view claimed scopes and recent events before modifying shared files.

### Does GDP record proof of Claude Code’s test runs?

Yes. Commands and check runs executed or verified through GDP produce observable operation and proof receipts rather than relying on plain terminal prose.

### Can I switch from Claude Code to Codex mid-feature?

Yes. Checkpoint your verified branch state into GDP, and open Codex on the same repository to resume the exact Lane without repeating discovery.

### Are my blocked command lists enforced when Claude Code runs via external_agent?

Yes. Local GDP Desktop blocked-command lists, approved repository scopes, and Emergency Pause apply to every orchestrated external_agent session.

### Does GDP require sending my full repository to the cloud for Claude Code?

No. Claude Code runs locally on your machine; GDP only syncs the bounded metadata, checkpoints, and requested MCP payloads needed for coordination and continuity.

### How do I publish only specific files changed by Claude Code?

Review the working tree in GDP Desktop Inspect and use selective Git publication to commit and push only the exact verified paths you intend to ship.

## Gemini

Answers on connecting Gemini and Gemini CLI to GDP, structured file packs, multi-node routing, local authority, and handing off to Antigravity or Codex.

### How does Gemini connect to local repositories through GDP?

MCP-capable Gemini workflows and Gemini CLI connect to GDP’s shared endpoint https://mcp.methe.tech/gdp/mcp via OAuth 2.1, while GDP Desktop enforces repository approval and local execution policy on your Windows machine.

### What makes Gemini especially strong inside a multi-provider GDP workflow?

Gemini shines when analyzing large slices of a codebase, tracing cross-file dependencies, or auditing documentation and logs via suggest_file_pack and read_files — then saving a crisp GDP checkpoint for an execution agent.

### Can GDP Desktop coordinate local Gemini CLI sessions via external_agent?

Yes. GDP Desktop’s external_agent runtime supports discovering and coordinating qualified local Gemini CLI sessions under your explicit repository and approval policy.

### How do I hand off a Gemini diagnosis directly to Antigravity?

Ask Gemini to call checkpoint_context with the verified root cause, file paths, and acceptance checks. Open Antigravity on the same repository and call resume_context to start implementation immediately.

### Can Gemini inspect repositories on more than one Windows machine?

Yes. On multi-computer GDP plans, Gemini can list online nodes with list_gdp_nodes and select the exact target device with select_gdp_node before reading files.

### Does Gemini get automatic write permission when I authorize MCP?

No. Every repository still must be explicitly opened and approved in GDP Desktop Inspect, and write or check operations follow your chosen local policy mode.

### How does GDP prevent hallucinated file paths in Gemini plans?

Gemini reads live repository trees, AST/text searches, and current diffs directly through GDP tools (list_files, search_repo, git_diff) and validates proposed patches with doctor_patch before anything touches disk.

### Can I pair Gemini with Codex or Claude on the exact same task?

Yes. Start research in Gemini, implement in Codex or Claude Code, and audit in Claude — GDP keeps one continuous Task and Lane across all of them.

### Do I pay Me the Tech for Gemini API or Google One tokens?

No. Your Google and Gemini subscriptions remain strictly yours with zero markup from Me the Tech.

### What if I want to inspect every change Gemini proposes before applying?

Keep GDP Desktop in Approval mode. Every patch proposed via submit_patch lands in Inspect for line-by-line review and one-click rollback safety.

## Antigravity

Answers on connecting Antigravity IDE and CLI to GDP, Agora coordination, multi-node routing, proof enforcement, and cross-provider handoffs.

### How does GDP complement Antigravity IDE and CLI?

Antigravity provides fast local agentic editing and terminal execution, while GDP acts as the shared control plane for Task/Lane continuity across sessions, Agora workspace coordination, proof verification, multi-node device routing, and gated Git publication.

### How do I connect Antigravity to GDP?

Add https://mcp.methe.tech/gdp/mcp to Antigravity’s MCP servers (or enable the GDP plugin), sign in through browser OAuth, and keep GDP Desktop running with your approved repositories.

### Why should Antigravity call inspect_task_context before substantive work?

inspect_task_context orients the session on the active repository, Task, Lane, active claims, Agora discussions, and recent checks so Antigravity never duplicates work or collides with a teammate or sibling agent.

### Can Antigravity route work to a different computer using GDP?

Yes. Using list_gdp_nodes, select_gdp_node, and get_selected_gdp_node, Antigravity can target another authorized GDP Desktop node dynamically — and uses GDP’s mediated patch/check tools instead of assuming the local filesystem is that remote node.

### How does GDP protect concurrent dirty files in my Antigravity workspace?

GDP’s coworker rules and workspace coordination track claimed scopes and chronicle entries, helping Antigravity preserve unrelated peer edits and publish only exact intended paths.

### Can I hand off a long Antigravity session to ChatGPT, Codex, or Claude?

Yes. Call checkpoint_context before ending or compacting a long Antigravity session. Any authorized AI connected to the same GDP account and workspace can call resume_context and continue with verified proof pointers.

### Can another AI (like ChatGPT or Claude) trigger a local Antigravity session?

Yes. When external_agent is available and Antigravity is installed and qualified locally, GDP Desktop can create, observe, and message bounded Antigravity sessions under your local policy mode.

### Does GDP let Antigravity push to Git automatically without verification?

No. Under GDP’s Claim ≠ Proof contract, publication via request_git_publication is an explicit final step for exact intended paths after real verification evidence exists, while GDP Desktop retains local Git authority.

### What happens if an Antigravity session hits a quota or context limit?

With GDP checkpoints and durable operation receipts, you never lose state. Inspect pending operations with inspect_operation or await_gdp_cycle, and resume cleanly in a new session or another provider.

### Does GDP work with both Antigravity IDE and Antigravity CLI?

Yes. Both connect through the same hosted MCP endpoint https://mcp.methe.tech/gdp/mcp and share the exact same Task, Lane, Agora, and GDP Desktop control plane.
