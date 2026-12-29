# GDP with Anthropic — Claude & Claude Code Control Plane

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/anthropic  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/anthropic](../../tr/integrations/gdp-with-anthropic.md)  
> **MCP `doc_id`:** `gdp-with-anthropic` · **Collection:** `integrations` · **Updated:** 2026-12-30

Pair Claude’s deep reasoning and Claude Code’s terminal workflows with GDP Desktop local policies, Patch Doctor verification, and cross-provider continuity.

---

Unite Claude’s architectural depth with Claude Code’s terminal speed — anchored by local proof, explicit approval boundaries, and instant cross-provider portability.

Remote Claude MCP Connector and Local Claude Code Runtime

## Connection Modes

- Claude Custom MCP Connector
- Claude Desktop & Web
- Claude Code Local Bridge

## Verify a change with Claude

### Review the diff in Claude

Use the repository diff and existing GDP test results to identify what still needs checking.

### Run the check in Claude Code

Pass the exact path and check to Claude Code. Run it in the approved repository under local policy.

### Record the result

Keep the test result and any open question in the GDP task so the next reviewer can pick up the same scope.

## Claude ↔ Claude Code Bridge

Draft invariants and architectural trade-offs in Claude, checkpoint them into GDP, and execute bounded refactors in Claude Code — keeping every modified path and test receipt auditable in GDP Desktop.

- **Claude:** Design specs, audits & diff review (`gdp-with-claude`)
- **GDP Desktop & Continuity:** `inspect_continuity`, `external_agent`, `verify_operation`
- **Claude Code:** Terminal refactors & test loops (`gdp-with-claude-code`)

## Product and tool pages

- **Claude** (`gdp-with-claude`): Link Claude web, Cowork, or Claude Desktop via remote MCP to inspect local code, review patches, and verify proof. — https://mcp.methe.tech/gdp/with/anthropic/claude
- **Claude Code** (`gdp-with-claude-code`): Bind terminal Claude Code sessions to GDP continuity, workspace claims, proof receipts, and local external_agent control. — https://mcp.methe.tech/gdp/with/anthropic/claude-code

> GDP is an independent product by Me the Tech and is not affiliated with or endorsed by Anthropic. Anthropic, Claude, and Claude Code are trademarks of their respective owners.

## Frequently Asked Questions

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
