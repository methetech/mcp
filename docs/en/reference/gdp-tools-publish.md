# GDP Tools: GIT PUBLICATION & NEWSROOM (9 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-publish.md)  
> **MCP `doc_id`:** `gdp-tools-publish` · **Collection:** `reference` · **Updated:** 2026-12-30

9 GDP tools in GIT PUBLICATION & NEWSROOM: probe_git_publication_admission, request_git_publication, inspect_git_publication, sync_upstream, inspect_newsroom, compose_newsroom_draft, inspect_wire, compose_wire_story, record_wire_story.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **9 tools** in the **GIT PUBLICATION & NEWSROOM** group of the GDP Tool Atlas.

## probe_git_publication_admission

Runs a read-only preflight verifying authenticated workspace binding, incoming patch ownership, and Lane publication readiness.

- **Policy Boundary:** Read-only admission probe; never stages, captures snapshots, queues publication, or grants Git write authority.
- **Inputs:** Required: paths, incoming_id. Optional: repo_id.
- **Outputs:** Bounded readiness flags and exact admission blockers (if any) before requesting Git publication.
- **Workflow Role:** Confirms clean publication eligibility before creating a durable Git publication request.
- **How-to guide:** Publish selected Git changes with GDP and verify a push (`help-desktop-selective-git-publication`)

## request_git_publication

Creates one durable local Git publication request for exact selected paths, capturing trusted local HEAD, branch, upstream, and file SHAs.

- **Policy Boundary:** Rejects dirty/unrelated staged paths; never runs git commit, push, or force-push itself — GDP Desktop keeps local execution authority.
- **Inputs:** Required: paths. Optional: action, title, incoming_id, client_submission_id, repo_id.
- **Outputs:** Durable gpr_* publication request ID, pinned HEAD/file SHA snapshot, and local review status.
- **Workflow Role:** Separates verified code changes from explicit, auditable Git commit and push publication.
- **How-to guide:** Publish selected Git changes with GDP and verify a push (`help-desktop-selective-git-publication`)

## inspect_git_publication

Reads one exact durable gpr_* Git publication receipt as a privacy-bounded status projection.

- **Policy Boundary:** Read-only status projection excluding raw patch bytes and requester hashes; never retries, commits, or pushes.
- **Inputs:** Required: request_id (gpr_* ID).
- **Outputs:** Publication lifecycle state, commit/push outcome metadata, and upstream recovery hints if drifted.
- **Workflow Role:** Confirms whether a requested Git publication was approved, published, or held for upstream sync.
- **How-to guide:** Publish selected Git changes with GDP and verify a push (`help-desktop-selective-git-publication`)

## sync_upstream

Safely fast-forwards an approved local repository to its configured upstream after preflight detects remote drift.

- **Policy Boundary:** Requires explicit user confirmation and exact expected_head/expected_remote_head IDs; aborts on divergence or overlapping changes and never forces, stashes, or resets.
- **Inputs:** Required: node_id, repo_id, target_branch, remote, expected_head, expected_remote_head, confirm_upstream_sync, client_submission_id.
- **Outputs:** Fast-forward synchronization receipt with updated local HEAD and verification status.
- **Workflow Role:** Recovers cleanly from remote branch drift so verified work can be re-checked and published safely.
- **How-to guide:** Publish selected Git changes with GDP and verify a push (`help-desktop-selective-git-publication`)

## inspect_newsroom

Classifies evidence-linked release and product-news candidates from the durable workspace Chronicle.

- **Policy Boundary:** Deterministic read-only editorial projection; never generates final marketing copy or publishes externally.
- **Inputs:** Optional: after_sequence, audience, candidate_limit, min_score, story_max_bytes, repo_id.
- **Outputs:** Ranked candidate IDs with public readiness status, claim scope, warnings, and recommended channels.
- **Workflow Role:** Surfaces verified engineering milestones eligible for release notes or announcements.
- **How-to guide:** Prepare evidence-based release notes with Newsroom and Wire (`help-evidence-based-release-drafts`)

## compose_newsroom_draft

Composes one exact Newsroom candidate into a deterministic bounded draft for internal wire, release notes, X, or LinkedIn.

- **Policy Boundary:** Read-only draft projection; public channels fail closed unless candidate evidence is public-ready and nothing is published.
- **Inputs:** Required: candidate_id, channel. Optional: language, max_chars, after_sequence, story_max_bytes.
- **Outputs:** Bounded channel-formatted draft text grounded in exact candidate evidence.
- **Workflow Role:** Turns verified technical milestones into accurate release notes without overclaiming.
- **How-to guide:** Prepare evidence-based release notes with Newsroom and Wire (`help-evidence-based-release-drafts`)

## inspect_wire

Reads evidence-linked product stories recorded on the internal workspace Wire.

- **Policy Boundary:** Presentation-only read; cannot fabricate evidence, edit stories, or trigger external publication.
- **Inputs:** Optional: after_sequence, audience, language, story_limit, story_max_bytes, repo_id.
- **Outputs:** Ordered internal Wire stories with linked evidence certainty and scope.
- **Workflow Role:** Reviews recorded project milestones before compiling changelogs or stakeholder updates.
- **How-to guide:** Prepare evidence-based release notes with Newsroom and Wire (`help-evidence-based-release-drafts`)

## compose_wire_story

Formats one exact recorded Wire story into a bounded human-readable summary for a chosen output format.

- **Policy Boundary:** Read-only formatter; public formats fail closed without public-ready evidence and nothing is saved or published.
- **Inputs:** Required: story_id, format_name. Optional: language, max_chars, after_sequence, story_max_bytes.
- **Outputs:** Formatted human-readable story draft with attached evidence constraints.
- **Workflow Role:** Adapts internal engineering milestones into clean release summaries.
- **How-to guide:** Prepare evidence-based release notes with Newsroom and Wire (`help-evidence-based-release-drafts`)

## record_wire_story

Persists AI-written presentation copy for one exact current Newsroom candidate into the private internal Wire ledger.

- **Policy Boundary:** Writes only to the private internal Wire ledger; GDP supplies certainty and claim scope itself and never publishes externally.
- **Inputs:** Required: candidate_id, headline, plain_summary. Optional: hook, why_it_matters, next_action, language, writer_label, idempotency_key.
- **Outputs:** Recorded internal Wire story ID with GDP-attached evidence certainty metadata.
- **Workflow Role:** Logs a concise, verified milestone summary at the end of a shipped engineering wave.
- **How-to guide:** Prepare evidence-based release notes with Newsroom and Wire (`help-evidence-based-release-drafts`)
