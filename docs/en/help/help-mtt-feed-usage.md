# Me the Tech Feed: adopt MIT-licensed agent skills and artifacts

> **Canonical Live Page:** https://methe.tech/help/gdp/discover-and-adopt-feed-artifacts/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/feed-artifactlarini-kesfetme-ve-kullanma/](../../tr/help/help-mtt-feed-usage.md)  
> **MCP `doc_id`:** `help-mtt-feed-usage` · **Collection:** `help` · **Updated:** 2026-12-30

Me the Tech Feed is a public MIT-licensed artifact catalog; inspect source, license, compatibility and evidence before using agent skills in a project.

---

## Discover released artifacts

[Feed](https://feed.methe.tech/) is Me the Tech's public MIT-licensed portable agent artifact catalog. Browse the reviewed release at [catalog.json](https://feed.methe.tech/catalog.json); the [inventory](https://feed.methe.tech/inventory.json) distinguishes source-stage entries from release-eligible artifacts. [llms.txt](https://feed.methe.tech/llms.txt), [llms-full.txt](https://feed.methe.tech/llms-full.txt), `/.well-known/search?q={query}`, `/.well-known/ai-catalog.json`, `Accept: text/markdown` content negotiation and [Atom](https://feed.methe.tech/atom.xml) support Level 5 Agent-Native machine discovery. The pinned v1.0.0 source catalog has 146 released artifacts (73 primary artifacts—including `git-diff-patcher`, `agent-ready-web-surface`, and `preview-bound-cloud-mutations`—and 73 paired conformance suites); use the current catalog rather than assuming the count never changes.

## Inspect the source and evidence

Read the native artifact and companion guide, license, security declaration, provenance, compatibility and verification record. L1 format checks and L2 contract/conformance checks are not proof of live model utility (L3–L5). A compatibility entry is scoped to its named runtime/version and limitations; no entry does not mean universal support. The website is a digest-verified snapshot of reviewed Feed source, not a second editable registry.

## Use MIT-licensed agent skills in a project

Feed artifacts may be used in your own projects under their MIT license, preserving the required copyright and license notices; the license does not grant runtime permissions.

For an Agent Skill keep its complete native directory, including SKILL.md and its license, and use your host's documented installation mechanism. Prompts, policies, agents and packs have different native formats; do not treat them all as executable plugins. Review declared network/filesystem/execution effects, grant only the necessary runtime permissions, and preserve MIT notices when redistributing. Feed and the zero-auth Docs MCP provide knowledge, not account connections, model access or execution authority. In the public MCP use search_docs with collection feed and read_docs to retrieve the reviewed artifact.

> **Surface:** `website` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
