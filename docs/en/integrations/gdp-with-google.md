# GDP with Google — AI, Cloud, Web & Commerce

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/google  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/google](../../tr/integrations/gdp-with-google.md)  
> **MCP `doc_id`:** `gdp-with-google` · **Collection:** `integrations` · **Updated:** 2026-12-30

Connect Gemini and Antigravity to GDP, inspect Google Cloud VMs and explore workflows for Search Console, Google Analytics, Merchant Center and other Google products.

---

Connect Gemini and Antigravity to your repositories. Use GDP to inspect Google Cloud resources, diagnose a site in Search Console and track issues in Merchant Center.

Gemini MCP / CLI and the GDP Antigravity plugin on GitHub

## Connection Modes

- Antigravity GitHub plugin
- Gemini MCP / CLI Workflows
- Multi-Agent Continuity

## Find the right Google tool for the job

### Work on a repository

Use Gemini to inspect the relevant files and Antigravity to implement and test changes in the approved repository.

### Check infrastructure or a website

Check VM state in Google Cloud, indexing in Search Console or page performance in PageSpeed Insights.

### Review products or locations

Find product disapprovals in Merchant Center or reviews awaiting a reply in Business Profile.

## Gemini ↔ Antigravity Bridge

Use Gemini to trace complex cross-file interactions across a large codebase, lock the plan in a GDP checkpoint, and drive execution in Antigravity — with every patch and check verified locally.

- **Gemini:** Wide-context synthesis & diagnostics (`gdp-with-gemini`)
- **GDP Desktop & Continuity:** `suggest_file_pack`, `checkpoint_context`, `external_agent`
- **Antigravity:** IDE/CLI execution & verification (`gdp-with-antigravity`)

## Product and tool pages

- **Google Cloud** (`gdp-with-google-cloud`): Discover multi-project Google Cloud connections, inspect Billing, enabled APIs, ETag-guarded IAM, Compute Engine VMs, Cloud Run, Secret Manager metadata, OAuth brands and Apps Script, and rotate shared secrets on-device without exposing secret values to MCP. — https://mcp.methe.tech/gdp/with/google/cloud
- **Search Console** (`gdp-with-google-search-console`): Find what Google reports about a URL, inspect the selected canonical, and compare clicks, impressions and search queries for your property. — https://mcp.methe.tech/gdp/with/google/search-console
- **Google Analytics** (`gdp-with-google-analytics`): Read GA4 reports for a selected property and period, then use realtime data to check recent activity during a release or tracking review. — https://mcp.methe.tech/gdp/with/google/analytics
- **PageSpeed Insights** (`gdp-with-google-pagespeed-insights`): Measure a public URL with Lighthouse and see available real-user data from CrUX. Check the scope and device before deciding what to fix. — https://mcp.methe.tech/gdp/with/google/pagespeed-insights
- **Tag Manager** (`gdp-with-google-tag-manager`): Inspect Tag Manager containers, workspaces, tags, triggers and variables. Review exactly what will change before publishing a container version. — https://mcp.methe.tech/gdp/with/google/tag-manager
- **Merchant Center** (`gdp-with-google-merchant-center`): Find why items were disapproved, compare eligible products or reports, and preview the exact catalog change before applying it. — https://mcp.methe.tech/gdp/with/google/merchant-center
- **Business Profile** (`gdp-with-google-business-profile`): Inspect the right Google Business Profile location, check reviews and local performance, and review public replies or hours before updating them. — https://mcp.methe.tech/gdp/with/google/business-profile
- **Gemini** (`gdp-with-gemini`): Pair Gemini and Gemini CLI with GDP file packs, proof checks, node routing, and seamless handoffs to Antigravity or Codex. — https://mcp.methe.tech/gdp/with/google/gemini
- **Antigravity** (`gdp-with-antigravity`): Install the GDP plugin from GitHub. Coordinate Antigravity IDE/CLI sessions, share task context, and verify work across authorized devices. — https://mcp.methe.tech/gdp/with/google/antigravity

> GDP is an independent product by Me the Tech and is not affiliated with or endorsed by Google. Google, Gemini, and Antigravity are trademarks of their respective owners.

## Frequently Asked Questions

Answers on using Gemini, Antigravity, Google Cloud, web measurement and commerce products with GDP.

### Which Google products can I use through GDP?

The Google guides cover Gemini, Antigravity, Google Cloud, Search Console, Google Analytics, PageSpeed Insights, Tag Manager, Merchant Center, and Business Profile. Resource access depends on the connection and permissions for that product.

### Can I use one URL to check search, analytics and performance together?

Yes. Use audit_url_full for PageSpeed and CrUX. Include a connected Search Console property and GA4 property ID to enrich the same review with available search and traffic data.

### Which connection should I use for Google Cloud?

Use an approved Google Cloud connection on an online GDP Node for the intended project. Search Console, Analytics and commerce use the relevant Google product authorization.

### How do Gemini and Antigravity fit together in a GDP workflow?

Gemini excels at wide-context repository analysis, tracing cross-file dependencies, and synthesizing logs. Antigravity excels at IDE and CLI execution with multi-step tool use. GDP connects both via structured file packs, shared checkpoints, and local verification.

### How do I connect Antigravity IDE or CLI to GDP?

Install the public GDP plugin with agy plugin install https://github.com/methetech/gdp-agy and sign in through browser OAuth (PKCE). Manual MCP configuration uses https://mcp.methe.tech/gdp/mcp. Hosted account continuity can work without an online device; local repository work requires an authorized online GDP Desktop or GDP Node and applicable local policy.

### Does GDP replace Antigravity’s native file and terminal tools?

No. In a verified local workspace, Antigravity continues using its fast native editor and terminal tools while GDP serves as the shared control plane for continuity checkpoints, Agora workspace coordination, proof verification, multi-node routing, and gated Git publication.

### Can GDP orchestrate local Antigravity or Gemini CLI sessions via external_agent?

Yes. GDP Desktop can describe and coordinate installed, qualified Antigravity and Gemini CLI runtimes under your local permission mode, with explicit session IDs, event cursors, and Emergency Pause.

### How does GDP help Gemini read large repositories cleanly?

Tools like suggest_file_pack, search_repo, and read_files assemble targeted, current repository context directly from your approved machine instead of relying on stale manual uploads.

### Can I start a project in Antigravity and hand off a slice to Codex or Claude Code?

Yes. Record your verified progress and exact file scope with checkpoint_context, check workspace coordination claims, and let Codex or Claude Code resume the exact same GDP Lane cleanly.

### Can Antigravity control a different Windows computer through GDP?

Yes. With multi-node routing (list_gdp_nodes, select_gdp_node, get_selected_gdp_node), Antigravity can target another authorized online GDP Desktop or GDP Node on your account, including Windows, macOS and Linux, without hardcoding private IPs or opening SSH ports. Available operations depend on the target capability and local policy.

### Does GDP resell Google AI or Gemini quotas?

No. Your Google, Gemini, and Antigravity plans remain completely separate from GDP with zero token markup.

### What protects uncommitted changes when multiple Antigravity agents run in parallel?

GDP’s workspace coordination, Agora chronicle, and Patch Doctor preimage checks make active scopes visible and prevent silent overwrites of concurrent local work.

### Can I connect from Antigravity on macOS or Linux?

Yes. Install the public plugin or connect through https://mcp.methe.tech/gdp/mcp. Authorized online targets include Windows GDP Desktop (Windows 10 build 19041+ or Windows 11), macOS GDP Node (Apple Silicon, macOS 13+) and Linux GDP Node (x86_64). macOS and Linux pair GDP Node and the gdp CLI with GDP Web for visual review. Verify runtime capability and local policy before executing work.
