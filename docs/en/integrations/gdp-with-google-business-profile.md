# GDP with Business Profile

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google/business-profile  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google/business-profile](../../tr/integrations/gdp-with-google-business-profile.md)  
> **MCP `doc_id`:** `gdp-with-google-business-profile` · **Collection:** `integrations` · **Updated:** 2026-12-26

Inspect the right Google Business Profile location, check reviews and local performance, and review public replies or hours before updating them.

---

**Locations, reviews and local performance** — Inspect the right Google Business Profile location, check reviews and local performance, and review public replies or hours before updating them.

## Technical Connection Profile

- **Direction:** GDP → Google APIs
- **Channel:** `GDP MCP gateway`
- **Authentication:** Scoped Google connection
- **Authority:** Google permissions · preview and approval for changes
- **Key GDP Tools:** `inspect_google_commerce`, `manage_google_commerce`
- **Business Profile documentation:** https://developers.google.com/my-business (Follow the GDP setup below to try this workflow on your own resource.)

## How It Works

### 1. Choose the location

Confirm the Google account, listing and address before reviewing the profile.

### 2. Review customer feedback

List available reviews and check which have no owner reply.

### 3. Read local visibility

Review the available Search and Maps performance data for the chosen location and period.

### 4. Preview a public update

Review the exact location and text or hours before applying a reply, post or schedule change.

## Step-by-Step Setup

### 1. 1. Connect your Google account

Authorize the relevant Google permissions through the GDP connection flow using the account that can access the resource.

### 2. 2. Identify the resource

Select an authorized Business Profile account and confirm the location ID before reading or editing it.

### 3. 3. Run the first inspection

List accessible locations and run a read-only inspection of reviews and performance for the exact location.

## Example Starter Prompts

- **Audit a location:** "Audit local presence for Business Profile location [ID]. List unreplied reviews and available performance metrics for the last 30 days. Make no changes."
- **Preview an owner reply:** "Prepare a preview for this reply to review [exact review] at [location]: [reply]. Show the exact target and text. Wait for approval before posting."

## Cross-Tool Handoff Recipes

### Check the location’s website in Search
- **Flow:** Business Profile → Same URL → URL inspection
- Inspect the landing page in Search Console if the profile links to a location page on your site.

### Review website activity for the location
- **Flow:** Location page → Same URL → GA4 report
- Inspect the matching page path in GA4 where the site is configured to measure it.

## Local Security & Authority Boundaries

- Google permissions determine which accounts and resources GDP can read.
- Replies, posts and opening hours can be public. Confirm the specific location and the exact preview before applying a change.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Google.

## Frequently Asked Questions

Location access, reviews and public updates.

### Why is a location missing?

Check the authorized Google account, the listing’s access permissions and whether Business Profile API access is available to the connection.

### Can I find reviews that need a reply?

Yes. Read the reviews for the selected location and request the unreplied-only filter.

### Will a reply preview publish the text?

The preview shows the target review and reply text. Publishing requires applying the matching approved request.

### Can I update opening hours?

Yes, with the required permissions. Preview the exact location and new hours, then check the displayed result after applying the update.

### How do I compare local performance?

Choose the same location, date range and metrics for each comparison. Review the coverage returned by Google.
