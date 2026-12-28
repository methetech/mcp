# GDP repository tool reference

> **Canonical Live Page:** https://methe.tech/help/gdp/gdp-repository-tool-reference/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-repository-arac-referansi/](../../tr/help/help-repository-tool-reference.md)  
> **MCP `doc_id`:** `help-repository-tool-reference` · **Collection:** `help` · **Updated:** 2026-12-25

Tool availability depends on your connection, local GDP node capabilities, and selected workspace. Rely on the live tools discovered for your current session.

---

## Discover available tools and the target

Use your client's tool list or `search_tools` when exposed. For an account-linked Windows, macOS, or Linux node, call `list_gdp_nodes` and `list_repos`, then bind the exact intended device and workspace before requesting work.

## Start with the smallest useful read

Use focused read-only tools first: `git_status` for working-tree state (including read-only `git symbolic-ref` branch checks), `git_diff` for changes, `list_files` / `read_folder` (backed by `fs.list.v1`, which also reports bounded `empty_directories` alongside files), and `read_file` / `read_files` for exact content. Inspect incoming patches with `list_incoming_patches` and exact recorded outcomes with `inspect_operation` when exposed. Confirm the target before requesting broader context.

## Keep patch intake, verification, and local capabilities separate

`submit_patch` and `submit_suggested_checks` queue changes or verification commands under local policy; inspect actual outcomes separately in GDP Desktop **Inspect** or **[GDP Web](https://gdp.methe.tech)**.

Modern `gdp-capability/1` nodes can also expose optional local tools when advertised and enabled:
- **`local_model` (`local.inference.v1`):** the implemented adapter discovers installed Ollama models for policy-gated single-turn inference (`metadata_only`, `local_artifact`, `remote_response`); other engines are not verified adapters.
- **Current local app MCP tools:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`. Inspect first; session lifecycle, asset/save/build, and script execution each have separate policy-gated contracts. The legacy alias below is not advertised.
- **`local_app` (`local.app_bridge.v1`):** bridges zero-plugin local desktop applications (such as Blender) via safe executable discovery, PathFenced file staging, bounded headless/GUI execution, and `127.0.0.1`-only loopback RPC.
- **`feedback`:** lets users explicitly submit redacted bug reports or feature requests to the GDP team (never invoked silently without user intent).

## Check the selected workspace’s effective policy

On a connection that exposes them, `inspect_authority` reports authority and the `capability_to_mcp_tools` mapping, and `inspect_limits` reports effective limits. Check `live_policy_state` when present for the active profile, policy revision, and limits multiplier. Always call the MCP tool names discovered by your client.

The `gdp-capability/1` runtime advertises internal capabilities via a versioned manifest—including `fs.list.v1`, `fs.read.v1`, `fs.plan.v1`, `git.status.v1`, `git.publish.v1`, `local.inference.v1`, and `local.app_bridge.v1`. These internal IDs are capability descriptors rather than fixed MCP tool names; actual execution always depends on the selected workspace and effective local policy.

## Read a batch result or publication receipt

When `submit_suggested_checks` returns `aggregate_outcome`, read it alongside every per-command result: `FULL_SUCCESS` means every command passed, `PARTIAL_SUCCESS` means only part succeeded, and `POLICY_BLOCKED` / `EXECUTION_FAILED` identify policy and execution failures. A queued check can still be waiting for approval or completion.

Use `probe_git_publication_admission` to check publication readiness, `request_git_publication` for an explicit `commit`, `commit_push`, or authorized `bootstrap_remote`, and `inspect_git_publication` to read the recorded receipt. Use `execute_plan` only for supported read-only steps—never embed patches or publication writes inside read-only plans.

## Confirm routing for the exact device and workspace

On a hosted connection using `gdp-capability/1`, use `select_gdp_node` to choose the exact device and workspace. When the tool reports `routing_enforced` and Signed Execution Context support, the Gateway cryptographically binds routed work to that exact device and workspace.

Before sending a local request, verify the active selection with `get_selected_gdp_node`. Re-verify after switching devices, repositories, or client sessions. `compile_invocation_plan` runs a static dry run of up to 12 proposed calls without invoking tools; `execute_plan` runs one to eight independently exposed read-only calls in a bounded batch. Always check `all_ok`, `requested_output_complete`, and partial-source flags before trusting a batch output—static validation never replaces local approval or post-execution evidence.

> **Surface:** `cross-surface` · **Category:** `reference` · **Source Reviewed:** 2026-12-07
