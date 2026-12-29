# GDP Tools: HOSTED WEBSITE & COMMERCE CONNECTORS (6 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-hosted-integrations.md)  
> **MCP `doc_id`:** `gdp-tools-hosted-integrations` · **Collection:** `reference` · **Updated:** 2026-12-30

6 GDP tools in HOSTED WEBSITE & COMMERCE CONNECTORS: inspect_wix, manage_wix, inspect_google_web, manage_google_web, inspect_google_commerce, manage_google_commerce.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **6 tools** in the **HOSTED WEBSITE & COMMERCE CONNECTORS** group of the GDP Tool Atlas.

## inspect_wix

Inspect authorized Wix sites, apps, products, orders, CMS, pages, SEO, bookings and related resources; preview typed changes.

- **Policy Boundary:** Read-only inspection or preview; user-authorized scope and bounded resources.
- **Inputs:** operation; site_id, resource_kind, item_id, query or preview fields as applicable.
- **Outputs:** Connection status, bounded resources, audit snapshot or approval_sha256.
- **Workflow Role:** Audit a Wix site before any authorized change.
- **How-to guide:** Inspect and manage authorized Wix sites (`help-wix-site-operations`)

## manage_wix

Connect/disconnect Wix OAuth or apply previewed content updates, media imports and site lifecycle changes.

- **Policy Boundary:** Exact preview approval_sha256 for mutations; external publish requires explicit confirmation.
- **Inputs:** operation; applicable approval_sha256, site_id, fields, lifecycle_action, confirm_external_publish.
- **Outputs:** Connection handoff or change outcome.
- **Workflow Role:** Preview, obtain authorization, apply and reconcile.
- **How-to guide:** Inspect and manage authorized Wix sites (`help-wix-site-operations`)

## inspect_google_web

Read PageSpeed/CrUX, Search Console, GA4 and Tag Manager; audit URLs and GTM health (with tag_firing_breakdown excluding paused tags from missing-in-realtime alerts); preview changes.

- **Policy Boundary:** No writes; public CrUX data differs from OAuth-scoped account data.
- **Inputs:** operation; url, site_url, property_id, account/container/workspace IDs or preview fields.
- **Outputs:** Performance, indexing, analytics or tag firing diagnostics; preview approval hash.
- **Workflow Role:** Diagnose web performance and growth before changing anything.
- **How-to guide:** Audit web performance and measurement with Google (`help-google-web-measurement`)

## manage_google_web

Authorize incremental Google capability packs or apply previewed Search Console sitemap and GTM draft/publish changes.

- **Policy Boundary:** Mutations require matching approval_sha256; live GTM publish needs confirm_live_js_publish.
- **Inputs:** operation; packs or approval_sha256 and operation-specific fields.
- **Outputs:** OAuth or change outcome.
- **Workflow Role:** Preview and authorize exact sitemap or tag operation.
- **How-to guide:** Audit web performance and measurement with Google (`help-google-web-measurement`)

## inspect_google_commerce

Inspect Merchant API v1 products, disapprovals, reports and promotions; Business Profile locations, reviews, performance, local posts and Q&A.

- **Policy Boundary:** Read-only or zero-write preview, limited to authorized scope.
- **Inputs:** operation; merchant_account_id, account_name, location_name, report_preset or preview payload.
- **Outputs:** Commerce/local diagnostics or preview approval hash.
- **Workflow Role:** Audit product disapprovals and local presence.
- **How-to guide:** Audit Google Merchant and Business Profile (`help-google-commerce-local`)

## manage_google_commerce

Apply previewed Merchant product/promotion updates or Business Profile review replies, posts and opening hours changes.

- **Policy Boundary:** User-authorized connection and exact approval_sha256 required for changes.
- **Inputs:** operation, approval_sha256 and operation-specific product, promotion, review, post or hours payload.
- **Outputs:** Provider change outcome.
- **Workflow Role:** Apply only the reviewed commerce or local-profile intent.
- **How-to guide:** Audit Google Merchant and Business Profile (`help-google-commerce-local`)
