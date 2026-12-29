# GDP Tools: REPOSITORY READ & BATCH PLANS (14 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-read.md)  
> **MCP `doc_id`:** `gdp-tools-read` · **Collection:** `reference` · **Updated:** 2026-12-30

14 GDP tools in REPOSITORY READ & BATCH PLANS: list_repos, repo_summary, inspect_task_context, suggest_file_pack, list_files, read_file, read_files, read_folder, read_context, search_repo, git_status, git_diff, scout_read_batch, execute_plan.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **14 tools** in the **REPOSITORY READ & BATCH PLANS** group of the GDP Tool Atlas.

## list_repos

Lists repositories currently open in GDP Desktop tabs together with their stable repo_id identifiers.

- **Policy Boundary:** Read-only local tab inventory; never opens new tabs, scans unauthorized folders, or modifies repositories.
- **Inputs:** No required arguments.
- **Outputs:** Array of open repositories with stable repo_id, name, active flag, and display tab position.
- **Workflow Role:** Resolves the exact repo_id needed to target specific repositories across all subsequent calls.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## repo_summary

Returns a structural snapshot of the selected repository including active branch, HEAD commit, and working-tree state.

- **Policy Boundary:** Read-only Git metadata read inside the authorized repository boundary; establishes baseline state only.
- **Inputs:** Optional: repo_id (defaults to the active GDP Desktop tab).
- **Outputs:** Branch name, HEAD SHA, tracked/untracked working-tree summary, and repository metadata.
- **Workflow Role:** Establishes repository baseline state before branching, reading, or planning edits.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## inspect_task_context

Collects a bounded workspace snapshot for a coding goal: Git state, deterministic file pack contents, check/queue summaries, runtime_policy, and zero-write continuity_pulse and coordination_pulse metadata.

- **Policy Boundary:** Read-only compound snapshot capped to 1-12 files inside authorized repo boundaries; never executes commands or writes files.
- **Inputs:** Required: task_text. Optional: paths, max_paths (1-12), include_files, include_checks, include_queues, repo_id.
- **Outputs:** Repository state, selected file contents with SHA-256 fingerprints, recent check runs, queue counts, runtime_policy, continuity_pulse, and coordination_pulse.
- **Workflow Role:** Primary entry point to ground an AI client in real local code and check state in a single round trip.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## suggest_file_pack

Recommends a minimal, high-signal list of repository paths relevant to a task without transferring full file bytes.

- **Policy Boundary:** Read-only planning metadata; never opens external paths or modifies workspace state.
- **Inputs:** Optional: task_text, max_paths.
- **Outputs:** Ranked list of repository-relative file paths with relevance signals.
- **Workflow Role:** Lightweight fallback when you want candidate paths before selecting exact files for read_files.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## list_files

Lists repository-relative file paths filtered by subdirectory, glob pattern, recursion depth, and entry caps.

- **Policy Boundary:** Read-only listing bounded by ignore rules, entry ceilings, and scan timeouts inside the approved repository.
- **Inputs:** Optional: path, pattern, recursive, max_depth, max_entries, repo_id.
- **Outputs:** Sorted repository-relative paths and truncation indicator when bounds are reached.
- **Workflow Role:** Maps project directory layout and locates target modules or configuration files.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## read_file

Reads one repository-relative file with optional start/end line slicing and byte ceilings.

- **Policy Boundary:** Read-only access strictly inside authorized repository roots; blocks path traversal, symlinks outside scope, and mutations.
- **Inputs:** Required: path. Optional: start_line, end_line, max_bytes, repo_id.
- **Outputs:** File text slice, line bounds, byte size, and content SHA-256 fingerprint.
- **Workflow Role:** Inspects targeted sections of large source files before crafting exact diff hunks.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## read_files

Reads a known batch of multiple repository-relative files in a single bounded round trip.

- **Policy Boundary:** Read-only bulk read honoring GDP ignore lists and aggregate size caps; never modifies files.
- **Inputs:** Required: paths (string array). Optional: max_bytes, repo_id.
- **Outputs:** Per-file contents, SHA-256 fingerprints (reusable in submit_patch.base_file_fingerprints), and skip reasons.
- **Workflow Role:** Fetches coupled interfaces, callers, and tests together while capturing exact file hashes for safe patching.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## read_folder

Reads a bounded folder context bundle containing permitted files and subfolder layout.

- **Policy Boundary:** Read-only directory reader respecting ignore rules and aggregate byte caps; never mutates workspace files.
- **Inputs:** Required: path. Optional: recursive, max_depth, repo_id.
- **Outputs:** Directory tree, included file texts, and skipped-file reasons.
- **Workflow Role:** Quickly ingests a cohesive feature folder or component module in one step.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## read_context

Builds a bounded repository or feature-area context pack with tree structure, readable files, and skipped-file transparency.

- **Policy Boundary:** Read-only context bundler; enforces workspace boundary and byte limits without changing repository state.
- **Inputs:** Optional: path, tree_only, include_files, max_depth, repo_id.
- **Outputs:** Structured tree, selected file contents, and explicit skipped-file inventory.
- **Workflow Role:** Ideal for architectural onboarding into an unfamiliar subsystem before planning edits.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## search_repo

Searches authorized repository files for up to five literal or regular-expression queries with path and file-pattern filters.

- **Policy Boundary:** Read-only bounded scan with file-size, match-count, and timeout caps; never writes files.
- **Inputs:** Required: query. Optional: additional_queries (up to 4), regex, case_sensitive, path, file_pattern, max_results, repo_id.
- **Outputs:** Matching file paths, line numbers, code previews, and partial-scan flag if limits hit.
- **Workflow Role:** Traces symbol definitions, imports, and call sites across the entire codebase before refactoring.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## git_status

Reads the selected repository branch, HEAD commit, and staged, unstaged, and untracked working-tree entries.

- **Policy Boundary:** Read-only Git status check; never stages, unstages, commits, or modifies working-tree files.
- **Inputs:** Optional: repo_id.
- **Outputs:** Branch name, HEAD SHA, upstream tracking info, and categorized changed file lists.
- **Workflow Role:** Detects concurrent IDE edits or dirty working trees before preparing patches or Git publication.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## git_diff

Reads the unified Git diff or compact diffstat for unstaged or staged changes, optionally scoped to one path.

- **Policy Boundary:** Read-only diff inspection; never applies, resets, or alters repository changes.
- **Inputs:** Optional: path, staged (boolean), stat_only (boolean), repo_id.
- **Outputs:** Unified diff hunks or compact file-level insertion/deletion diffstat.
- **Workflow Role:** Reviews exact line-by-line local changes before running checks or requesting Git publication.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## scout_read_batch

Checks whether a proposed batch of 1 to 8 read-only tools is eligible for single-call execution via execute_plan.

- **Policy Boundary:** Read-only eligibility preflight; returns route recommendation and catalog digest without executing any step.
- **Inputs:** Required: steps (1-8 read-only tool specs). Optional: discovered_catalog_sha256.
- **Outputs:** Eligibility verdict, recommended execution route, required capabilities, and native_catalog_sha256.
- **Workflow Role:** Confirms read-batch compatibility before composing high-efficiency execute_plan calls.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)

## execute_plan

Runs 1 to 8 independently exposed read-only GDP tools (46 supported operations) in a bounded batch with field projection (project, project_items), aggregation, and Account Mode same-repository read_only_dataflow_v1 binding and inner joins.

- **Policy Boundary:** Closed allowlist of read-only tools only; write, shell, or hidden operations are structurally rejected.
- **Inputs:** Required: calls (1-8 typed read operations with sibling project/project_items/bind). Optional: promote_steps, join, mode, max_promoted_bytes, catalog_sha256, goal.
- **Outputs:** Unified bounded evidence object with per-step projected outputs, all_ok, requested_output_complete, and partial-source flags.
- **Workflow Role:** Cuts multi-step codebase discovery from 8 separate AI turns down to one fast, deterministic round trip.
- **How-to guide:** Collect repository context and execute read-only batches (`help-repository-context-batches`)
