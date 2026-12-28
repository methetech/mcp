# GDP with Google Analytics

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google/analytics  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google/analytics](../../tr/integrations/gdp-with-google-analytics.md)  
> **MCP `doc_id`:** `gdp-with-google-analytics` · **Collection:** `integrations` · **Updated:** 2026-12-26

Read GA4 reports for a selected property and period, then use realtime data to check recent activity during a release or tracking review.

---

**GA4 reports and realtime** — Read GA4 reports for a selected property and period, then use realtime data to check recent activity during a release or tracking review.

## Technical Connection Profile

- **Direction:** GDP → Google APIs
- **Channel:** `GDP MCP gateway`
- **Authentication:** Scoped Google connection
- **Authority:** Read-only inspection
- **Key GDP Tools:** `inspect_google_web`
- **Google Analytics documentation:** https://developers.google.com/analytics/devguides/reporting/data/v1 (Follow the GDP setup below to try this workflow on your own resource.)

## How It Works

### 1. Identify the GA4 property

Confirm the property ID before comparing traffic from different environments.

### 2. Read a focused report

Compare sessions and active users for the date range and page path you chose.

### 3. Read realtime activity

Use a realtime report to check whether recent activity is reaching the selected property.

### 4. Interpret the limits

Review the date range, grouping, row limits and any sampling signals reported with the data.

## Step-by-Step Setup

### 1. 1. Connect your Google account

Authorize the relevant Google permissions through the GDP connection flow using the account that can access the resource.

### 2. 2. Identify the resource

List GA4 properties and select the property ID that measures the site or app you are testing.

### 3. 3. Run the first inspection

Run a short report for one page path. Choose the dates, grouping and the metrics you need.

## Example Starter Prompts

- **Inspect one page:** "For GA4 property [ID], report sessions and active users for [page path] over the last 28 days. Show the filters and any sampling indicators."
- **Check recent activity:** "Read realtime activity for GA4 property [ID]. Report the available totals and grouping for the current observation."

## Cross-Tool Handoff Recipes

### Check the tags that collect data
- **Flow:** GA4 finding → Inspect → GTM workspace
- Inspect the intended GTM container and workspace when measurements are missing or duplicated.

### Compare organic visibility
- **Flow:** GA4 report → Same period → Search Console
- Check Search Console impressions and clicks for the same period. Treat the two reports as separate measurements.

## Local Security & Authority Boundaries

- Google permissions determine which accounts and resources GDP can read.
- The GDP Analytics workflow reads GA4. Tracking changes belong to the relevant site or Tag Manager workspace.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Google.

## Frequently Asked Questions

GA4 properties, report scope and realtime.

### Which identifier do I give GDP?

Give GDP the GA4 property ID for the site or app whose reports you want to read.

### Can I read one page only?

Yes. Use the page-path filter and confirm whether it targets an exact path or a group of paths.

### When should I use realtime?

Use it to observe recent activity in the selected property, for example during a controlled tracking check.

### How do I compare two reports?

Align the property, dates, page filters and metric definitions. Check the returned row cap and any reported sampling information.

### Can I change my tracking from this workflow?

The Analytics workflow reads reports. For tag changes, use the authorized Tag Manager workspace or the relevant site configuration.
