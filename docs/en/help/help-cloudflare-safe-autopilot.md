# Configure Safe Cloud Autopilot, persistent tokens and bundled approvals

> **Canonical Live Page:** https://methe.tech/help/gdp/cloudflare-safe-autopilot-and-approvals/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/cloudflare-guvenli-otopilot-ve-onaylar/](../../tr/help/help-cloudflare-safe-autopilot.md)  
> **MCP `doc_id`:** `help-cloudflare-safe-autopilot` · **Collection:** `help` · **Updated:** 2026-12-30

Reduce repetitive Cloudflare browser approvals safely using timed Safe Cloud Autopilot leases, 24h-7d preview TTLs, persistent local API tokens and bundled 127.0.0.1 review screens.

---

## Choose a Safe Cloud Autopilot mode and timed lease

Cloudflare changes can run through **Safe Cloud Autopilot** when you want bounded zero-click execution for routine reversible operations without disabling local safety rails. Configure `provider_broker.cloudflare_autopilot_mode` in GDP Desktop or GDP Web **Settings → Automation** (or via `gdp cloud autopilot status|set|lease|revoke`):

- **`Strict (Manual Review)`** *(default)*: Every mutating cloud preview requires explicit local approval before apply.
- **`Safe Prod Auto (Reversible + Snapshots)`**: Auto-executes reversible DNS subdomain upserts, cache purges, zone/cache settings, WAF and redirect rules, Pages deployments, and non-secret environment updates after capturing a pre-change rollback snapshot.
- **`Full Cloud HMB (Requires Lease + HMB)`**: Covers all reversible Cloudflare mutations when both **Hold My Beer** and an active timed lease are turned on.

Timed leases (`1h`, `8h`, `24h` recommended, or `7d`) automatically revert to `Strict` on expiry, and the rolling circuit breaker (`provider_broker.autopilot_max_changes_per_10m`, default `30`, range `1`–`200`) stops runaway change loops automatically.

## Persist local tokens and extend preview approval lifetimes

Short-lived OAuth access tokens and tight approval windows interrupt multi-step production deployments. Two local controls remove that friction without exposing credentials to MCP or AI models:

- **Persistent scoped API token (`gdp cloud token-connect`)**: Enroll a least-privilege Cloudflare API token directly inside the local `127.0.0.1` setup screen. GDP seals it with Windows DPAPI, macOS Keychain, or Linux Secret Service so long autonomous sessions keep working even when OAuth providers do not issue refresh tokens. OAuth browser grants (`start_cloudflare_connection`) also hold a 30-minute authorization window and can be renewed via `change_cloud(operation="reconnect_provider")`.
- **Configurable preview TTL (`preview_ttl_seconds`)**: Pending Cloudflare and Google Cloud previews default to **24 hours** (`86400` seconds, configurable per preview or via `provider_broker.preview_default_ttl_seconds` from `300` seconds up to `604800` / 7 days).

## Review bundled approvals and non-overridable boundaries

When dependent Cloudflare and Google Cloud changes are queued together (such as a D1 migration, Pages binding update, and GCP Secret Manager update), open the local `127.0.0.1` review screen or run `gdp cloud review` / `gdp cloud approve --all-pending` to audit and approve pending previews as one auditable bundle instead of opening separate browser tabs.

Even with **Hold My Beer** and an active **Safe Cloud Autopilot** lease, high-risk operations never auto-execute: secret mutations, apex (`@`) / `MX` / `NS` DNS changes, destructive database/project/zone deletions, IAM privilege grants, and any request while **Emergency Pause** is active always remain fail-closed to explicit local human approval.

> **Surface:** `cloud` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
