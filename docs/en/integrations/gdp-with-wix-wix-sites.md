# GDP with Wix Sites

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/wix/wix-sites  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/wix/wix-sites](../../tr/integrations/gdp-with-wix-wix-sites.md)  
> **MCP `doc_id`:** `gdp-with-wix-wix-sites` · **Collection:** `integrations` · **Updated:** 2026-12-30

Inspect pages, CMS collections and store resources across authorized Wix sites. Review the exact content, media or publishing change before applying it.

---

**Hosted site management** — Inspect pages, CMS collections and store resources across authorized Wix sites. Review the exact content, media or publishing change before applying it.

## Technical Connection Profile

- **Direction:** GDP Gateway → Wix
- **Channel:** `Hosted OAuth`
- **Authentication:** Wix authorization in your browser
- **Authority:** Selected site, account permissions and exact change approval
- **Key GDP Tools:** `inspect_wix`, `manage_wix`

## How It Works

### 1. Find the right site

List the sites available to your Wix account and confirm the intended site ID.

### 2. Review the site

Inspect pages, CMS collections, products and orders in a bounded site overview.

### 3. Preview content and media

Preview supported updates to selected resources or a Media Manager import.

### 4. Apply and verify

Review the matching approval before applying the change. For publishing, confirm the external effect and check the served page.

## Step-by-Step Setup

### 1. Connect Wix

Start the hosted connection and authorize the intended Wix account in your browser.

```text
manage_wix(operation="start_connect")
```

### 2. Select the site

Check connection status and list your authorized sites. Use the exact site ID in subsequent requests.

```text
inspect_wix(operation="list_sites")
```

### 3. Start with a site audit

Review a bounded snapshot. When you need a change, preview that operation and approve the exact result before applying it.

```text
inspect_wix(operation="audit_site_overview", site_id="<site-id>")
```

## Example Starter Prompts

- **Check my Wix connection:** "Check Wix connection status and list the sites available to my connection. Tell me their names and site IDs."
- **Audit a site before changing it:** "Use inspect_wix to audit the selected site with up to five items per collection. Summarize pages, products, orders and CMS coverage. Read only."

## Cross-Tool Handoff Recipes

### Compare Wix pages with search data
- **Flow:** Wix pages → Match URLs → Search Console data
- Compare Wix page URLs with search data if you have authorized the matching Search Console property.

### Check published page performance
- **Flow:** Live Wix URL → PageSpeed audit → Review opportunities
- After checking the live Wix URL, run PageSpeed Insights on that public page.

## Local Security & Authority Boundaries

- Wix OAuth authorizes the selected account. Applying a preview requires the matching approval hash. Publishing also requires explicit confirmation.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Wix.

## Frequently Asked Questions

Inspecting and changing authorized Wix sites.

### What can a site audit read?

The bounded overview reads selected pages, products, orders and CMS collections for the authorized site.

### Does a preview publish my site?

A preview leaves the site unchanged. Publishing requires the matching approval hash and explicit publishing confirmation.

### How many records does a site audit return?

You can request a sample of 1 to 25 items per inspected resource group. The overview is a starting point. Use a targeted resource read when you need details about a particular collection, product or order.

### Can GDP rewrite my page layout in Wix Editor?

This connection supports updates to specific fields such as store products, CMS items and SEO settings. Use Wix Editor or Wix Studio for visual layout changes.

### Can I change the status of a Wix order?

Orders are available for inspection. Handle fulfillment, refunds and other order changes in Wix’s order management tools.

### What if I change the text after approving a preview?

Create a new preview for the revised text or target. The approval hash is tied to the exact change you reviewed, so use the hash from the new preview when applying it.

### Does importing an image place it on a page?

The approved image import adds an asset to Wix Media Manager. Check it there, then use it in the intended page or content through the appropriate Wix workflow.

### How can I check that a publish reached visitors?

After the publish result is returned, open the public page URL and check the changed content. Use the public page when comparing what visitors see with what you approved.
