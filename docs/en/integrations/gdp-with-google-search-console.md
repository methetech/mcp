# GDP with Search Console

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google/search-console  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google/search-console](../../tr/integrations/gdp-with-google-search-console.md)  
> **MCP `doc_id`:** `gdp-with-google-search-console` · **Collection:** `integrations` · **Updated:** 2026-12-30

Find what Google reports about a URL, inspect the selected canonical, and compare clicks, impressions and search queries for your property.

---

**Indexing, search performance and sitemaps** — Find what Google reports about a URL, inspect the selected canonical, and compare clicks, impressions and search queries for your property.

## Technical Connection Profile

- **Direction:** GDP → Google APIs
- **Channel:** `GDP MCP gateway`
- **Authentication:** Scoped Google connection
- **Authority:** Google permissions · preview and approval for changes
- **Key GDP Tools:** `inspect_google_web`, `manage_google_web`
- **Search Console documentation:** https://developers.google.com/search/docs/monitor-debug/search-console-start (Follow the GDP setup below to try this workflow on your own resource.)

## How It Works

### 1. Inspect one URL

Read the indexed status, reported canonical and available rich result diagnostics.

### 2. Compare search data

Choose a date range and compare clicks, impressions, click-through rate and position by query or URL.

### 3. Find competing URLs

Look for multiple URLs appearing for the same query, then inspect them individually before changing the site.

### 4. Review the sitemap

List submitted sitemaps and preview a sitemap submission for the exact property when needed.

## Step-by-Step Setup

### 1. 1. Connect your Google account

Authorize the relevant Google permissions through the GDP connection flow using the account that can access the resource.

### 2. 2. Identify the resource

List available Search Console properties and choose the property that covers the exact URL.

### 3. 3. Run the first inspection

Run URL Inspection and read its indexing and canonical verdict before checking site-wide metrics.

## Example Starter Prompts

- **Investigate a URL:** "Inspect [URL] in Search Console property [property]. Show the indexing verdict and canonical URL Google reports. Make no changes."
- **Compare queries:** "For [property], report the last 28 days of queries and pages. Flag queries where multiple URLs appear and show the clicks and impressions per URL."

## Cross-Tool Handoff Recipes

### Check performance for the same URL
- **Flow:** Indexing → Same URL → Performance
- Measure the exact page in Lighthouse and compare it with CrUX data when available.

### See what happens after the click
- **Flow:** Search clicks → Same URL → GA4 report
- Read the corresponding GA4 page report for the same period using the correct property.

## Local Security & Authority Boundaries

- Google permissions determine which accounts and resources GDP can read.
- Sitemap submissions use a separate preview and approval. Google reports indexing status on its own schedule.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Google.

## Frequently Asked Questions

Search properties, URL inspection and sitemaps.

### Why is my property missing?

Check which Google account GDP is connected to and confirm that it can see the property in Search Console.

### Which URL should I inspect?

Use the exact URL you want diagnosed and the Search Console property that covers it.

### Can I see the canonical URL chosen by Google?

Read the URL Inspection result for Google’s reported canonical when it is available.

### Why does a report only include some rows?

Check the filters, dimensions and requested row limit. Use narrower date or page criteria for a focused follow-up.

### Can I submit a sitemap through GDP?

Yes. Preview the exact sitemap URL and target property, then apply the approved request and recheck the sitemap list.
