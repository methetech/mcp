# GDP with Antigravity — Agentic IDE & CLI Control Plane

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google/antigravity  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google/antigravity](../../tr/integrations/gdp-with-antigravity.md)  
> **MCP `doc_id`:** `gdp-with-antigravity` · **Collection:** `integrations` · **Updated:** 2026-12-26

Pair Antigravity IDE and CLI workflows with GDP’s hosted MCP control plane for multi-node routing, continuity checkpoints, Patch Doctor proof, and cross-provider handoffs.

---

**Native IDE/CLI · Hosted MCP** — Supercharge Antigravity IDE and CLI with shared continuity, multi-node routing, Agora workspace coordination, and verifiable Git publication.

## Technical Connection Profile

- **Direction:** Bidirectional · Native MCP Plugin + external_agent Runtime
- **Channel:** `https://mcp.methe.tech/gdp/mcp ↔ GDP Desktop`
- **Authentication:** OAuth 2.1 + GDP Coworker Control Plane
- **Authority:** Local Git ownership, Agora claims & proof receipts
- **Key GDP Tools:** `inspect_task_context`, `checkpoint_context`, `inspect_workspace_chronicle`, `prove_patch`, `request_git_publication`

## How It Works

### 1. Instant Multi-Repo Orientation

Call inspect_task_context and list_gdp_nodes so Antigravity knows active lanes, claims, and remote machines immediately.

### 2. Agora & Sibling Harmony

Preserve concurrent edits from teammates or sibling agents using workspace coordination and chronicle logs.

### 3. Claim ≠ Proof Enforcement

Pair Antigravity’s local execution with GDP’s proof obligations and operation receipts before reporting done.

### 4. Carry State Across Devices & AIs

Checkpoint long Antigravity sessions into GDP so ChatGPT, Codex, Claude, or another Antigravity run resumes seamlessly.

## Step-by-Step Setup

### 1. Run GDP Desktop on your machine

Keep GDP Desktop online with your target repositories approved in Inspect so both local and remote nodes stay discoverable.

### 2. Connect GDP MCP in Antigravity

Add https://mcp.methe.tech/gdp/mcp in Antigravity MCP servers (or install the GDP plugin) and authorize via browser OAuth.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Checkpoint before every handoff

Use checkpoint_context at major milestones so context compaction or switching to Codex/Claude never loses verified proof.

## Example Starter Prompts

- **Start coordinated task:** "Call inspect_task_context and inspect_workspace_chronicle first, then outline our safe edit scope before changing files."
- **Checkpoint & prepare publication:** "Run verification checks, prove our changed files, and record a GDP checkpoint before requesting Git publication."

## Cross-Tool Handoff Recipes

### Antigravity → Gemini (Deep Analysis Loop)
- **Flow:** Antigravity gathers evidence → checkpoint_context → Gemini synthesizes
- Hand off dense build logs, test traces, and diffs to Gemini for wide-context diagnosis, then pull conclusions back.

### Antigravity → Codex (Parallel or Follow-Up)
- **Flow:** Antigravity checkpoints → GDP Lane & Claims → Codex continues safely
- Split independent modules or pass an active mission directly between Antigravity and Codex without losing verification state.

## Local Security & Authority Boundaries

- GDP coordinates continuity, proof, and multi-node routing without replacing Antigravity’s native editor speed.
- Unrelated dirty files are preserved; Git publication stays explicit.
- External Antigravity sessions orchestrated via GDP obey local policy and Emergency Pause.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Google.

## Frequently Asked Questions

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
