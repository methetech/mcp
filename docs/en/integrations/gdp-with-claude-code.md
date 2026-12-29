# GDP with Claude Code — Terminal Coordination & Verification

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/anthropic/claude-code  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/anthropic/claude-code](../../tr/integrations/gdp-with-claude-code.md)  
> **MCP `doc_id`:** `gdp-with-claude-code` · **Collection:** `integrations` · **Updated:** 2026-12-30

Pair Claude Code terminal workflows with GDP Desktop local policy, multi-agent coordination, proof verification, and seamless handoffs to ChatGPT, Codex, or Antigravity.

---

**Local Agent · Hosted MCP** — Keep Claude Code’s terminal velocity while adding shared continuity, multi-agent scope guards, and verifiable evidence across every repository.

## Technical Connection Profile

- **Direction:** Bidirectional · MCP Inbound + external_agent Outbound
- **Channel:** `https://mcp.methe.tech/gdp/mcp ↔ GDP Desktop`
- **Authentication:** OAuth 2.1 (MCP) + Local Session Policy (external_agent)
- **Authority:** Explicit repo scope, blocked commands & Git publish gate
- **Key GDP Tools:** `external_agent`, `inspect_workspace_coordination`, `checkpoint_context`, `prove_patch`, `verify_operation`

## How It Works

### 1. No Blind File Collisions

Inspect active workspace claims and chronicle events before Claude Code edits files touched by sibling sessions.

### 2. Survive Compaction & Limits

Persist verified progress in GDP checkpoints so context resets or quota hits never erase engineering decisions.

### 3. Orchestrate From Afar

Start, observe, or message a bounded local Claude Code session from ChatGPT, Claude, or Antigravity via external_agent.

### 4. Verified Delivery Gate

Separate implementation from Git publication: check diffs and real command exits in GDP Desktop before pushing.

## Step-by-Step Setup

### 1. Prepare your repo in GDP Desktop

Open and approve the repository in GDP Desktop Inspect, and review your command allow/block rules.

### 2. Register GDP MCP in Claude Code

Add the hosted GDP MCP endpoint to your Claude Code MCP configuration and complete browser OAuth authorization.

```text
claude mcp add --transport http gdp https://mcp.methe.tech/gdp/mcp
```

### 3. Coordinate with inspect_task_context

Start substantive terminal tasks by orienting on live GDP task, lane, and workspace coordination state.

## Example Starter Prompts

- **Orient before editing:** "Call inspect_task_context and inspect_workspace_coordination for this repo, then summarize any active sibling work before editing."
- **Hand off verified work:** "Run our checks, verify the resulting diff, and save a GDP checkpoint so we can review or publish from GDP Desktop."

## Cross-Tool Handoff Recipes

### Claude Code → Claude (Executive Audit)
- **Flow:** Claude Code runs tests → GDP Proof Receipt → Claude audits architecture
- Send verified check receipts and checkpoints back to Claude for high-level architectural review.

### Claude Code → Gemini (Wide-Context Check)
- **Flow:** Claude Code refactors → checkpoint_context → Gemini checks cross-repo impact
- Hand off a refactored branch checkpoint to Gemini to scan wide documentation or cross-repo ripples.

## Local Security & Authority Boundaries

- GDP does not install Claude Code or store your Anthropic API/subscription keys.
- Local blocked-command rules and Emergency Pause override remote prompts.
- No session turn is accepted as proof without real local verification.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Anthropic.

## Frequently Asked Questions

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
