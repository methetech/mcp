# GDP with OpenAI — ChatGPT & Codex Local Control

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/openai  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/openai](../../tr/integrations/gdp-with-openai.md)  
> **MCP `doc_id`:** `gdp-with-openai` · **Collection:** `integrations` · **Updated:** 2026-12-30

Connect ChatGPT via the official GDP Plugin or hosted MCP and coordinate OpenAI Codex locally under GDP Desktop approval, Patch Doctor, and cross-provider continuity.

---

Pair ChatGPT’s reach with Codex’s local execution speed — bound by one GDP Desktop policy, verified diffs, and seamless handoff to any other AI.

Official ChatGPT Plugin, Hosted MCP, and Local Codex Runtime

## Connection Modes

- Official ChatGPT Plugin
- Hosted OAuth MCP
- Codex Local Bridge

## Prepare a patch for publication

### Scope the change in ChatGPT

Inspect the approved repository and record the affected files and acceptance checks in GDP.

### Test the patch in Codex

Resume the task in Codex, review the diff in GDP and run the checks for the changed files.

### Select the paths to publish

Review the test results and choose the exact files and branch before requesting Git publication.

## ChatGPT ↔ Codex Bridge

Start a feature breakdown or bug investigation in ChatGPT, checkpoint the exact scope in GDP, and execute the patch cycle locally with Codex — then verify every check receipt in GDP Desktop.

- **ChatGPT:** Planning, triage & remote review (`gdp-with-chatgpt`)
- **GDP Desktop & Continuity:** `checkpoint_context`, `doctor_patch`, `prove_patch`
- **Codex:** Local branch edits & check runs (`gdp-with-codex`)

## Product and tool pages

- **ChatGPT** (`gdp-with-chatgpt`): Connect via the live ChatGPT Plugin or custom MCP server to inspect repos, stage verified patches, and hand off tasks. — https://mcp.methe.tech/gdp/with/openai/chatgpt
- **Codex** (`gdp-with-codex`): Connect Codex to GDP MCP or orchestrate local Codex sessions through GDP Desktop with Patch Doctor and proof. — https://mcp.methe.tech/gdp/with/openai/codex

> GDP is an independent product by Me the Tech and is not affiliated with or endorsed by OpenAI. OpenAI, ChatGPT, and Codex are trademarks of their respective owners.

## Frequently Asked Questions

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
