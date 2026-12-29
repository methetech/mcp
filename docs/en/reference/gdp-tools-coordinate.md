# GDP Tools: CONTINUITY, COORDINATION & AGENTS (15 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-coordinate.md)  
> **MCP `doc_id`:** `gdp-tools-coordinate` · **Collection:** `reference` · **Updated:** 2026-12-30

15 GDP tools in CONTINUITY, COORDINATION & AGENTS: discover_contexts, inspect_continuity, resume_context, checkpoint_context, complete_context, recall_context, inspect_workspace_coordination, manage_workspace_coordination, inspect_team_discussions, manage_team_discussions, inspect_workspace_chronicle, await_workspace_chronicle, prepare_planning_roles, assign_worker_scope, external_agent.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **15 tools** in the **CONTINUITY, COORDINATION & AGENTS** group of the GDP Tool Atlas.

## discover_contexts

Searches or lists saved GDP work contexts (tasks, durable lanes, and latest checkpoints) across one repository, multiple repo_ids, or all authorized workspaces (scope="all_authorized").

- **Policy Boundary:** Read-only continuity index; never resumes, edits, or executes any task.
- **Inputs:** Optional: query, repo_id, repo_ids, scope ("single_repo" | "all_authorized"), limit, cursor, include_terminal.
- **Outputs:** Matching lane_id, task_id, linked repo_ids, titles, status flags, and latest checkpoint pointers.
- **Workflow Role:** Finds prior single-repo or multi-repo work across chats or machines before calling inspect_continuity or resume_context.
- **How-to guide:** Continue a long conversation in a new chat (`help-continue-conversation`)

## inspect_continuity

Reads the selected repository’s durable Lane, current Segment, ancestry chain, and latest semantic checkpoint.

- **Policy Boundary:** Read-only continuity inspection; never creates new segments or transfers stale execution authority.
- **Inputs:** Optional: lane_id, task_id, repo_id.
- **Outputs:** Lane metadata, segment ancestry, active goal, decisions, and latest checkpoint summary.
- **Workflow Role:** Audits exact handoff history before deciding whether to resume an existing lane.
- **How-to guide:** Continue a long conversation in a new chat (`help-continue-conversation`)

## resume_context

Resumes one durable GDP Lane across a new AI chat and returns bounded semantic hydration, links companion repositories via add_repo_ids, or bootstraps a new multi-repo lane.

- **Policy Boundary:** Continuity metadata write only; lineage never inherits stale credentials, repository permissions, or approval authority.
- **Inputs:** Optional: lane_id, task_id, task_title, current_goal, next_action, acceptance_criteria, bootstrap_if_missing, role, repo_id, repo_ids, add_repo_ids.
- **Outputs:** Active lane_id, segment_id, bound repo_ids, hydrated decisions/constraints, and exact next action.
- **Workflow Role:** Continuously carries long engineering work into fresh chat windows without losing verified context.
- **How-to guide:** Continue a long conversation in a new chat (`help-continue-conversation`)

## checkpoint_context

Persists one bounded semantic snapshot (goal, decisions, rejected options, assumptions, plan, companion add_repo_ids, and next action) on an active Lane.

- **Policy Boundary:** Stores observable task state only; never captures hidden chain-of-thought or grants repository/execution authority.
- **Inputs:** Optional: checkpoint_id, current_goal, current_plan, decisions, assumptions, important_references, add_repo_ids, repo_id.
- **Outputs:** Saved checkpoint_id, sequence version, bound repo_ids, and durable lane summary.
- **Workflow Role:** Saves clean handoff milestones before switching models, clients, or chat sessions.
- **How-to guide:** Continue a long conversation in a new chat (`help-continue-conversation`)

## complete_context

Marks a saved GDP continuity task as completed using its lane ID, task ID, and an existing matching checkpoint ID.

- **Policy Boundary:** Updates continuity status only; never verifies underlying code, runs commands, applies patches, or elevates permissions.
- **Inputs:** Required: lane_id, task_id, checkpoint_id. Optional: reason, repo_id.
- **Outputs:** Terminal task status receipt bound to the referenced checkpoint_id.
- **Workflow Role:** Closes out a finished workstream cleanly once all code and verification checks are proved.
- **How-to guide:** Continue a long conversation in a new chat (`help-continue-conversation`)

## recall_context

Recalls specific retained checkpoints or segment ancestry on demand without dumping the entire historical transcript.

- **Policy Boundary:** Read-only bounded recall; returns stored continuity facts only without altering state.
- **Inputs:** Optional: checkpoint_id, kind, lane_id, task_id, limit, repo_id.
- **Outputs:** Bounded semantic checkpoint items or segment ancestry entries.
- **Workflow Role:** Pulls earlier architectural decisions or rejected approaches back into context on demand.
- **How-to guide:** Continue a long conversation in a new chat (`help-continue-conversation`)

## inspect_workspace_coordination

Reads active teammate coordination threads, messages, attention items, and file or symbol claims in the selected repository.

- **Policy Boundary:** Read-only coordination view; supports incremental after_sequence cursors without mutating threads or claims.
- **Inputs:** Optional: after_sequence, paths, limit, max_bytes, include_resolved, body_offset.
- **Outputs:** Active coordination threads, teammate messages, file/symbol claims, and latest sequence cursor.
- **Workflow Role:** Prevents concurrent agents or teammates from editing overlapping files without coordination.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## manage_workspace_coordination

Creates or updates a workspace coordination thread (create_thread, post, reply, follow, acknowledge) through the authenticated connector.

- **Policy Boundary:** Conversation coordination actions only; cannot force file claims, change execution policy, or mutate repository files.
- **Inputs:** Required: action. Optional: body, display_name, conversation_actor_key, evidence_refs, following, idempotency_key.
- **Outputs:** Created or updated thread/post ID, sequence number, and acknowledgment state.
- **Workflow Role:** Publishes blockers, handoffs, and evidence links across parallel human and AI lanes.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## inspect_team_discussions

Reads isolated low-stakes team discussion threads, persistent participant profiles, and response invitations for the repository.

- **Policy Boundary:** Strictly read-only and isolated; team discussions are excluded from task evidence, claims, and release news.
- **Inputs:** Optional: thread_id, actor_id, after_sequence, limit, max_bytes, repo_id.
- **Outputs:** Discussion threads, participant profile metadata, and invitation entries.
- **Workflow Role:** Keeps informal team brainstorming cleanly separated from authoritative engineering ledgers.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## manage_team_discussions

Sets a participant profile, starts a team discussion thread, or records an invited reply in the isolated discussion lane.

- **Policy Boundary:** Stores caller-supplied discussion text only; grants zero command, patch, claim, or task-completion authority.
- **Inputs:** Required: action (set_profile, post, reply). Optional: body, display_name, mood_label, parent_post_id, conversation_actor_key, idempotency_key.
- **Outputs:** Saved discussion thread/reply ID or updated profile confirmation.
- **Workflow Role:** Records asynchronous team notes without polluting formal task proof or patch queues.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## inspect_workspace_chronicle

Reads the chronological workspace ledger of coordination events, active tasks, attention items, and optional activity pulse.

- **Policy Boundary:** Read-only timeline projection; supports incremental sequence cursors without altering workspace state.
- **Inputs:** Optional: after_sequence, after_pulse_sequence, event_limit, include_pulse, pulse_limit, max_bytes.
- **Outputs:** Ordered chronicle events, current task/thread rows, attention flags, and latest sequence cursors.
- **Workflow Role:** Gives a single chronological audit trail of everything that happened across a workspace.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## await_workspace_chronicle

Waits briefly for a fresh workspace Chronicle delta instead of repeatedly polling inspect_workspace_chronicle.

- **Policy Boundary:** Bounded read-only wait; cannot mutate coordination threads, run commands, or touch repositories.
- **Inputs:** Optional: after_sequence, after_pulse_sequence, event_limit, include_pulse, poll_interval_ms, max_bytes.
- **Outputs:** Fresh chronicle delta events or unchanged timeout cursor.
- **Workflow Role:** Keeps long-running multi-agent monitoring loops responsive with minimal gateway overhead.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## prepare_planning_roles

Creates or reuses a local read-only planning group with up to three named role slots inside GDP Desktop.

- **Policy Boundary:** Writes local coordination metadata only; never spawns workers, runs shell commands, or edits repository files.
- **Inputs:** Required: repo_id, roles (up to 3 planning role definitions).
- **Outputs:** orchestration_id and typed seat_id slots ready for scoped work packets.
- **Workflow Role:** Structures multi-perspective codebase analysis roles before assigning read-only packets.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## assign_worker_scope

Assigns a scoped, read-only work packet (responsibility, sources, non-goals, evidence criteria, TTL) to a planning role slot.

- **Policy Boundary:** Requires hosted gateway attestation and writes local coordination metadata only; cannot run commands or modify repository files.
- **Inputs:** Required: orchestration_id, seat_id, repo_id, packet, source_target.
- **Outputs:** Bound assignment receipt with TTL, seat reference, and verified scope summary.
- **Workflow Role:** Hands bounded research scopes to specialist planning slots without leaking write permissions.
- **How-to guide:** Coordinate work with Agora, Chronicle and Team Discussions (`help-agora-chronicle-and-discussions`)

## external_agent

Discovers and coordinates local coding agent sessions under policy. Codex, Antigravity, Claude Code, Gemini CLI and separately gated Ollama have runtime adapters; OpenCode is schema-recognized, not verified execution support. Codex and Antigravity have V2 action-readiness contracts.

- **Policy Boundary:** Strict wrong-cascade generation lock and operator-approved permission modes (ask_every_time, auto_in_repo, auto_all_approved_repos); never self-escalates.
- **Inputs:** Required: action (discover, observe, await, create_session, send, cancel, propose_permission_policy). Optional: expected_runtime_generation, expected_workspace, idempotency_key, consent_grant_id, after.
- **Outputs:** Live local runtimes, session streams, thought/tool summaries, or generation-locked mutation receipts.
- **Workflow Role:** Lets ChatGPT, Claude, or Gemini orchestrate local Antigravity, Codex, and Claude Code sessions under one policy layer.
- **How-to guide:** Work with external coding agents (`help-external-agent-runtime`)
