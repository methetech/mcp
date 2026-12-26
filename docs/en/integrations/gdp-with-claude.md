# GDP with Claude — Remote MCP Connector & Local Approval

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/anthropic/claude  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/anthropic/claude](../../tr/integrations/gdp-with-claude.md)  
> **MCP `doc_id`:** `gdp-with-claude` · **Collection:** `integrations` · **Updated:** 2026-12-26

Connect Claude and Claude Desktop to local Git repositories via GDP’s hosted OAuth MCP endpoint while keeping execution policy and proof local in GDP Desktop.

---

**Hosted MCP Connector** — Bring Claude’s careful reasoning directly to your local repositories over HTTPS MCP — with explicit local approval, Patch Doctor safety, and cross-provider continuity.

## Technical Connection Profile

- **Direction:** Inbound · Remote Custom MCP Connector
- **Channel:** `https://mcp.methe.tech/gdp/mcp`
- **Authentication:** OAuth 2.1 browser authorization (Free, Pro, Max, Team, Enterprise)
- **Authority:** GDP Desktop Inspect (approval, active, or custom policy)
- **Key GDP Tools:** `read_files`, `search_repo`, `doctor_patch`, `verify_claim`, `checkpoint_context`

## How It Works

### 1. Grounded Architecture Specs

Let Claude read live repository files directly instead of reasoning over stale snippets.

### 2. Independent Diff Review

Inspect incoming patches and check runs produced by Codex, Antigravity, or Claude Code against real evidence.

### 3. Surgical Diff Proposals

Submit clean unified patches into GDP Desktop’s Inspect queue with automatic hunk diagnosis and rollback history.

### 4. Long-Mission Checkpoints

Distill long architectural discussions into bounded GDP checkpoints that any terminal agent can execute cleanly.

## Step-by-Step Setup

### 1. Start GDP Desktop & open your repo

Open GDP Desktop on the Windows machine that owns the repository and approve the target folder in Inspect.

### 2. Add the custom MCP connector in Claude

Open Customize → Connectors → + Add → Add custom connector (or Organization settings on Team/Enterprise), enter Git Diff Patcher and https://mcp.methe.tech/gdp/mcp, then complete OAuth.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Enable in chat & confirm node

Use + → Connectors in a Claude chat to enable Git Diff Patcher, list devices, and pick the exact repository workspace.

## Example Starter Prompts

- **Inspect & audit working tree:** "Select my active GDP device and workspace, inspect the current git diff and recent check runs, and report any regressions without writing files."
- **Save spec checkpoint:** "Record a GDP checkpoint capturing our architecture decisions, protected invariants, and the exact file list for Claude Code or Antigravity."

## Cross-Tool Handoff Recipes

### Claude → Claude Code (Design to Terminal)
- **Flow:** Claude writes spec → checkpoint_context → Claude Code implements & tests
- Move seamlessly from high-level design in Claude web/desktop into fast terminal execution in Claude Code.

### Claude → Codex (Cross-Provider Execution)
- **Flow:** Claude audits & scopes → GDP Lane → Codex builds on branch
- Use Claude for critical design reviews and let Codex execute the bounded patch cycle on the exact same GDP Task.

## Local Security & Authority Boundaries

- Anthropic connects to the hosted HTTPS gateway — your local ports stay closed.
- Organization admins control connector publishing on Team and Enterprise plans.
- Connector authorization alone never executes a patch or Git push.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Anthropic.

## Frequently Asked Questions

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
