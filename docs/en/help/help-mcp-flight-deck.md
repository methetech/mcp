# Check an MCP call before running it

> **Canonical Live Page:** https://methe.tech/help/gdp/preflight-mcp-calls-with-flight-deck/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/flight-deck-ile-mcp-cagrilarini-preflight-etmek/](../../tr/help/help-mcp-flight-deck.md)  
> **MCP `doc_id`:** `help-mcp-flight-deck` · **Collection:** `help` · **Updated:** 2026-12-07

compile_invocation_plan is a static dry run of up to 12 calls; execute_plan separately runs one to eight eligible read-only tools.

---

## Discover effective capability

Read the current client tool list. When available, inspect_server reports the effective catalog and search_tools helps locate an exposed tool. Catalog membership can differ by connection and account.

## Validate and preview a plan

validate_tool_call checks the proposed arguments against the caller-effective schema, catalog precondition and static policy. preview_tool_call adds a deterministic description of predicted effects. Neither tool invokes the target, writes a queue or obtains consent.

## Static admissibility boundary

compile_invocation_plan reviews up to 12 proposed calls and returns validation results, previews, blockers and stop conditions. It is a dry run: it does not invoke the calls, queue work or authorize execution.

## Execute and read postconditions

execute_plan is a separate operation. It can run one to eight independently exposed read-only tools in a bounded batch. Account Mode can support same-repository bindings and joins; Gateway snapshot mode supports independent reads without binding or joins.

After execution, inspect each step, all_ok, requested_output_complete and any partial-source flags. A successful plan preview is not execution evidence, and a completed batch is not proof that every requested field was returned.

> **Surface:** `cross-surface` · **Category:** `reference` · **Source Reviewed:** 2026-12-07
