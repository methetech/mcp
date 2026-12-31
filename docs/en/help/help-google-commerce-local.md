# Audit Google Merchant and Business Profile

> **Canonical Live Page:** https://methe.tech/help/gdp/audit-google-merchant-and-business-profile/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/google-merchant-ve-isletme-profili-denetimi/](../../tr/help/help-google-commerce-local.md)  
> **MCP `doc_id`:** `help-google-commerce-local` · **Collection:** `help` · **Updated:** 2026-12-28

Inspect product issues, commerce reports, locations and reviews; preview approved listings and public profile changes.

---

## Authorize the appropriate Google resources

Discover `inspect_google_commerce` and `manage_google_commerce`. Connection and incremental capability-pack authorization use the Google Web connection flow. Confirm exact Merchant account and Business Profile account/location, and whether each read or write scope was granted. The published tool contract does not prove your business has been approved by Google.

## Audit products and local presence

`audit_merchant_disapprovals` combines relevant product issues; use `merchant_list_products`, `merchant_query_reports` (bounded report presets) and `merchant_list_promotions` for focused evidence. `audit_local_presence`, `gbp_list_locations`, `gbp_list_reviews`, `gbp_performance` and `gbp_list_qanda_posts` inspect local presence. Respect customer privacy, API access and pagination; a partial list is not a complete business inventory.

## Review public changes before applying

`preview_commerce_change` prepares a zero-write hash for product upsert, promotion, review reply, post upsert or opening hours changes. Check exactly what becomes customer-visible, the account/location or product, dates, prices and factual wording. Use the corresponding `apply_*` operation of `manage_google_commerce` with the exact matching `approval_sha256` and an idempotency key for deduplication only after authorization. Verify via fresh reads and provider status; acceptance is not proof of product approval or public display. If the provider result is uncertain, reconcile before replay. For an end-to-end production architecture walkthrough across Google Search Console, GA4, GTM, Merchant Center, and Business Profile, see our [Google MCP field guide](https://methe.tech/blog/google-search-console-ga4-gtm-mcp-guide/).

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
