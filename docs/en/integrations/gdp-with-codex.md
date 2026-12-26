# GDP with OpenAI Codex — Local Agent Coordination & Proof

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/openai/codex  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/openai/codex](../../tr/integrations/gdp-with-codex.md)  
> **MCP `doc_id`:** `gdp-with-codex` · **Collection:** `integrations` · **Updated:** 2026-12-26

Run OpenAI Codex against local repositories with GDP MCP tools, external_agent orchestration, Patch Doctor verification, and cross-provider continuity.

---

**Local Agent · Hosted MCP** — Give Codex structured continuity, Patch Doctor safety, and cross-provider handoffs — whether Codex calls GDP over MCP or GDP orchestrates Codex locally.

## Technical Connection Profile

- **Direction:** Bidirectional · MCP Inbound + external_agent Outbound
- **Channel:** `https://mcp.methe.tech/gdp/mcp ↔ GDP Desktop`
- **Authentication:** OAuth 2.1 (MCP) + Local Policy Mode (external_agent)
- **Authority:** Approved repo bounds, Emergency Pause & Git publish gate
- **Key GDP Tools:** `external_agent`, `inspect_task_context`, `checkpoint_context`, `prove_patch`, `request_git_publication`

## How It Works

### 1. Zero Cold-Start Context

Pull the latest GDP checkpoint from ChatGPT, Claude, or Antigravity straight into a fresh Codex session.

### 2. Sibling Scope Protection

Check active workspace claims and Agora chronicles before Codex edits files shared with another agent.

### 3. Turn Complete ≠ Task Done

GDP verifies real working-tree diffs and test exit codes instead of trusting a finished Codex turn blindly.

### 4. Remote-Triggered Local Codex

Dispatch bounded Codex tasks from a remote client through GDP Desktop with idempotency keys and event cursors.

## Step-by-Step Setup

### 1. Verify Codex & GDP Desktop locally

Keep GDP Desktop running with your target repository approved in Inspect, and ensure your local Codex CLI or app is signed in.

### 2. Connect Codex to GDP MCP

Add https://mcp.methe.tech/gdp/mcp in Codex MCP settings and complete OAuth authorization through your browser.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Optional: Discover Codex via external_agent

From another connected AI (like ChatGPT or Claude), ask GDP to discover the local Codex runtime and review its effective permission scope before creating a session.

## Example Starter Prompts

- **Resume saved mission in Codex:** "Call inspect_task_context and discover_contexts for this repository, then resume the latest GDP checkpoint before editing."
- **Checkpoint & hand off for review:** "Verify our changed files and check results, then save a GDP checkpoint so Claude can run an independent review."

## Cross-Tool Handoff Recipes

### Codex → ChatGPT (Status & Mobile Review)
- **Flow:** Codex finishes branch work → checkpoint_context → ChatGPT reviews remotely
- Leave your desk while keeping the verified diff summary, check outputs, and open questions accessible from ChatGPT.

### Codex → Claude Code (Cross-Agent Audit)
- **Flow:** Codex patches → GDP Proof & Continuity → Claude Code audits & hardens
- Pair two independent coding agents on the same repository without merge collisions or lost context.

## Local Security & Authority Boundaries

- GDP never installs Codex or manages your OpenAI subscription credentials.
- Every external_agent session enforces exact session_id, runtime generation, and idempotency keys.
- Emergency Pause and blocked-command lists remain enforced on your machine.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by OpenAI.

## Frequently Asked Questions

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
