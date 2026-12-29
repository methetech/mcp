# GDP with PageSpeed Insights

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google/pagespeed-insights  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google/pagespeed-insights](../../tr/integrations/gdp-with-google-pagespeed-insights.md)  
> **MCP `doc_id`:** `gdp-with-google-pagespeed-insights` · **Collection:** `integrations` · **Updated:** 2026-12-30

Measure a public URL with Lighthouse and see available real-user data from CrUX. Check the scope and device before deciding what to fix.

---

**Lighthouse and CrUX** — Measure a public URL with Lighthouse and see available real-user data from CrUX. Check the scope and device before deciding what to fix.

## Technical Connection Profile

- **Direction:** GDP → Google APIs
- **Channel:** `GDP MCP gateway`
- **Authentication:** Public URL · no Google OAuth
- **Authority:** Read-only inspection
- **Key GDP Tools:** `inspect_google_web`
- **PageSpeed Insights documentation:** https://developers.google.com/speed/docs/insights/v5/about (Follow the GDP setup below to try this workflow on your own resource.)

## How It Works

### 1. Run a lab measurement

Read the Lighthouse measurement for the selected device and use the diagnostics to identify a specific change.

### 2. Read field data

Check available CrUX LCP, INP and CLS and the scope reported with those metrics.

### 3. Look at the trend

Request available CrUX history and compare measurements with the same device and scope.

### 4. Measure after deployment

Rerun the same lab configuration against the serving URL and track field data over time where available.

## Step-by-Step Setup

### 1. 1. Start with a public URL

Open GDP in a connected MCP client. PageSpeed and public CrUX reads can run without connecting a Google account.

### 2. 2. Identify the resource

Provide the full URL and select mobile or desktop. For a comparison, keep the device and URL consistent.

### 3. 3. Run the first inspection

Run PageSpeed and CrUX. Check whether field data is available for the exact URL or the whole origin.

## Example Starter Prompts

- **Measure mobile performance:** "Run PageSpeed and CrUX for [URL] on mobile. Report Lighthouse and CrUX separately, including the field data scope and missing metrics."
- **Compare with desktop:** "Measure the same [URL] on mobile and desktop. Compare the lab results and show any available CrUX trends by device and scope."

## Cross-Tool Handoff Recipes

### Check if the URL is indexed
- **Flow:** Performance → Same URL → Indexing
- Open the same URL in Search Console to inspect the indexing and canonical verdict.

### Verify performance after a Pages release
- **Flow:** Pages deployment → Same URL → PageSpeed
- Identify the active Pages deployment before comparing measurements on its public URL.

## Local Security & Authority Boundaries

- Public performance reads do not require a connected Google property. CrUX coverage depends on available field data.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Google.

## Frequently Asked Questions

Lab results, real-user data and scope.

### Do I need to connect a Google account?

A public URL is enough for the PageSpeed and CrUX workflow. Private Search Console or GA4 enrichment uses an authorized connection.

### Why are Lighthouse and CrUX different?

Lighthouse runs a lab measurement. CrUX aggregates available real-user observations over time.

### Why is there no field data for my URL?

Check the scope and coverage in the result. CrUX may have data for the overall origin or no eligible field data for the requested scope.

### Can I compare mobile and desktop?

Run each strategy against the same URL and keep the device and field-data scope visible in the comparison.

### How do I check a performance fix?

Measure the published URL again with matching lab settings and track field results as they become available.
