# GDP with Merchant Center

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google/merchant-center  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google/merchant-center](../../tr/integrations/gdp-with-google-merchant-center.md)  
> **MCP `doc_id`:** `gdp-with-google-merchant-center` · **Collection:** `integrations` · **Updated:** 2026-12-26

Find why items were disapproved, compare eligible products or reports, and preview the exact catalog change before applying it.

---

**Products, item issues and promotions** — Find why items were disapproved, compare eligible products or reports, and preview the exact catalog change before applying it.

## Technical Connection Profile

- **Direction:** GDP → Google APIs
- **Channel:** `GDP MCP gateway`
- **Authentication:** Scoped Google connection
- **Authority:** Google permissions · preview and approval for changes
- **Key GDP Tools:** `inspect_google_commerce`, `manage_google_commerce`
- **Merchant Center documentation:** https://developers.google.com/merchant/api/overview (Follow the GDP setup below to try this workflow on your own resource.)

## How It Works

### 1. Inspect the catalog

List products for the account and check how much of the catalog was returned.

### 2. Read item issues

Review the issue reported for each affected item and check pricing benchmarks where available.

### 3. Preview the update

Choose the exact account, product and data source. Review a product or promotion change before approval.

### 4. Check product status again

Read the product and its diagnostics again after the change, checking whether Google still reports the original issue.

## Step-by-Step Setup

### 1. 1. Connect your Google account

Authorize the relevant Google permissions through the GDP connection flow using the account that can access the resource.

### 2. 2. Identify the resource

Choose the Merchant Center account ID. For updates, identify the exact product and its Merchant API data source.

### 3. 3. Run the first inspection

Audit item disapprovals first. Capture which products were inspected and the issue reported for each one.

## Example Starter Prompts

- **Audit disapproved items:** "Audit product disapprovals for Merchant account [ID]. Show which products were scanned, the issues Google reported and any limits on the result. Make no changes."
- **Preview a product update:** "Preview the requested update to [product] in Merchant account [ID] using [data source]. Show the target and fields, then stop for approval."

## Cross-Tool Handoff Recipes

### Inspect the product landing page
- **Flow:** Merchant item → Same URL → URL inspection
- Check the listed product URL in the appropriate Search Console property when troubleshooting a landing page issue.

### Review activity on the product page
- **Flow:** Merchant finding → Same URL → GA4 report
- Use the GA4 property and page report to investigate traffic after resolving listing issues.

## Local Security & Authority Boundaries

- Google permissions determine which accounts and resources GDP can read.
- A catalog update uses the matching approved preview. Check Google’s item status separately after applying it.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Google.

## Frequently Asked Questions

Merchant accounts, item disapprovals and catalog changes.

### Can I see why a product was disapproved?

Yes. Audit disapprovals for the Merchant account, then review the issue Google reports against the exact product.

### Does the audit inspect the whole catalog?

The result is bounded. Check how many products were scanned before drawing conclusions about the entire account.

### What data source do I use for a product update?

Use the exact Merchant API data source for the affected product and verify it in the change preview.

### Can I review a promotion?

List promotions visible to the account. Preview a supported promotion change with its exact target before applying it.

### How do I check that an item issue cleared?

Read the item and its current diagnostics again. Review the new status reported by Google for the original issue.
