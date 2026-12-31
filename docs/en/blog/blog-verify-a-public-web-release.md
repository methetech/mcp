# How to Verify a Public Web Release

> **Canonical Live Page:** https://methe.tech/blog/verify-a-public-web-release/  
> **Turkish Version:** [https://methe.tech/blogum/web-yayinini-dogrulama/](../../tr/blog/blog-verify-a-public-web-release.md)  
> **MCP `doc_id`:** `blog-verify-a-public-web-release` · **Collection:** `blog` · **Updated:** 2026-12-30

A 5-layer production readback protocol covering deployment provenance, edge cache headers, version-skew protection, SEO surface checks, and instant rollback receipts.

---

## Why "Green CI + Deployed" Still Breaks Production

Every engineering team eventually learns the same expensive lesson: a green Git commit, a passing local test suite, and a `200 OK` webhook from your hosting platform **do not prove that visitors received the new release**. Between your local build and a real browser sitting behind an edge CDN lie four silent failure classes that CI never sees:

- **Hostname propagation drift:** Your preview alias (`*.pages.dev`, `*.vercel.app`) serves the new build immediately while the apex custom domain still serves the previous edge worker or stale HTML cache.
- **Deployment version skew:** Visitors who opened a tab five minutes before the push click a route or lazy-loaded widget, request an old hashed chunk (`app.8a2f1c.js`), and receive an HTML `404` fallback with `Content-Type: text/html` instead of JavaScript.
- **Cache-key & header corruption:** An edge rule accidentally caches a personalized `/api/*` response, strips `Vary: Accept, Accept-Encoding` on a content-negotiated route, or serves stale HTML pointing at deleted asset hashes.
- **Silent surface regressions:** A broken canonical URL, dropped `hreflang` reciprocal link, unintended `noindex`, or missing sitemap entry passes every unit test while quietly draining search traffic for weeks.

Verification is not a feeling and it is not a dashboard badge. It is an **independent public readback** against the exact hostnames, headers, and browser states real visitors hit—the same evidence discipline we apply in [5 Checkpoints for AI Quality Control in 2026](https://methe.tech/blog/5-checkpoints-for-ai-quality-control-in-2026/).

## The 5-Layer Public Web Release Verification Protocol

Treat local verification and production verification as two distinct stages. A release stays **pending**—never "shipped"—until all five public layers agree on the live custom domain.

| Layer | What CI Checks Locally | What Live Public Readback Proves | Failure Signal |
| --- | --- | --- | --- |
| **1. Provenance Binding** | Git SHA & clean build exit code | Live custom hostname serves exact revision / deployment ID and visible DOM change | Custom domain lags behind preview URL or serves prior commit |
| **2. Edge Cache & Headers** | Static `_headers` syntax | Live `Cache-Control`, `CDN-Cache-Control`, `Vary`, `Content-Type`, CSP & `no-store` on private endpoints | Cached auth response, missing `Vary`, or HTML served as JS/CSS |
| **3. Version Skew & SW** | Fresh single-build asset bundle | Open pre-release tabs still fetch prior hashed chunks; active Service Worker updates cleanly | `ChunkLoadError`, blank hydration shell, or stuck SW cache |
| **4. SEO & Routing Surface** | Template unit tests | Self-canonical, reciprocal `hreflang`, `sitemap.xml`, `301` redirect targets, and unknown-slug `404` | Soft-404 returning `200`, broken locale peer, or query loss on redirect |
| **5. Synthetic & Rollback** | Isolated mock integration tests | Read-only live probe passes + immutable rollback target & expand/contract DB schema verified | Failed probe with no preserved evidence or destructive migration blocking rollback |

## Layer 1: Bind Source Revision, Deployment ID, and Live Hostname

Start every release record with three immutable facts recorded side by side:

1. **Approved Git commit SHA** (e.g. `15f3ab1`) from the exact tree built by production.
2. **Platform deployment ID** returned by Cloudflare Pages, Workers, or your container registry.
3. **Public readback observation** fetched directly from every affected custom hostname (`https://example.com`, `https://docs.example.com`, `https://feed.example.com`)—never from an internal preview URL alone.

Look for a concrete, unmistakable witness in the live response: a revision meta tag (`<meta name="presentation-revision" content="...">`), a build header, or—when publishing new content—the exact `<h1>` title and opening paragraph bytes. If a custom domain still serves the previous document while the deployment dashboard reports *Active*, keep the release status **pending** until the custom domain readback agrees.

If you intentionally held back a previous commit from production, double-check what the next push includes. Git-triggered builds compile the complete branch tree, so a later push can silently carry an unfinished earlier change into production unless incomplete work stays off the release branch or behind an explicit feature gate.

## Layer 2: Audit Edge Cache Headers Without Triggering a Purge Stampede

Most post-deploy outages are caching bugs in disguise. Inspect the actual HTTP response headers returned by the edge CDN across three distinct asset classes:

- **Content-hashed static assets (`/_astro/*.js`, `/*.css`, hashed images):** Must return long-lived immutability with the exact MIME type:
  ```http
  Cache-Control: public, max-age=31536000, immutable
  X-Content-Type-Options: nosniff
  ```
- **Public HTML documents:** Keep browser revalidation tight (`max-age=0`) while allowing bounded edge caching (`s-maxage=300, stale-while-revalidate=3600`) so deploys propagate within minutes without hammering the origin. If the same URL serves both HTML and `text/markdown` via content negotiation (see our [Agent-Ready Web Surfaces guide](https://methe.tech/help/gdp/audit-agent-ready-web-surfaces/)), verify `Vary: Accept, Accept-Encoding` is present so CDN edges never serve Markdown to browsers or HTML to agents.
- **Session, auth, and user-state APIs (`/api/auth/*`, `/api/user/*`, engagement endpoints):** Must explicitly assert `Cache-Control: no-store` and `CDN-Cache-Control: no-store`. Never assume a CDN skips caching just because a route starts with `/api/`.

**Avoid blanket "Purge Everything" clicks after deploys.** Under real traffic, nuking the entire global edge cache forces every POP to hit your origin simultaneously (a cache stampede). Content-hashed static filenames plus short `s-maxage` HTML TTLs roll forward smoothly without a global purge.

## Layer 3: Protect Visitors Crossing the Deployment Boundary (Version Skew & Service Workers)

Even a flawless new build breaks active users if you delete the previous generation of hashed JS/CSS chunks at the exact millisecond HTML flips. In 2026, production web verification must explicitly exercise **two boundary crossings**:

1. **The open-tab skew check:** Keep a browser tab open on the *pre-release* page while deploying. After the release goes live, trigger a lazy-loaded UI panel or client-side import in that old tab. Its previous hashed chunk must still return `HTTP 200` with `application/javascript` or `text/css`—either via multi-generation asset retention at the edge or sticky deployment-ID routing (`x-deployment-id` / version-pinned asset prefixes).
2. **The installed Service Worker check:** Open the newly deployed URL inside a browser profile that already has your site's Service Worker active. Confirm the worker fetches the updated document rather than serving a pinned old HTML shell referencing deleted asset hashes, and verify that reloading transitions cleanly to the new asset generation.

## Layer 4: Verify Bilingual SEO, Canonical Pairs, Redirects, and Negative 404 Controls

Search regressions rarely throw 500 errors—they silently return `200 OK` with broken metadata. After any editorial, routing, or template release, verify five concrete signals on the live URL:

- **Self-referencing canonical:** Every indexable page names its exact live URL (matching protocol, host, and trailing-slash convention) in `<link rel="canonical">`.
- **Reciprocal `hreflang` pairs:** For bilingual sites (e.g., EN `/blog/...` and TR `/blogum/...`), open *both* URLs and confirm each points to the other with matching language codes plus `x-default`.
- **Sitemap consistency:** Confirm `sitemap.xml` returns `200`, lists the new canonical URLs, and omits retired or `noindex` routes.
- **Negative 404 control:** Request a guaranteed-missing slug inside the same route family (e.g., `/blog/__nonexistent-release-probe__/`). It must return a real `HTTP 404`—never a `200 OK` SPA shell (soft-404).
- **Historical redirect preservation:** Follow at least one legacy `301` redirect and verify both the exact destination host/path and survival of allowed query parameters.

To inspect how Google's index, Analytics, Tag Manager, and PageSpeed actually see those live URLs right after deployment, see our [Google Search Console, GA4, GTM & Merchant Center via MCP field guide](https://methe.tech/blog/google-search-console-ga4-gtm-mcp-guide/).

## A Copy-Ready Public Readback Harness

You do not need a heavy SaaS suite to run deterministic post-deploy verification. A 35-line Node readback check catches 90% of real release defects in under five seconds:

```javascript
// verify-live-release.mjs — run immediately after custom-domain cutover
const checks = [
  { url: 'https://methe.tech/blog/verify-a-public-web-release/', expectStatus: 200, mustInclude: ['rel="canonical"', 'hreflang="tr"'] },
  { url: 'https://methe.tech/blogum/web-yayinini-dogrulama/', expectStatus: 200, mustInclude: ['rel="canonical"', 'hreflang="en"'] },
  { url: 'https://methe.tech/blog/__release-probe-404__/', expectStatus: 404, mustInclude: [] },
  { url: 'https://methe.tech/api/engagement/stats?type=blog&slug=verify-a-public-web-release', expectStatus: 200, expectHeader: ['cache-control', /no-store/i] },
];

for (const c of checks) {
  const res = await fetch(c.url, { redirect: 'manual', headers: { 'User-Agent': 'ReleaseVerifier/1.0' } });
  const body = await res.text();
  if (res.status !== c.expectStatus) throw new Error(`${c.url}: expected ${c.expectStatus}, got ${res.status}`);
  for (const needle of c.mustInclude ?? []) {
    if (!body.includes(needle)) throw new Error(`${c.url}: missing "${needle}"`);
  }
  if (c.expectHeader) {
    const val = res.headers.get(c.expectHeader[0]) || '';
    if (!c.expectHeader[1].test(val)) throw new Error(`${c.url}: header ${c.expectHeader[0]}="${val}" failed contract`);
  }
  console.log(`PASS ${res.status} ${c.url}`);
}
```

For sensitive flows around authentication, billing, or database writes, keep production verification strictly **read-only**. Exercise state-mutating paths in an isolated preview environment using synthetic accounts and test-mode payment providers.

## Layer 5: Make Every Check Actionable During Instant Rollback

Verification only pays off when a failure lets you roll back cleanly in seconds instead of debugging blind under pressure:

- **Capture evidence before mutating:** If a live probe fails, save the exact failing URL, HTTP status, response headers, deployment ID, and affected hostname *before* pushing a fix or rolling back. Overwriting the failure destroys root-cause evidence.
- **Keep rollbacks pointer-based, not rebuild-based:** Rely on immutable previous deployments that can be promoted immediately via pointer switch rather than running a slow 5-minute rebuild from an older Git commit.
- **Protect rollbacks with expand-and-contract migrations:** Never drop or rename a live database column in the same release that removes code reading it. Add nullable columns first, dual-read/write across one release, and contract only after the new build is verified stable—otherwise an instant rollback crashes against the mutated schema.
- **Re-verify after restoring:** After rolling back to the previous deployment ID, re-run the exact same public readback script on the restored document and verify both asset generations serve cleanly.

## Frequently Asked Questions

### Why isn't a green CI build enough to mark a web release verified?

CI runs against an isolated build container without your real DNS records, edge CDN cache rules, custom-domain bindings, active Service Workers, or pre-release visitor tabs. A release is only verified once an independent public readback on the live custom hostname matches the intended Git commit and deployment ID.

### What is deployment version skew and how do you test for it?

Deployment version skew occurs when a visitor's browser holds an older HTML/JS bundle from before a deploy while making lazy chunk fetches or API requests against the newly deployed origin. Test it by keeping a pre-release tab open across the deploy and triggering a lazy-loaded module or route to confirm previous hashed assets still return HTTP 200 with the right Content-Type.

### Should I purge the entire CDN cache after every web deployment?

No. Blanket global purges strip every cached asset across all edge locations simultaneously and can trigger an origin stampede under traffic. Use content-hashed filenames with `Cache-Control: public, max-age=31536000, immutable` for static assets and short `s-maxage` with `stale-while-revalidate` for HTML so deploys roll forward naturally.

### How do I safely verify authentication or payment pages in production?

Limit production release probes on auth, checkout, and booking paths to read-only checks (status codes, `Cache-Control: no-store`, CSP headers, and public HTML structure). Run write-path end-to-end tests in an isolated staging or preview environment with synthetic accounts and test-mode providers.

### How do database migrations affect instant web rollbacks?

If a deployment drops or renames a column that the previous application version still queries, a fast pointer-based frontend or edge rollback will immediately throw runtime errors. Follow the expand-and-contract pattern—add new schema fields first, verify the release in production, and drop legacy columns only in a later follow-up release.
