# GDP Tools: PATCH INTAKE & TERMINAL CHECKS (13 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-execute.md)  
> **MCP `doc_id`:** `gdp-tools-execute` · **Collection:** `reference` · **Updated:** 2026-12-26

13 GDP tools in PATCH INTAKE & TERMINAL CHECKS: submit_patch, doctor_patch, submit_reviewer_reply, submit_suggested_checks, list_incoming_patches, list_suggested_checks, list_check_runs, read_check_run_output, await_gdp_cycle, inspect_operation, cancel_operation, list_activity_feed, inspect_restart_requirements.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **13 tools** in the **PATCH INTAKE & TERMINAL CHECKS** group of the GDP Tool Atlas.

## submit_patch

Queues one complete unified diff together with patch-specific verification commands for local review, running Patch Doctor preflight automatically.

- **Policy Boundary:** Gateway queues and preflights only; apply authority stays strictly local inside GDP Desktop under your chosen approval or automation policy.
- **Inputs:** Required: patch (unified diff). Optional: title, intent, verification_plan, base_file_fingerprints, base_agora_sequence, client_submission_id, repo_id.
- **Outputs:** Incoming patch ID, content_hash, Patch Doctor preflight verdict, and attached verification check IDs.
- **Workflow Role:** Core write boundary replacing fragile chat code blocks with verified, idempotent local patch delivery.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## doctor_patch

Dry-runs a unified diff through Patch Doctor to diagnose line drift, malformed hunks, or context mismatches without queueing.

- **Policy Boundary:** Zero-mutation diagnostic dry run; never queues incoming items or modifies any file on disk.
- **Inputs:** Required: patch. Optional: repo_id.
- **Outputs:** Per-file hunk diagnosis, conflict lines, repair hints, and clean-apply readiness verdict.
- **Workflow Role:** Diagnoses broken or rejected diffs when a submit_patch preflight fails or needs surgical repair.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## submit_reviewer_reply

Parses a structured reviewer reply against a Context Export packet and routes any unified diff into local Patch Intake.

- **Policy Boundary:** Queues detected diffs for local GDP Desktop review only; never runs commands, calls external models, or auto-applies.
- **Inputs:** Required: context_packet, reply_text. Optional: title, goal, state, limits, client_submission_id, repo_id.
- **Outputs:** Parsed review note status and queued incoming patch ID if a valid diff was extracted.
- **Workflow Role:** Bridges second-opinion code reviews directly into local Patch Intake without manual copy-paste.
- **How-to guide:** Prepare a handoff from Inspect evidence (`help-proofloop-context-export`)

## submit_suggested_checks

Queues a bundle of standalone terminal verification commands (argv arrays) with sequential or parallel scheduling preferences and optional approved read-only companion repositories.

- **Policy Boundary:** Bridge records suggestions only; local policy enforces approvals and isolation. Companion mounts are explicitly scoped, read-only, and require a supporting node; the target remains writable.
- **Inputs:** Required: checks (array of {title, command[]}). Per-check: read_only_repos (up to four approved repo IDs, use @gdp-ro:<name|id> argv tokens if supported). Optional: execution_mode, patch_id, run_after_apply, client_submission_id, repo_id.
- **Outputs:** Queued check suggestion IDs, normalized argv commands, and scheduling mode receipt.
- **Workflow Role:** Requests builds, typechecks, linters, or test suites independently of a patch submission.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## list_incoming_patches

Lists exact queued incoming patch items waiting in local GDP Desktop review without returning raw patch bodies.

- **Policy Boundary:** Read-only metadata view; never exposes raw diff bytes or alters queue status.
- **Inputs:** Optional: repo_id.
- **Outputs:** Incoming patch IDs, titles, statuses, content hashes, and timestamps.
- **Workflow Role:** Audits exact pending review items when multiple patches are staged in the same repository.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## list_suggested_checks

Lists exact Auto-Terminal check suggestion items queued for the selected repository.

- **Policy Boundary:** Read-only inspection of queued suggestions; never approves or triggers terminal execution.
- **Inputs:** Optional: repo_id.
- **Outputs:** Suggestion IDs, command titles, execution status, and linked patch references.
- **Workflow Role:** Inspects individual suggested check items before waiting or diagnosing skipped checks.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## list_check_runs

Lists executed Auto-Terminal runs with privacy-masked output/failure previews plus compact branch, HEAD, and queue counts.

- **Policy Boundary:** Read-only execution history; secrets are masked locally and no commands are executed.
- **Inputs:** Optional: repo_id.
- **Outputs:** Check run IDs, exit codes, masked stdout/stderr previews, Git branch/HEAD, and queue counters.
- **Workflow Role:** Primary single-call status screen to verify build/test outcomes and queue health together.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## read_check_run_output

Reads full captured stdout, stderr, exit code, and timing metadata for one already-executed Auto-Terminal check run.

- **Policy Boundary:** Read-only log retrieval subject to GDP privacy masking and byte limits; never re-runs the command.
- **Inputs:** Optional: run_id, check_id, repo_id.
- **Outputs:** Full bounded stdout/stderr streams, exit status, duration, and execution metadata.
- **Workflow Role:** Drills into exact compiler errors or stack traces whenever a check run fails.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## await_gdp_cycle

Performs a bounded read-only wait (up to 20s) for a queued patch, check batch, or local review cycle to advance.

- **Policy Boundary:** Strictly read-only wait/poll; never auto-approves, retries, or infers completion from unrelated repository events.
- **Inputs:** Optional: check_ids, check_id, after_incoming_id, after_run_id, after_suggestion_id, after_agora_sequence.
- **Outputs:** Updated lifecycle state (in_progress, completed, rejected, timed_out) and recommended next_tool_call.
- **Workflow Role:** Replaces noisy polling loops right after submit_patch or submit_suggested_checks.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## inspect_operation

Reads the exact durable journal state and timeline events for one typed GDP operation ID.

- **Policy Boundary:** Read-only journal lookup; inspecting an operation never retries, cancels, or mutates work.
- **Inputs:** Required: operation_id. Optional: max_events, node_id, repo_id.
- **Outputs:** Authoritative operation status, ordered journal events, linked receipts, and terminal verdict.
- **Workflow Role:** Grounds verification and recovery decisions in machine-recorded operation truth.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## cancel_operation

Requests fail-closed cancellation or manual-review fencing for a supported pending patch suggestion or queued check.

- **Policy Boundary:** Fail-closed guard; preserves prior evidence and refuses to rewrite running, terminal, or ambiguous operations.
- **Inputs:** Required: operation_id. Optional: reason, repo_id.
- **Outputs:** Cancellation/fence verdict, preserved operation state, and audit receipt.
- **Workflow Role:** Cleanly halts superseded patch suggestions or stale checks before submitting a replacement.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## list_activity_feed

Lists recent read-only GDP Desktop bridge operational events for the active repository.

- **Policy Boundary:** Read-only operational timeline; cannot execute commands or mutate repository files.
- **Inputs:** Optional: repo_id.
- **Outputs:** Chronological bridge events covering patch intake, apply results, and check completions.
- **Workflow Role:** Provides quick high-level operational telemetry across recent local bridge activity.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)

## inspect_restart_requirements

Classifies a list of changed repository paths into advisory restart, reconnect, or cache-invalidation requirements.

- **Policy Boundary:** Advisory read-only classifier; never restarts GDP Desktop, drops connections, or clears caches automatically.
- **Inputs:** Required: changed_paths (string array).
- **Outputs:** Required lifecycle actions per path plus content-free runtime freshness counters.
- **Workflow Role:** Tells engineers whether modified config or runtime files require a service restart before testing.
- **How-to guide:** Track GDP operations, checks and restart requirements (`help-operation-tracking-and-restart`)
