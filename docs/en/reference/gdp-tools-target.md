# GDP Tools: NODE, IDENTITY & POLICY (14 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-target.md)  
> **MCP `doc_id`:** `gdp-tools-target` · **Collection:** `reference` · **Updated:** 2026-12-26

14 GDP tools in NODE, IDENTITY & POLICY: list_gdp_nodes, select_gdp_node, get_selected_gdp_node, inspect_caller_identity, inspect_server, search_tools, inspect_tool, inspect_authority, inspect_limits, explain_policy_decision, explain_error, validate_tool_call, preview_tool_call, compile_invocation_plan.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **14 tools** in the **NODE, IDENTITY & POLICY** group of the GDP Tool Atlas.

## list_gdp_nodes

Lists up to 100 active GDP Desktop nodes owned by the signed-in account together with opaque workspace IDs and online status.

- **Policy Boundary:** Hosted control-plane read only; never exposes local filesystem paths, credentials, or raw device identifiers and cannot queue local work.
- **Inputs:** Optional: include_diagnostics (boolean) for node health detail.
- **Outputs:** Node list with node_id, display labels, online state, and opaque workspace IDs.
- **Workflow Role:** First step in multi-machine sessions to identify which GDP Desktop node is online.

## select_gdp_node

Binds the current MCP conversation to an exact account-owned GDP Desktop node and workspace, optionally issuing a signed execution context.

- **Policy Boundary:** Fails closed on revoked, suspended, offline, or foreign-account nodes; selecting a target never triggers mutations or expands permissions on its own.
- **Inputs:** Required: node_id. Optional: workspace_id, create_execution_context (boolean).
- **Outputs:** Active node and workspace binding, routing enforcement status, and optional signed execution_context token.
- **Workflow Role:** Locks target routing before reading repositories or submitting patches in multi-node setups.

## get_selected_gdp_node

Reads the currently bound GDP execution node and workspace stored for the active trusted MCP conversation.

- **Policy Boundary:** Read-only hosted lookup; conversation identity is derived strictly server-side and never trusted from model arguments.
- **Inputs:** No required arguments.
- **Outputs:** Current node_id, workspace_id, selection status, and routing enforcement state.
- **Workflow Role:** Verifies the exact machine and workspace targeted before executing sensitive reads or writes.

## inspect_caller_identity

Returns a privacy-bounded diagnostic summary of the authenticated MCP caller session and connection mode.

- **Policy Boundary:** Server-derived read-only diagnostic; raw OAuth tokens, account IDs, and device IDs are stripped and no workspace authority is granted.
- **Inputs:** No required arguments.
- **Outputs:** Authentication mode, caller scope classification, and non-secret session diagnostics.
- **Workflow Role:** Troubleshoots OAuth connection scope or client identity before escalating access errors.

## inspect_server

Reports GDP MCP server identity, protocol capabilities, connected Desktop status, active catalog digest, and non-secret runtime limits.

- **Policy Boundary:** Pure metadata read; never executes repository operations or changes workspace state.
- **Inputs:** No required arguments.
- **Outputs:** Server version, protocol capabilities, node connectivity status, catalog SHA-256, and runtime caps.
- **Workflow Role:** Establishes catalog hash and capability baseline at the start of automated tool plans.

## search_tools

Searches the tools actually exposed to the current caller by name, description, or parameter keywords.

- **Policy Boundary:** Read-only discovery filter over caller-visible tools only; cannot reveal hidden tools or modify permissions.
- **Inputs:** Required: query. Optional: max_results, min_score, precision_mode, related_queries, response_mode.
- **Outputs:** Ranked matching tool names, relevance scores, and compact capability summaries.
- **Workflow Role:** Helps AI clients find the exact specialized GDP tool instead of guessing tool names.

## inspect_tool

Returns the exact JSON input/output schema, behavioral annotations, and runtime availability of one exposed tool.

- **Policy Boundary:** Read-only schema inspection; never invokes the target tool or grants execution consent.
- **Inputs:** Required: name (exact tool name).
- **Outputs:** Declared JSON parameter schema, required keys, constraints, and availability metadata.
- **Workflow Role:** Inspects exact required fields before calling complex tools like execute_plan or manage_azure_vms.

## inspect_authority

Separates runtime installation, effective visibility, static policy, open-repository readiness, and user consent state for one specific tool.

- **Policy Boundary:** Diagnostic read only; clarifies why a tool is callable or blocked without invoking it or requesting elevation.
- **Inputs:** Required: name. Optional: repo_id.
- **Outputs:** Structured authority breakdown across visibility, policy rule, target repo readiness, and consent state.
- **Workflow Role:** Pinpoints the exact missing precondition when a tool is gated by local policy.

## inspect_limits

Reports non-secret server payload caps, scan bounds, rate limits, and optional execution-class limits for one tool.

- **Policy Boundary:** Read-only limit reporting; not an authorization to exceed payload, rate or execution limits.
- **Inputs:** Optional: name (tool name for per-tool limit breakdown).
- **Outputs:** Payload byte caps, concurrency limits, scan bounds, and execution-class constraints.
- **Workflow Role:** Sizes batch reads, image uploads, or patch payloads so requests stay within safe bounds.

## explain_policy_decision

Explains whether a specific tool request satisfies static visibility, node policy, and repository target preconditions.

- **Policy Boundary:** Advisory read-only check; does not validate full argument payloads, obtain approval, or guarantee execution.
- **Inputs:** Required: name. Optional: repo_id.
- **Outputs:** Allow/gate/deny verdict with exact policy reasons and target precondition checks.
- **Workflow Role:** Checks policy readiness before constructing large mutation payloads or orchestration steps.

## explain_error

Classifies a GDP or MCP error code or message into structured retry safety, reconciliation, and effect-uncertainty guidance.

- **Policy Boundary:** Pure stateless classification; never reads private logs, exposes hidden reasoning, or retries the failed call.
- **Inputs:** Optional: error (text), error_code (string), tool_name.
- **Outputs:** Error class, safe-to-retry flag, reconciliation steps, and recommended next read/check call.
- **Workflow Role:** Prevents blind retries after timeouts or ambiguous failures by prescribing safe reconciliation.

## validate_tool_call

Validates one proposed MCP tool call against its JSON schema, pinned catalog digest, static policy, and open repository target.

- **Policy Boundary:** Strict dry-run validator; never invokes the tool, queues work, reserves capacity, or grants consent.
- **Inputs:** Required: name. Optional: arguments (object), catalog_sha256.
- **Outputs:** Validation pass/fail status, schema violation details, and policy/target precondition findings.
- **Workflow Role:** Catches malformed arguments or target mismatches before calling mutation tools like submit_patch.

## preview_tool_call

Produces a deterministic static preview of expected scope and side effects for one proposed tool invocation.

- **Policy Boundary:** Side-effect-free simulation; writes nothing to queues or journals and never claims predicted effects actually happened.
- **Inputs:** Required: name. Optional: arguments (object), catalog_sha256.
- **Outputs:** Validation status, predicted effect class, impacted scope summary, and required approval gates.
- **Workflow Role:** Gives human reviewers and agents a clear impact preview before triggering high-risk actions.

## compile_invocation_plan

Dry-runs up to 12 proposed tool calls together, returning per-step validation, previews, blockers, and stop conditions.

- **Policy Boundary:** Read-only planning gate; never executes any step, queues work, or pre-authorizes downstream mutations.
- **Inputs:** Required: calls (array of 1-12 tool call specs). Optional: catalog_sha256, goal.
- **Outputs:** Compiled multi-step validation report, per-step previews, detected blockers, and stop rules.
- **Workflow Role:** Checks declared requirements and blockers before separately authorized execution; does not establish runtime success.
