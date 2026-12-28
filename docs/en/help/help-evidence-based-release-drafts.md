# Prepare evidence-based release notes with Newsroom and Wire

> **Canonical Live Page:** https://methe.tech/help/gdp/prepare-evidence-based-release-drafts/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/kanita-dayali-yayin-taslaklari-hazirlama/](../../tr/help/help-evidence-based-release-drafts.md)  
> **MCP `doc_id`:** `help-evidence-based-release-drafts` · **Collection:** `help` · **Updated:** 2026-12-28

Classify Chronicle-derived candidates, draft only evidence-supported claims and distinguish private presentation records from external publication.

---

## Inspect evidence and public readiness

Where exposed and admissible, `inspect_newsroom` classifies candidates from the durable Agora Chronicle and reports claim scope, public readiness, warnings and recommended formats. This is a read-only editorial projection, not new evidence or final marketing copy. Use `inspect_wire` to read friendly presentation stories derived from these candidates. Neither tool approves external publication.

## Compose a bounded draft

Use the exact current candidate ID from Newsroom with `compose_newsroom_draft`, or the exact story ID with `compose_wire_story`. Supported formats include internal presentation and, subject to public-readiness checks, X, LinkedIn or release notes. Public formats fail closed when evidence is not public-ready. The compose calls do not call a model, save drafts or post externally; they produce bounded text based on recorded release status. Do not turn an applied local patch into a released feature.

## Record only when explicitly intended

`record_wire_story` can persist original AI-written presentation copy for an exact current candidate in the private internal Wire presentation ledger. GDP re-resolves candidate identity, certainty, scope and public readiness from its evidence. Caller wording cannot upgrade those facts. This is a separate metadata write, not an Agora post, repository edit, approval, scheduling action or external publication. Review the draft, remove private details and obtain separate publication authorization before using it anywhere public.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
