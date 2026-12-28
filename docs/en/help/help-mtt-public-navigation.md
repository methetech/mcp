# Find official Me the Tech information and updates

> **Canonical Live Page:** https://methe.tech/help/gdp/find-authoritative-public-information-and-updates/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/resmi-kamusal-bilgileri-ve-guncellemeleri-bulmak/](../../tr/help/help-mtt-public-navigation.md)  
> **MCP `doc_id`:** `help-mtt-public-navigation` · **Collection:** `help` · **Updated:** 2026-12-28

Find the correct public source, ask natural questions through public MCP, verify answer evidence and follow release notes without assuming notification delivery.

---

## Choose the correct public surface

- [Me the Tech](https://methe.tech/) describes the company, products, services, case studies, public sources and legal terms. Its [GDP product overview](https://methe.tech/products/git-diff-patcher/) leads to the dedicated [GDP reference](https://mcp.methe.tech/gdp).
- [Public MCP](https://mcp.methe.tech/) provides anonymous read-only knowledge; no account or OAuth is required for this endpoint. The [GDP MCP endpoint](https://mcp.methe.tech/gdp/mcp) is a different, authorized operations surface. Neither a published tool descriptor nor a public article proves your caller can invoke every operation.
- Check [Help](https://methe.tech/help/), [FAQ](https://methe.tech/faq/), [published sources](https://methe.tech/source/) and [GDP release notes](https://mcp.methe.tech/gdp/releases) for their respective scopes. Dated articles and cases are historical evidence, not current product availability.

## Ask a question and verify the returned evidence

The public MCP is a search-and-read interface to indexed sources, not a standalone chatbot or a live model. Connect a compatible AI client to `https://mcp.methe.tech/`. Ask in English or Turkish, or call `search_docs` with `locale: "en"` or `"tr"` and `include_top_docs: 2` to retrieve ranked source excerpts. For multiple independent questions, use `additional_queries` (up to four) and inspect each query’s results.

Use `read_docs` with the returned `doc_id`, `locale` and, when relevant, `section_id` to read the evidence. Cite the document URL and the date; a generated section ID is a retrieval pointer and may not be a website anchor. A ranked result is a candidate, not a fact or a confidence probability. If a source is missing, stale, truncated, or does not establish a claim, narrow the search, read another relevant source, or say that the public corpus does not verify it. Do not infer current production state, device permissions, measured case outcomes or third-party endorsement.

## Follow releases without assuming subscription

The [Follow page](https://mcp.methe.tech/follow) shows guest sign-up/sign-in controls or an existing signed-in account, based on the current session check. It links to account settings and release documentation; the page does not itself create a notification subscription, send a message or guarantee delivery. Check release notes and the official download page directly; verify your installed version separately.

## Choose the right action

Use [Contact](https://methe.tech/contact/) for a project inquiry or support routing, [Feedback](https://methe.tech/feedback/) for a bug or feature request, and the [academic pilot intake](https://methe.tech/products/academic-article-and-media-analysis-platform/apply/) for the academic analysis platform. Submitting an inquiry, feedback or pilot application is not a contract, completed fix or approved access. Sign-in, recovery, cart, checkout and account pages are operational routes rather than public datasets. Do not send credentials or unrelated personal records to public knowledge tools.

> **Surface:** `website` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
