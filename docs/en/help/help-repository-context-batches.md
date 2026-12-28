# Collect repository context and execute read-only batches

> **Canonical Live Page:** https://methe.tech/help/gdp/collect-bounded-repository-context/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/sinirli-depo-baglami-toplama/](../../tr/help/help-repository-context-batches.md)  
> **MCP `doc_id`:** `help-repository-context-batches` · **Collection:** `help` · **Updated:** 2026-12-28

Use a task snapshot, targeted source reads and Scout-checked bounded dataflow instead of repeated broad scans.

---

## Start from the smallest task snapshot

Bind the intended `repo_id` from `list_repos`. Prefer `inspect_task_context` for a bounded task snapshot: repository summary, deterministic file pack, selected file contents and optional check/queue summaries. Use `suggest_file_pack` as a planning fallback when the compound tool is unavailable; do not call both just to duplicate the pack. If only metadata is needed, use `repo_summary`.

## Select bounded source reads

Use `git_status` and scoped `git_diff` to understand current changes; `list_files` for path discovery; `read_file` or `read_files` for known sources; `search_repo` for bounded literal or regex matches; `read_folder` or `read_context` when a directory/feature-area pack is justified. Respect per-file, depth, byte and time limits. Inspect skipped-file reasons, partial results and fingerprints when returned. Missing context is not proof the source is absent.

## Scout and execute read-only batches

`scout_read_batch` checks one to eight independently exposed read-only calls for route/capability eligibility and returns a catalog digest; it does not execute any step. `execute_plan` is the separate bounded execution surface. Independent reads use read_only_v0; Account Mode can support read_only_dataflow_v1 bindings and typed inner joins, while snapshot routes may be independent-only. Retain join keys and required fields; aggregates count retained rows, and missing values are not zeros.

Use projections and a bounded promoted-output budget instead of loading entire repositories. Check each step, all_ok, requested_output_complete and partial-source flags. A ready Scout plan does not authorize writes or prove any read ran.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
