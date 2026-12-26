# Me the Tech Feed (v1.0.0)

> **Canonical Live Page:** https://feed.methe.tech/  
> **Turkish Version:** [https://github.com/methetech/feed](../../tr/products/product-feed.md)  
> **MCP `doc_id`:** `product-feed` · **Collection:** `products` · **Updated:** 2026-12-26

Open-source MIT catalog of 142 portable AI agent Skills, Prompts, Rules, Agents, Workflows, Policies, Profiles, Connections, Packs, and Conformance Evals.

---

**Open-Source MIT Agent Artifact Catalog** (Live · v1.0.0 · 142 Released Artifacts)

Me the Tech Feed (`https://feed.methe.tech`) is an open, MIT-licensed catalog of **142 portable AI agent artifacts** spanning Skills, Prompts, Rules, Agents, Workflows, Policies, Profiles, Connections, Packs, and companion Conformance Evals (554 synthetic test cases).

## What Feed Contains

Every artifact in Feed v1.0.0 is clean-room authored under the MIT license, carries an explicit security & disclosure declaration, includes a companion README guide, and passes L1/L2 structural and contract conformance checks. Live model benchmarks (L3–L5) and host runtime compatibility remain tracked separately rather than conflated with static validation.

| Artifact Family | Count | MCP Browse Filter |
| --- | ---: | --- |
| `skill` | 16 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "skill" })` |
| `prompt` | 11 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "prompt" })` |
| `rule` | 18 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "rule" })` |
| `agent` | 5 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "agent" })` |
| `workflow` | 7 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "workflow" })` |
| `policy` | 6 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "policy" })` |
| `profile` | 2 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "profile" })` |
| `connection` | 1 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "connection" })` |
| `pack` | 5 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "pack" })` |
| `eval` | 71 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "eval" })` |

## Query Feed Directly Through This MCP Server

All 142 released Feed v1.0.0 artifacts are indexed natively in `https://mcp.methe.tech` under `collection: "feed"`:

- Browse by family: `inspect_methetech({ topic: "catalog", collection: "feed", category: "skill" })`
- Search across Feed + Docs in one call: `search_docs({ query: "evidence first repo", collection: "feed", include_top_docs: 2 })`
- Batch-read multiple artifacts cleanly: `read_docs({ items: [{ doc_id: "feed-evidence-first-repo-work" }, { doc_id: "feed-bounded-capability-design" }] })`

## Canonical Links

- Live Catalog: [feed.methe.tech](https://feed.methe.tech/)
- Canonical Source Repository (MIT): [github.com/methetech/feed](https://github.com/methetech/feed)
