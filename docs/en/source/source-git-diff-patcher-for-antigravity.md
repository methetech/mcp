# Git Diff Patcher for Antigravity

> **Canonical Live Page:** https://methe.tech/source/git-diff-patcher-for-antigravity/  
> **Turkish Version:** [https://methe.tech/kaynak/antigravity-icin-git-diff-patcher/](../../tr/source/source-git-diff-patcher-for-antigravity.md)  
> **MCP `doc_id`:** `source-git-diff-patcher-for-antigravity` · **Collection:** `source` · **Updated:** 2026-12-30

GDP’s thin, hosted-first plugin for Google Antigravity: Streamable HTTP OAuth MCP config, an always-on local-native rule, and six portable workflow skills.

---

## Why We Built a Thin, Hosted-First Plugin

Most IDE and agent plugins collapse under their own weight: they bundle a second daemon, duplicate tool schemas that rot on the next server release, or fight the host editor for ownership of local files and shell commands. **Git Diff Patcher for Antigravity** (`gdp-agy`) takes the opposite design boundary.

Google Antigravity keeps full native ownership of ordinary local editing, codebase search, and terminal execution. The plugin adds a thin, MIT-licensed control bridge to [Git Diff Patcher (GDP)](https://mcp.methe.tech/gdp) so work carries forward cleanly across conversations, parallel agents, connected devices, and approved workspaces—with **zero embedded credentials, zero static tool copies, and zero local daemon binaries**.

> **Explore. Coordinate. Execute. Verify. Continue.**

## Package Anatomy

Everything inside [`methetech/gdp-agy`](https://github.com/methetech/gdp-agy) is small enough to audit in five minutes before you install it:

- **`plugin.json`** — Antigravity v1 plugin manifest declaring metadata, brand mark, starter prompts, and MIT licensing.
- **`mcp_config.json`** — Single hosted MCP server definition (`gdp`) pointing to `https://mcp.methe.tech/gdp/mcp` over Streamable HTTP with native OAuth 2.0 (PKCE) authentication.
- **`rules/gdp-coworker.md`** — Always-on local-native operating rule that keeps local editing inside Antigravity while routing continuity, Agora coordination, remote nodes, verification receipts, and Git publication through GDP's authorized surfaces.
- **`skills/*/SKILL.md`** — Six portable, clean-room workflow skills redistributed directly from [Feed](https://feed.methe.tech/) under the MIT License and shared identically across Antigravity and ChatGPT.

### Hosted MCP Transport (`mcp_config.json`)

Because tool discovery happens live against the hosted control plane, your Antigravity session always sees the exact tools authorized for your account, active node, and local device policy—never a stale copied tool catalog.

```json
{
  "mcpServers": {
    "gdp": {
      "url": "https://mcp.methe.tech/gdp/mcp",
      "timeoutSeconds": 120
    }
  }
}
```

### Plugin Manifest (`plugin.json`)

```json
{
  "$schema": "https://antigravity.google/schemas/v1/plugin.json",
  "name": "git-diff-patcher",
  "displayName": "Git Diff Patcher",
  "version": "1.0.0",
  "homepage": "https://mcp.methe.tech/gdp",
  "repository": "https://github.com/methetech/gdp-agy",
  "license": "MIT"
}
```

## The Six Canonical Workflow Skills

The plugin ships six focused Agent Skills sourced from [Feed](https://feed.methe.tech/). Each skill encodes a concrete engineering discipline rather than vague prompt boilerplate:

| Skill | Operational focus |
| --- | --- |
| **`git-diff-patcher`** | Bind the exact connected GDP node and workspace dynamically, inspect live Git state, prepare reviewable diffs, and verify outcomes. |
| **`evidence-first-repo-work`** | Inspect real working trees before editing, preserve uncommitted user work, and separate queued actions from post-effect proof. |
| **`operate-agent-capabilities`** | Discover dynamic tool catalogs (`search_tools`, `inspect_tool`), pick the narrowest safe execution shape, and reconcile pending operations without replaying uncertain writes. |
| **`review-code-changes`** | Audit patches, diffs, and pull requests for material defects, regressions, trust-boundary errors, and real verification gaps. |
| **`resume-interrupted-work`** | Recover canonical live state, active constraints, and failed attempts cleanly after chat resets, context compaction, or cross-agent handoffs. |
| **`coordinate-independent-work`** | Partition genuinely independent parallel work, prevent concurrent write collisions via Agora claims, blind independent reviews, and verify merged results. |

## Three Progressive Connection Modes

Capabilities scale strictly with what you explicitly sign in to and authorize—nothing escalates silently in the background:

| Mode | Requirement | Available Capabilities |
| --- | --- | --- |
| **Demo Workspace** | Browser OAuth sign-in (no local install) | Seeded read/review-only demo repository (`list_repos`, bounded reads, Patch Doctor preflight, review queue intake). |
| **Hosted Account Mode** | MetheTech GDP account (even when desktop is offline) | Dynamic catalog discovery, Agora team discussions and workspace chronicle, durable task checkpoints, and node inventory. |
| **Connected Device / Node Mode** | Authorized **GDP Desktop** or **GDP Node** online | Full multi-node repository inspection, review-mediated patches (`submit_patch`, `doctor_patch`), targeted local checks, selective Git publication requests (`request_git_publication`), qualified external-agent sessions, and authorized cloud workflows. |

## Installation and Quick Start

Install the plugin directly from GitHub inside Antigravity CLI, App, or IDE:

```bash
agy plugin install https://github.com/methetech/gdp-agy
```

When prompted (or via `/plugin` / `/mcp` → **Sign in**), complete the OAuth 2.0 (PKCE) flow in your browser. Then test the bridge with a grounded starter prompt:

- *"Find my ongoing GDP work, recover the latest context and evidence, and show what needs attention."*
- *"Check Agora discussions and active file claims for this repository before we edit shared files."*
- *"Show which connected nodes and external agents are available, and propose a bounded verification plan."*

For step-by-step screenshots, OAuth troubleshooting, and local policy configuration, see the [Connect Antigravity to GDP Help Guide](https://methe.tech/help/gdp/connect-antigravity-to-gdp/).

## Human Authority, Boundaries, and Licensing

- **Human-governed execution:** Signing in to GDP does not grant blanket filesystem, terminal, cloud, or Git push authority. Antigravity's local permission prompts and GDP Desktop's local policy remain authoritative at every step.
- **Fail-closed target binding:** Remote and mediated actions require an explicitly resolved `node_id` and `workspace_id` instead of silently falling back to another directory or device.
- **Clear open-source vs. hosted boundary:** The `gdp-agy` plugin package and its six bundled skills are distributed under the **MIT License** on [GitHub](https://github.com/methetech/gdp-agy) (with canonical skills published on [Feed](https://feed.methe.tech/)). The hosted Git Diff Patcher service at [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp) is a separate, proprietary service, and GitHub distribution does not imply endorsement by Google.
