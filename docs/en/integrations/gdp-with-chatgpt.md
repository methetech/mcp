# GDP with ChatGPT — Official Plugin & Local Repo Control

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/openai/chatgpt  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/openai/chatgpt](../../tr/integrations/gdp-with-chatgpt.md)  
> **MCP `doc_id`:** `gdp-with-chatgpt` · **Collection:** `integrations` · **Updated:** 2026-12-26

Connect ChatGPT to your local Git repositories through the approved Git Diff Patcher plugin or hosted MCP endpoint with GDP Desktop local policy and verifiable diffs.

---

**Official Plugin · Hosted MCP** — Turn ChatGPT into a verified remote operator for your local repositories — via the approved ChatGPT Plugin or custom MCP, without ever giving up local approval.

## Technical Connection Profile

- **Direction:** Inbound · Hosted MCP over HTTPS
- **Channel:** `https://mcp.methe.tech/gdp/mcp`
- **Authentication:** OAuth 2.1 + Me the Tech account or Desktop link
- **Authority:** GDP Desktop Inspect (local policy gates every write)
- **Key GDP Tools:** `inspect_task_context`, `read_files`, `submit_patch`, `prove_patch`, `checkpoint_context`
- **Open in ChatGPT Plugins:** https://chatgpt.com/apps/git-diff-patcher-bridge/asdk_app_6a11f8d088cc8191b6b6abf3eea51778 (Approved ChatGPT Plugin — connects directly to mcp.methe.tech/gdp/mcp)

## How It Works

### 1. Inspect From Anywhere

Read files, git status, and diffs from desktop or mobile browser while GDP Desktop stays online at home.

### 2. Verified Patch Submission

ChatGPT proposes unified diffs through Patch Doctor instead of dumping brittle code blocks to copy-paste.

### 3. Observable Check Runs

Suggest tests and inspect real exit codes and command outputs recorded by your local machine.

### 4. Checkpoint to Any Agent

Save your mission state with checkpoint_context and resume immediately in Codex, Antigravity, or Claude Code.

## Step-by-Step Setup

### 1. Open GDP Desktop & approve a repo

Start GDP Desktop on Windows, open your Git repository in Inspect, and confirm your local policy mode.

### 2. Connect the official Plugin or MCP URL

Open Git Diff Patcher from ChatGPT Plugins (or add https://mcp.methe.tech/gdp/mcp as a custom MCP server on eligible workspaces) and finish browser OAuth.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Select your device & verify read-only first

Enable Git Diff Patcher in your chat, pick the exact Desktop node and workspace, and start with a read-only git status check.

## Example Starter Prompts

- **First safe check:** "List my connected GDP devices, select my active workspace, and summarize current git status without modifying any files."
- **Checkpoint for handoff:** "Save a GDP checkpoint for this Task and Lane with our verified findings, affected file paths, and the exact next step for Codex."

## Cross-Tool Handoff Recipes

### ChatGPT → Codex (Same OpenAI Stack)
- **Flow:** ChatGPT scopes → checkpoint_context → Codex implements locally
- Plan architecture and inspect git diffs in ChatGPT, then hand off the exact Lane to Codex for rapid local branch edits.

### ChatGPT → Antigravity (Cross-Provider)
- **Flow:** ChatGPT triages → GDP Continuity → Antigravity delivers & proves
- Move effortlessly from a ChatGPT web conversation into an Antigravity IDE/CLI workspace without re-explaining your repo.

## Local Security & Authority Boundaries

- Authorization never selects a repository automatically or bypasses Inspect approval.
- Full write-capable custom MCP plugins depend on your ChatGPT plan and workspace role.
- Git commit and push always remain separate local actions in GDP Desktop.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by OpenAI.

## Frequently Asked Questions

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
