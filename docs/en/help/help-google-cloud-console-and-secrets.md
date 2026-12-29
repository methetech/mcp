# Manage Google Cloud Console projects, IAM, Apps Script and on-device secret rotation

> **Canonical Live Page:** https://methe.tech/help/gdp/google-cloud-console-and-secret-rotation/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/google-cloud-console-ve-sir-rotasyonu/](../../tr/help/help-google-cloud-console-and-secrets.md)  
> **MCP `doc_id`:** `help-google-cloud-console-and-secrets` · **Collection:** `help` · **Updated:** 2026-12-30

Discover local gcloud projects, inspect Billing, APIs, IAM, Cloud Run, Secret Manager metadata, OAuth brands and Apps Script, and rotate shared secrets on-device across GCP, Cloudflare and Apps Script.

---

## Discover local gcloud projects and inspect Console state

On an online GDP Node, `inspect_google_cloud` gives you read-only multi-project visibility without exposing local `gcloud` credentials to MCP or AI context:

- **`discover_local_gcp`**: Lists authenticated local `gcloud` accounts and accessible GCP projects so you can enroll multiple projects cleanly instead of being locked to a single connection.
- **Project & Console inspection**: Run `get_project_billing`, `list_enabled_services`, `get_project_iam_policy`, `list_service_accounts`, `list_cloud_run_services`, `list_secret_metadata` (returns secret names and version metadata only—never secret payloads), `inspect_oauth_brands`, and `inspect_apps_script_project`.

Linked billing metadata never proves Free Trial eligibility, remaining credits, or zero card spend; always confirm billing status independently before enabling paid services.

## Preview and apply IAM, API, project enrollment and Apps Script changes

Every mutation uses a two-phase preview (`inspect_google_cloud`) and apply (`manage_google_cloud`) flow bound to a fresh UUID v4 `request_id`, a 64-hex SHA-256 digest, and a configurable approval lifetime (`preview_ttl_seconds`, default `86400`s / 24 hours):

- **`preview_enroll_gcp_project` → `apply_enroll_gcp_project`**: Registers an additional local `gcloud` project as a scoped GDP connection.
- **`preview_enable_api_service` / `preview_disable_api_service`**: Enables or disables exact GCP APIs with receipt tracking.
- **`preview_update_project_iam_binding`**: Adds or removes an exact IAM role/member binding protected by an optimistic concurrency `etag` check.
- **`preview_create_secret_container` & `preview_apps_script_update_files`**: Creates Secret Manager containers or updates Google Apps Script files after local `127.0.0.1` review.

When Google requires a browser-only Console screen (such as OAuth branding verification or client creation where cloud browsers receive HTTP 403), call `manage_google_cloud(operation="open_console_deep_link")` to open the allowlisted Google Cloud Console page directly in your local desktop browser.

## Rotate shared secrets on-device without MCP exposure

When a shared secret must be synchronized across **GCP Secret Manager** (`gcp_secret_target`), **Cloudflare Pages** (`cloudflare_pages_target`), and **Google Apps Script** (`apps_script_target`), use `inspect_google_cloud(operation="preview_rotate_shared_secret")` and `manage_google_cloud(operation="apply_rotate_shared_secret")`. After local approval (including bundled Cloudflare + GCP review on one `127.0.0.1` screen), the GDP Node generates a fresh CSPRNG secret (or reads local operator input) on-device, writes it directly to each approved provider target, and returns only version IDs and verification digests—plaintext secret values never enter chat, MCP payloads, or model logs. Read `get_change_receipt` and fresh metadata afterward to confirm every target updated cleanly.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
