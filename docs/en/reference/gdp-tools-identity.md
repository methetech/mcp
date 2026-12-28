# GDP Tools: ACCOUNT & FEEDBACK (2 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-identity.md)  
> **MCP `doc_id`:** `gdp-tools-identity` · **Collection:** `reference` · **Updated:** 2026-12-26

2 GDP tools in ACCOUNT & FEEDBACK: get_profile, feedback.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **2 tools** in the **ACCOUNT & FEEDBACK** group of the GDP Tool Atlas.

## get_profile

Read the connected Me the Tech account profile.

- **Policy Boundary:** Authenticated read; identify the account, not permission to act.
- **Inputs:** No required inputs.
- **Outputs:** Connected account profile.
- **Workflow Role:** Check account identity before work.
- **How-to guide:** Diagnose GDP account identity, routing and authority (`help-mcp-connection-authority`)

## feedback

List recent feedback or submit user-confirmed bug, feature, UX or general feedback, even when Desktop is offline.

- **Policy Boundary:** Submit only after explicit user confirmation; exclude secrets, tokens and local paths.
- **Inputs:** action: list or submit; category, title and message for submission.
- **Outputs:** Feedback submission or list of recent submissions.
- **Workflow Role:** Report a concrete problem after user review.
- **How-to guide:** GDP data flow and what to share (`help-data-and-privacy`)
