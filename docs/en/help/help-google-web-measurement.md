# Audit web performance and measurement with Google

> **Canonical Live Page:** https://methe.tech/help/gdp/audit-google-web-measurement/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/google-web-olcum-ve-analiz/](../../tr/help/help-google-web-measurement.md)  
> **MCP `doc_id`:** `help-google-web-measurement` · **Collection:** `help` · **Updated:** 2026-12-28

Use PageSpeed, CrUX, Search Console, GA4 and Tag Manager reads, then preview specific sitemap or tag changes.

---

## Choose the account and properties

Discover `inspect_google_web` and `manage_google_web` in the account-effective catalog. Use `connection_status`; where needed, `manage_google_web` with `start_connect` starts incremental Google authorization for the appropriate capability packs. Grant only the required scopes. PageSpeed Insights and CrUX support public URL/origin measurements without Google OAuth; authenticated Search Console, GA4 and GTM require authorized resources. Confirm exact site, property, container and workspace IDs.

## Run a bounded measurement audit

Use `audit_url_full` for a composite URL audit, or `pagespeed_crux`, `gsc_query_analytics`, `gsc_inspect_url`, `gsc_list_sitemaps`, `ga4_run_report`, `ga4_realtime`, `gtm_inspect` and `audit_gtm_health` for focused work. Compare periods, device strategy and URL versus origin explicitly. Laboratory PageSpeed results and field CrUX data have different meaning; absent field data is not a zero score. Reports may be partial due to property access, quotas or missing data.

## Preview changes, apply only the approved scope

`preview_web_change` creates a zero-write SHA-256-bound plan for sitemap submission, GTM workspace changes or GTM version publication. Review the payload, exact target and requested external effect. Only then use `apply_gsc_submit_sitemap`, `apply_gtm_workspace_change` or `apply_gtm_publish_version` with the matching `approval_sha256` and an idempotency key for deduplication. GTM live version publication also requires `confirm_live_js_publish=true`; do not set it without explicit intent. Read fresh sitemap, workspace or version state to verify. Publishing tags can affect measurement and user privacy; preview or a successful API reply is not proof that real events are firing.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
