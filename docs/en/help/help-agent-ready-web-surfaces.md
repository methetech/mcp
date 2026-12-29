# Audit Level 1-5 AI agent web readiness and DNS-AID discovery

> **Canonical Live Page:** https://methe.tech/help/gdp/audit-agent-ready-web-surfaces/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ajan-hazir-web-yuzeylerini-denetleme/](../../tr/help/help-agent-ready-web-surfaces.md)  
> **MCP `doc_id`:** `help-agent-ready-web-surfaces` · **Collection:** `help` · **Updated:** 2026-12-30

Run zero-OAuth audit_agent_readiness scans across public HTTPS origins, configure Content-Signal, Link, Markdown negotiation, well-known discovery and RFC 9460 SVCB DNS-AID records, and verify live edge responses.

---

## Run a zero-OAuth Level 1-5 agent readiness audit

Use `inspect_cloudflare_edge(operation="audit_agent_readiness")` to score up to **five** public HTTPS URLs (`target_urls`) across the Level 1–5 AI agent web readiness checks (`scan_profile`: `all`, `content`, or `apiApp`). This hosted fast-path requires **no Cloudflare OAuth connection** and performs **zero D1 writes**, returning structured pass/warn/fail diagnostics and actionable fix hints per origin:

- **Crawl & Transport (`L1–L2`)**: `robots.txt` with `Content-Signal` (`ai-train`, `search`, `ai-input`), `sitemap.xml`, RFC 8288 `Link` response headers, and `Accept: text/markdown` negotiation with `Vary: Accept` and `x-markdown-tokens`.
- **Machine Discovery (`L3–L4`)**: `/.well-known/search?q=…`, `/.well-known/ai-catalog.json` (ARD), `/.well-known/api-catalog` (RFC 9727), `/.well-known/agent-card.json` (A2A), `/.well-known/agent-skills/index.json`, `/.well-known/poppy.json`, `auth.md`, RFC 9728 OAuth Protected Resource Metadata (including path-inserted PRM for subpages), and SEP-2127 MCP Server Cards.
- **Native Agent Protocols (`L5`)**: RFC 9460 DNS-AID `SVCB` records (`_mcp._agents.<host>`, `_a2a._agents.<host>`), WebMCP browser tool registration (`navigator.modelContext`), and applicable commerce discovery (such as UCP or x402 where genuinely supported—never fabricated).

## Publish DNS-AID SVCB/HTTPS records and edge discovery headers

When an audit reveals missing DNS-AID records on a Cloudflare-managed zone, preview the exact RFC 9460 `SVCB` or `HTTPS` record with `inspect_cloudflare_edge(operation="preview_dns_record_upsert")` (`svc_priority`, `svc_target`, `svc_params`) and apply via `manage_cloudflare_edge(operation="apply_dns_record_upsert")` using the matching `request_id` and SHA-256 (or under an active **Safe Cloud Autopilot** lease for eligible subdomain records). For portable implementation guidance across static, Worker, and Pages surfaces, load the MIT Feed skill `agent-ready-web-surface` via `https://feed.methe.tech/skills/agent-ready-web-surface` or `https://mcp.methe.tech/`.

## Verify live edge responses and purge stale negative caches

A successful Pages or Worker deployment does not guarantee every edge PoP serves the new discovery file—newly added static files such as `/webmcp.js` or `/.well-known/*` can remain pinned behind a cached `404` from an earlier probe. Purge the exact affected URLs via `preview_cache_purge` / `apply_cache_purge`, then re-run `audit_agent_readiness` against the live public URLs (including subpages) to confirm both HTTP `200` status and accurate `Content-Type` / `Vary` headers.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
