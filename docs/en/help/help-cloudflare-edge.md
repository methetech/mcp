# Audit and manage Cloudflare DNS, cache and edge rules

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-cloudflare-dns-cache-and-edge/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-dns-onbellek-ve-edge-yonetimi/](../../tr/help/help-cloudflare-edge.md)  
> **MCP `doc_id`:** `help-cloudflare-edge` · **Collection:** `help` · **Updated:** 2026-12-30

Read zone health, DNS records (including SVCB/HTTPS), cache, WAF, redirects and Turnstile, and preview or apply SHA-256-approved edge changes.

---

## Inspect the exact zone before changing DNS or edge rules

Use `inspect_cloudflare_edge` on an online GDP Node with an approved Cloudflare Platform connection. List zones and resolve the exact `zone_id` before calling `audit_zone_health` to inspect DNS records, zone/cache settings, SSL certificate packs, WAF and redirect rules, custom pages, Turnstile sitekeys (never widget secrets), GraphQL analytics summaries, and audit logs. For Level 1–5 AI agent web readiness scoring (`audit_agent_readiness`, zero OAuth required), see the dedicated **Audit Agent-Ready Web Surfaces** guide.

## Preview the exact external change

Preview DNS record upsert/delete (`A`, `AAAA`, `CNAME`, `TXT`, `MX`, `NS`, `SRV`, `CAA`, plus RFC 9460 `SVCB` and `HTTPS` records), URL/prefix cache purge, cache/zone settings, WAF rule, redirect rule, or Turnstile widget creation through `inspect_cloudflare_edge`. Supply a fresh UUID v4 `request_id` (and optional `preview_ttl_seconds`, default `86400`s / 24h), review the exact zone, record, rule, or URL list and returned 64-hex SHA-256, and apply via `manage_cloudflare_edge` with the matching `request_id` and `sha256`. Reversible subdomain DNS upserts and cache purges can execute under an active **Safe Cloud Autopilot** lease with pre-change rollback snapshots, whereas apex (`@`), `MX`, and `NS` DNS changes and destructive deletions always require explicit human approval.

## Verify and reconcile

Read `get_change_receipt`, then inspect fresh DNS/settings/rule inventory and probe the live public HTTPS URL directly. Provider API acceptance alone does not guarantee worldwide DNS propagation or clean CDN caching; reconcile ambiguous outcomes via `get_change_receipt` rather than repeating a destructive mutation.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
