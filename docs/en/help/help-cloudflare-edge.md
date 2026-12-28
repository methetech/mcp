# Audit and manage Cloudflare DNS, cache and edge

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-cloudflare-dns-cache-and-edge/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-dns-onbellek-ve-edge-yonetimi/](../../tr/help/help-cloudflare-edge.md)  
> **MCP `doc_id`:** `help-cloudflare-edge` · **Collection:** `help` · **Updated:** 2026-12-28

Read zone health and preview DNS, caching, security, redirect and Turnstile changes with explicit approval boundaries.

---

## Inspect the exact zone

Use `inspect_cloudflare_edge` on an online GDP Node with an approved connection. List zones and resolve the exact zone ID before calling `audit_zone_health`. Inspect DNS, zone/cache settings, SSL certificate packs, WAF and redirect rules, custom pages, Turnstile sitekeys (never widget secrets), analytics summaries and audit logs as needed. Start with reads; account access is not permission to change every domain.

## Preview the exact external change

Preview DNS upsert/delete, URL cache purge, cache/zone settings, WAF rule, redirect rule or Turnstile widget creation through the inspect tool. Supply an explicit connection and UUID v4 request ID, inspect the exact zone, record, rule or URL list and the returned SHA-256. Apply through `manage_cloudflare_edge` only with the same request ID and digest. Apex, MX and NS DNS changes, production mutations and destructive actions require explicit local hash approval. A preview performs no provider mutation.

## Verify and reconcile

Read `get_change_receipt`, then fresh DNS/settings/rule or widget inventory as appropriate. Where relevant, verify external resolution or the actual public response separately; provider acceptance alone does not guarantee worldwide DNS propagation or cache behavior. Reconcile ambiguous results rather than repeating a destructive action.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
