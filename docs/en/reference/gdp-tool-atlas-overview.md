# GDP Tool Atlas — All 108 Tools & Workflow Recipes

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tool-atlas-overview.md)  
> **MCP `doc_id`:** `gdp-tool-atlas-overview` · **Collection:** `reference` · **Updated:** 2026-12-30

Complete index of all 108 GDP MCP tools across 12 families plus 6 core engineering workflow recipes.

---

Complete catalog of **108 structured tools** across 12 domains in the Git Diff Patcher (GDP) hosted MCP control plane, together with multi-step workflow recipes.

## Catalog Scope

- **Documented tools:** 108
- **Historical local dispatcher reference count:** 88
- **Observed account-effective Gateway catalog (30 December 2026):** 108
- **Live MCP Endpoint:** `https://mcp.methe.tech/gdp/mcp`

These counts describe the product catalog and published source metadata, not the tools available to every account or workspace. Verify live tools/list after OAuth and check local execution policy.

## Workflow Recipes

### UNDERSTAND A REPOSITORY
- **Tool sequence:** `inspect_task_context` → `scout_read_batch` → `execute_plan` → `git_diff`
- **Outcome:** Ground the session in task context, validate a multi-read batch, gather bounded workspace evidence in one call, and inspect the live Git diff.

### PREPARE A SAFE PATCH
- **Tool sequence:** `validate_tool_call` → `doctor_patch` → `submit_patch` → `await_gdp_cycle`
- **Outcome:** Validate preconditions, diagnose tricky hunks with Patch Doctor, queue the structured patch with checks, and wait cleanly for local progress.

### VERIFY & PROVE
- **Tool sequence:** `inspect_operation` → `build_proof_obligations` → `verify_operation` → `prove_patch`
- **Outcome:** Read the durable operation journal, freeze explicit proof obligations, verify against local evidence, and prove the exact applied patch hash.

### COORDINATE & RESUME
- **Tool sequence:** `discover_contexts` → `inspect_workspace_coordination` → `checkpoint_context` → `inspect_workspace_chronicle`
- **Outcome:** Locate active work lanes, check teammate file claims, persist a clean semantic checkpoint, and audit the chronological workspace ledger.

### ORCHESTRATE AGENTS
- **Tool sequence:** `external_agent` → `prepare_planning_roles` → `assign_worker_scope` → `audit_evidence_gaps`
- **Outcome:** Discover or drive local coding agent sessions, structure read-only planning slots, assign bounded scopes, and audit any remaining proof gaps.

### PUBLISH SAFELY
- **Tool sequence:** `probe_git_publication_admission` → `sync_upstream` → `request_git_publication` → `inspect_git_publication`
- **Outcome:** Verify publication admission, safely fast-forward upstream drift if needed, create a hash-bound publication request, and inspect the durable receipt.

## Tool Groups (Deep Per-Group References)

### NODE, IDENTITY & POLICY (13) — `gdp-tools-target`

- `list_gdp_nodes` — Lists up to 100 active GDP Desktop nodes owned by the signed-in account together with opaque workspace IDs and online status.
- `select_gdp_node` — Binds the current MCP conversation to an exact account-owned GDP Desktop node and workspace, optionally issuing a signed execution context.
- `get_selected_gdp_node` — Reads the currently bound GDP execution node and workspace stored for the active trusted MCP conversation.
- `inspect_caller_identity` — Returns a privacy-bounded diagnostic summary of the authenticated MCP caller session and connection mode.
- `inspect_server` — Reports GDP MCP server identity, protocol capabilities, connected Desktop status, active catalog digest, and non-secret runtime limits.
- `search_tools` — Searches the tools actually exposed to the current caller by name, description, or parameter keywords.
- `inspect_tool` — Returns the exact JSON input/output schema, behavioral annotations, and runtime availability of one exposed tool.
- `inspect_authority` — Separates runtime installation, effective visibility, static policy, open-repository readiness, and user consent state for one specific tool.
- `inspect_limits` — Reports non-secret server payload caps, scan bounds, rate limits, and optional execution-class limits for one tool.
- `explain_policy_decision` — Explains whether a specific tool request satisfies static visibility, node policy, and repository target preconditions.
- `validate_tool_call` — Validates one proposed MCP tool call against its JSON schema, pinned catalog digest, static policy, and open repository target.
- `preview_tool_call` — Produces a deterministic static preview of expected scope and side effects for one proposed tool invocation.
- `compile_invocation_plan` — Dry-runs up to 12 proposed tool calls together, returning per-step validation, previews, blockers, and stop conditions.

### REPOSITORY READ & BATCH PLANS (14) — `gdp-tools-read`

- `list_repos` — Lists repositories currently open in GDP Desktop tabs together with their stable repo_id identifiers.
- `repo_summary` — Returns a structural snapshot of the selected repository including active branch, HEAD commit, and working-tree state.
- `inspect_task_context` — Collects a bounded workspace snapshot for a coding goal: Git state, deterministic file pack contents, check/queue summaries, runtime_policy, and zero-write continuity_pulse and coordination_pulse metadata.
- `suggest_file_pack` — Recommends a minimal, high-signal list of repository paths relevant to a task without transferring full file bytes.
- `list_files` — Lists repository-relative file paths filtered by subdirectory, glob pattern, recursion depth, and entry caps.
- `read_file` — Reads one repository-relative file with optional start/end line slicing and byte ceilings.
- `read_files` — Reads a known batch of multiple repository-relative files in a single bounded round trip.
- `read_folder` — Reads a bounded folder context bundle containing permitted files and subfolder layout.
- `read_context` — Builds a bounded repository or feature-area context pack with tree structure, readable files, and skipped-file transparency.
- `search_repo` — Searches authorized repository files for up to five literal or regular-expression queries with path and file-pattern filters.
- `git_status` — Reads the selected repository branch, HEAD commit, and staged, unstaged, and untracked working-tree entries.
- `git_diff` — Reads the unified Git diff or compact diffstat for unstaged or staged changes, optionally scoped to one path.
- `scout_read_batch` — Checks whether a proposed batch of 1 to 8 read-only tools is eligible for single-call execution via execute_plan.
- `execute_plan` — Runs 1 to 8 independently exposed read-only GDP tools (46 supported operations) in a bounded batch with field projection (project, project_items), aggregation, and Account Mode same-repository read_only_dataflow_v1 binding and inner joins.

### VISUAL ASSETS & PAGE CAPTURE (9) — `gdp-tools-visual`

- `list_images` — Lists repository image candidates filtered by extension, aspect ratio, or duplicate state without transferring raw image bytes.
- `inspect_image` — Validates one repository PNG or JPEG and returns exact pixel dimensions, format, color metadata, and file hash without Base64 transfer.
- `read_image` — Reads one safe repository PNG or JPEG and returns it as native typed image content for visual analysis.
- `read_images` — Reads an ordered batch of up to 10 repository PNG or JPEG files in one all-or-nothing visual call.
- `read_image_region` — Returns one bounded raw-pixel crop from a repository PNG or JPEG for inspecting fine UI details without downscaling.
- `compare_images` — Compares two repository PNG or JPEG images without implicit resizing and computes exact pixel and perceptual diff metrics.
- `capture_page_image` — Captures a clean PNG screenshot from an approved local loopback HTTP preview URL on the selected GDP Desktop.
- `transform_image_asset` — Applies a deterministic non-generative image transform recipe (crop, resize, convert) and stages a GDP Desktop review item.
- `submit_image_asset` — Validates and stages one image asset in private GDP state and creates a durable local review item for repository intake.

### PATCH INTAKE & TERMINAL CHECKS (13) — `gdp-tools-execute`

- `submit_patch` — Queues one complete unified diff together with patch-specific verification commands for local review, running Patch Doctor preflight automatically.
- `doctor_patch` — Dry-runs a unified diff through Patch Doctor to diagnose line drift, malformed hunks, or context mismatches without queueing.
- `submit_reviewer_reply` — Parses a structured reviewer reply against a Context Export packet and routes any unified diff into local Patch Intake.
- `submit_suggested_checks` — Queues a bundle of standalone terminal verification commands (argv arrays) with sequential or parallel scheduling preferences and optional approved read-only companion repositories.
- `list_incoming_patches` — Lists exact queued incoming patch items waiting in local GDP Desktop review without returning raw patch bodies.
- `list_suggested_checks` — Lists exact Auto-Terminal check suggestion items queued for the selected repository.
- `list_check_runs` — Lists executed Auto-Terminal runs with privacy-masked output/failure previews plus compact branch, HEAD, and queue counts.
- `read_check_run_output` — Reads full captured stdout, stderr, exit code, and timing metadata for one already-executed Auto-Terminal check run.
- `await_gdp_cycle` — Performs a bounded read-only wait (up to 20s) for a queued patch, check batch, or local review cycle to advance.
- `inspect_operation` — Reads the exact durable journal state and timeline events for one typed GDP operation ID.
- `cancel_operation` — Requests fail-closed cancellation or manual-review fencing for a supported pending patch suggestion or queued check.
- `list_activity_feed` — Lists recent read-only GDP Desktop bridge operational events for the active repository.
- `inspect_restart_requirements` — Classifies a list of changed repository paths into advisory restart, reconnect, or cache-invalidation requirements.

### VERIFICATION, PROOF & RECOVERY (10) — `gdp-tools-proof`

- `build_proof_obligations` — Freezes explicit caller-defined acceptance criteria against one exact GDP operation identity into a schema-v2 proof contract.
- `verify_operation` — Evaluates one frozen proof contract strictly against GDP-owned local journal evidence.
- `verify_claim` — Re-derives proof for one structured assertion directly from GDP-owned operation or patch records.
- `prove_patch` — Classifies one exact incoming patch from durable GDP full-apply receipts and hash-bound verification records.
- `audit_evidence_gaps` — Audits which GDP-owned evidence is still missing, stale, contradictory, or unverifiable for one structured claim.
- `evidence_diff` — Compares a saved canonical proof baseline against a freshly re-derived GDP proof for the same contract.
- `semantic_idempotency_check` — Compares a prior MCP call against a proposed follow-up call under one pinned catalog digest to assess replay safety.
- `inspect_uncertainty` — Produces a bounded uncertainty register from GDP operation and proof evidence so unknown outcomes stay explicit.
- `build_recovery_plan` — Derives a bounded, no-authority recovery recommendation from exact GDP operation evidence and optional call comparison.
- `rehearse_failure` — Simulates how GDP safety guards and recovery rules evaluate an existing operation across standard failure scenarios.

### CONTINUITY, COORDINATION & AGENTS (15) — `gdp-tools-coordinate`

- `discover_contexts` — Searches or lists saved GDP work contexts (tasks, durable lanes, and latest checkpoints) across one repository, multiple repo_ids, or all authorized workspaces (scope="all_authorized").
- `inspect_continuity` — Reads the selected repository’s durable Lane, current Segment, ancestry chain, and latest semantic checkpoint.
- `resume_context` — Resumes one durable GDP Lane across a new AI chat and returns bounded semantic hydration, links companion repositories via add_repo_ids, or bootstraps a new multi-repo lane.
- `checkpoint_context` — Persists one bounded semantic snapshot (goal, decisions, rejected options, assumptions, plan, companion add_repo_ids, and next action) on an active Lane.
- `complete_context` — Marks a saved GDP continuity task as completed using its lane ID, task ID, and an existing matching checkpoint ID.
- `recall_context` — Recalls specific retained checkpoints or segment ancestry on demand without dumping the entire historical transcript.
- `inspect_workspace_coordination` — Reads active teammate coordination threads, messages, attention items, and file or symbol claims in the selected repository.
- `manage_workspace_coordination` — Creates or updates a workspace coordination thread (create_thread, post, reply, follow, acknowledge) through the authenticated connector.
- `inspect_team_discussions` — Reads isolated low-stakes team discussion threads, persistent participant profiles, and response invitations for the repository.
- `manage_team_discussions` — Sets a participant profile, starts a team discussion thread, or records an invited reply in the isolated discussion lane.
- `inspect_workspace_chronicle` — Reads the chronological workspace ledger of coordination events, active tasks, attention items, and optional activity pulse.
- `await_workspace_chronicle` — Waits briefly for a fresh workspace Chronicle delta instead of repeatedly polling inspect_workspace_chronicle.
- `prepare_planning_roles` — Creates or reuses a local read-only planning group with up to three named role slots inside GDP Desktop.
- `assign_worker_scope` — Assigns a scoped, read-only work packet (responsibility, sources, non-goals, evidence criteria, TTL) to a planning role slot.
- `external_agent` — Discovers and coordinates local coding agent sessions under policy. Codex, Antigravity, Claude Code, Gemini CLI and separately gated Ollama have runtime adapters; OpenCode is schema-recognized, not verified execution support. Codex and Antigravity have V2 action-readiness contracts.

### GIT PUBLICATION & NEWSROOM (9) — `gdp-tools-publish`

- `probe_git_publication_admission` — Runs a read-only preflight verifying authenticated workspace binding, incoming patch ownership, and Lane publication readiness.
- `request_git_publication` — Creates one durable local Git publication request for exact selected paths, capturing trusted local HEAD, branch, upstream, and file SHAs.
- `inspect_git_publication` — Reads one exact durable gpr_* Git publication receipt as a privacy-bounded status projection.
- `sync_upstream` — Safely fast-forwards an approved local repository to its configured upstream after preflight detects remote drift.
- `inspect_newsroom` — Classifies evidence-linked release and product-news candidates from the durable workspace Chronicle.
- `compose_newsroom_draft` — Composes one exact Newsroom candidate into a deterministic bounded draft for internal wire, release notes, X, or LinkedIn.
- `inspect_wire` — Reads evidence-linked product stories recorded on the internal workspace Wire.
- `compose_wire_story` — Formats one exact recorded Wire story into a bounded human-readable summary for a chosen output format.
- `record_wire_story` — Persists AI-written presentation copy for one exact current Newsroom candidate into the private internal Wire ledger.

### CLOUD & INFRASTRUCTURE BRIDGES (6) — `gdp-tools-cloud`

- `inspect_cloud` — Reads locally approved Google Cloud or Cloudflare connections on an online GDP Node, including D1 schemas, bounded row queries, and VM/project change previews.
- `change_cloud` — Starts or disconnects locally approved cloud OAuth connections or submits SHA-256-approved Google Cloud VM and project changes.
- `inspect_provider_inventory` — Reads locally approved Google Cloud connections and Compute Engine VM instance status (up to 100 instances) on a specified online GDP Node.
- `manage_azure_vms` — Action-discriminated Azure Execution Bridge for allowlisted VM inventory, R0-R5 risk planning, approval requests, Managed Run Command execution, and reconciliation.
- `inspect_google_cloud` — Discovers authenticated local gcloud accounts and GCP projects on an online GDP Node; inspects project billing, enabled APIs, IAM policies, service accounts, Cloud Run services, Secret Manager metadata (names only), OAuth brands, and Apps Script projects; or previews Google Cloud and cross-provider secret rotation changes.
- `manage_google_cloud` — Applies a previously previewed Google Cloud change on an online GDP Node using its exact approval SHA-256 (project enrollment, API enable/disable, ETag-guarded IAM bindings, Secret Manager containers, on-device CSPRNG cross-provider secret rotation across GCP, Cloudflare Pages, and Apps Script, or Apps Script file updates), or opens an allowlisted Console screen locally.

### ACCOUNT & FEEDBACK (2) — `gdp-tools-identity`

- `get_profile` — Read the connected Me the Tech account profile.
- `feedback` — List recent feedback or submit user-confirmed bug, feature, UX or general feedback, even when Desktop is offline.

### LOCAL MODELS & APPLICATIONS (5) — `gdp-tools-local-ai`

- `local_model` — Discover installed Ollama models, inspect digests, run single or durable batch inference, observe, resume or cancel jobs.
- `inspect_local_app` — Discover and inspect installed Blender, Unity, Unreal Engine or Godot profiles, sessions, scene metadata and viewport images.
- `manage_local_app_session` — Launch GUI/headless sessions, attach to authorized local loopback sessions or stop managed app sessions.
- `manage_local_app_assets` — Import/export workspace assets with provenance options, save scenes and run or poll engine builds or tests.
- `run_local_app_script` — Run bounded application-native scripts in supported Blender, Unity, Unreal or Godot sessions, optionally capture viewport after.

### HOSTED WEBSITE & COMMERCE CONNECTORS (6) — `gdp-tools-hosted-integrations`

- `inspect_wix` — Inspect authorized Wix sites, apps, products, orders, CMS, pages, SEO, bookings and related resources; preview typed changes.
- `manage_wix` — Connect/disconnect Wix OAuth or apply previewed content updates, media imports and site lifecycle changes.
- `inspect_google_web` — Read PageSpeed/CrUX, Search Console, GA4 and Tag Manager; audit URLs and GTM health (with tag_firing_breakdown excluding paused tags from missing-in-realtime alerts); preview changes.
- `manage_google_web` — Authorize incremental Google capability packs or apply previewed Search Console sitemap and GTM draft/publish changes.
- `inspect_google_commerce` — Inspect Merchant API v1 products, disapprovals, reports and promotions; Business Profile locations, reviews, performance, local posts and Q&A.
- `manage_google_commerce` — Apply previewed Merchant product/promotion updates or Business Profile review replies, posts and opening hours changes.

### CLOUDFLARE PLATFORM (6) — `gdp-tools-cloudflare`

- `inspect_cloudflare_d1_pages` — Inspect D1 schema, migrations, readonly SQL batches and Time Travel bookmarks, plus Pages projects, domains, deployments/logs and bindings; preview single-row CAS changes, parameterized conditional D1 SQL mutations (DB-clock & multi-table EXISTS guards), or Pages changes with configurable preview_ttl_seconds (default 24h).
- `manage_cloudflare_d1_pages` — Apply approved D1 database creation, repo-fenced migrations, bookmark restore, single-row CAS or conditional parameterized D1 SQL mutations, and Pages project/binding/deployment/domain actions.
- `inspect_cloudflare_workers_storage` — Inspect Workers, routes, KV namespaces/keys and R2 buckets/objects; audit runtime, preview changes and read receipts.
- `manage_cloudflare_workers_storage` — Apply previewed Worker version upload/activation, route upserts, KV namespace/key changes and R2 bucket creation.
- `inspect_cloudflare_edge` — Inspect zones, DNS (including RFC 9460 SVCB/HTTPS DNS-AID records), cache, SSL, WAF, redirects, Turnstile sitekeys, analytics and audit logs; run hosted multi-URL AI agent readiness audits (audit_agent_readiness); preview edge changes with configurable preview_ttl_seconds.
- `manage_cloudflare_edge` — Apply reviewed DNS (including SVCB/HTTPS), cache purge/setting, zone setting, WAF, redirect and Turnstile changes.
