# GDP With AI Ecosystem — Shared Control Plane for OpenAI, Anthropic & Google

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile](../../tr/integrations/gdp-with-ecosystem.md)  
> **MCP `doc_id`:** `gdp-with-ecosystem` · **Collection:** `integrations` · **Updated:** 2026-12-26

Start a mission on one provider, carry verified context through GDP, and continue cleanly on another without repeating yourself or moving local authority into the cloud.

---

Start a mission on one provider, carry verified context through GDP, and continue cleanly on another without repeating yourself or moving local authority into the cloud.

## Cross-Provider Unified Relay

1. **OpenAI (ChatGPT · Codex)** — *Scope & initial patch*: Inspects repo & saves checkpoint (`checkpoint_context`)
2. **Anthropic (Claude · Claude Code)** — *Audit & terminal checks*: Resumes exact Lane & verifies diff (`resume_context + prove_patch`)
3. **Google (Gemini · Antigravity)** — *Wide context & delivery*: Finishes work; Desktop approves Git (`verify_operation`)

> Context travels across OpenAI, Anthropic, and Google through GDP — local writes and Git publication always stay inside GDP Desktop.

## Supported Providers & Clients

- **OpenAI** (`gdp-with-openai`): Pair ChatGPT’s reach with Codex’s local execution speed — bound by one GDP Desktop policy, verified diffs, and seamless handoff to any other AI. — https://mcp.methe.tech/gdp/with/openai
- **Anthropic** (`gdp-with-anthropic`): Unite Claude’s architectural depth with Claude Code’s terminal speed — anchored by local proof, explicit approval boundaries, and instant cross-provider portability. — https://mcp.methe.tech/gdp/with/anthropic
- **Google** (`gdp-with-google`): Connect Gemini workflows and Antigravity IDE/CLI sessions to your local repositories — with verified proof, multi-node routing, and open handoffs to OpenAI and Anthropic. — https://mcp.methe.tech/gdp/with/google

- **ChatGPT** (Official Plugin · Hosted MCP, `gdp-with-chatgpt`): Connect via the live ChatGPT Plugin or custom MCP server to inspect repos, stage verified patches, and hand off tasks. — https://mcp.methe.tech/gdp/with/openai/chatgpt
- **Codex** (Local Agent · Hosted MCP, `gdp-with-codex`): Connect Codex to GDP MCP or orchestrate local Codex sessions through GDP Desktop with Patch Doctor and proof. — https://mcp.methe.tech/gdp/with/openai/codex
- **Claude** (Hosted MCP Connector, `gdp-with-claude`): Link Claude web, Cowork, or Claude Desktop via remote MCP to inspect local code, review patches, and verify proof. — https://mcp.methe.tech/gdp/with/anthropic/claude
- **Claude Code** (Local Agent · Hosted MCP, `gdp-with-claude-code`): Bind terminal Claude Code sessions to GDP continuity, workspace claims, proof receipts, and local external_agent control. — https://mcp.methe.tech/gdp/with/anthropic/claude-code
- **Gemini** (Hosted MCP · Gemini CLI, `gdp-with-gemini`): Pair Gemini and Gemini CLI with GDP file packs, proof checks, node routing, and seamless handoffs to Antigravity or Codex. — https://mcp.methe.tech/gdp/with/google/gemini
- **Antigravity** (Native IDE/CLI · Hosted MCP, `gdp-with-antigravity`): Coordinate Antigravity IDE and CLI sessions with GDP continuity, multi-node routing, proof gates, and sibling handoffs. — https://mcp.methe.tech/gdp/with/google/antigravity

## Frequently Asked Questions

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
