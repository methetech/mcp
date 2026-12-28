# Inspect and manage authorized Wix sites

> **Canonical Live Page:** https://methe.tech/help/gdp/inspect-and-manage-wix-sites/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/wix-sitelerini-inceleme-ve-yonetme/](../../tr/help/help-wix-site-operations.md)  
> **MCP `doc_id`:** `help-wix-site-operations` · **Collection:** `help` · **Updated:** 2026-12-28

Connect Wix, audit scoped site resources and preview content, media and publication changes before applying.

---

## Connect Wix and audit the exact site

Discover `inspect_wix` and `manage_wix`. Read `connection_status`; if needed, use `manage_wix.start_connect` via the browser authorization flow. Use `list_sites` and `site_context` to establish the exact accessible site. `audit_site_overview` provides a bounded snapshot of products, orders, collections and pages. For targeted reads, use `read_site_resource` for typed collections such as CMS items, blog posts, contacts, bookings, SEO and redirects. Use `search_docs` for Wix developer documentation. Not all collections are writable; respect customer data and pagination.

## Preview the intended change

`preview_site_content_update`, `preview_media_upload` and `preview_site_lifecycle` calculate matching SHA-256 digests without modifying Wix. Review the exact resource, target site, fields and media input. `manage_wix` supports typed updates to product/CMS/blog/contact/SEO/redirect fields, image import to Media Manager and selected site lifecycle actions. Only submit the matching `apply_*` operation with its exact `approval_sha256` once the intended effect is authorized. Lifecycle apply additionally requires `confirm_external_publish=true`; treat this as a real external publication boundary, not a routine preview.

## Verify changes without duplicate submission

Read the returned effect and re-read the exact site resource or lifecycle state. A successful media import does not prove that a page uses the image; a lifecycle response does not prove that the intended page is publicly reachable. If the outcome is unclear, inspect before retrying. Use disconnect only when you intend to remove the authorized connection.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
