# GDP Tools: VERIFICATION, PROOF & RECOVERY (10 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-proof.md)  
> **MCP `doc_id`:** `gdp-tools-proof` · **Collection:** `reference` · **Updated:** 2026-12-26

10 GDP tools in VERIFICATION, PROOF & RECOVERY: build_proof_obligations, verify_operation, verify_claim, prove_patch, audit_evidence_gaps, evidence_diff, semantic_idempotency_check, inspect_uncertainty, build_recovery_plan, rehearse_failure.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **10 tools** in the **VERIFICATION, PROOF & RECOVERY** group of the GDP Tool Atlas.

## build_proof_obligations

Freezes explicit caller-defined acceptance criteria against one exact GDP operation identity into a schema-v2 proof contract.

- **Policy Boundary:** Read-only contract builder; defines what must be proved without verifying, satisfying, or mutating any state.
- **Inputs:** Required: operation_id, criteria. Optional: repo_id.
- **Outputs:** Frozen proof_contract object bound to the exact operation_id for verify_operation.
- **Workflow Role:** Turns informal expectations into machine-checkable proof obligations before closing a task.
- **How-to guide:** Verify operations, patch proofs and structured claims (`help-operation-proof-contracts`)

## verify_operation

Evaluates one frozen proof contract strictly against GDP-owned local journal evidence.

- **Policy Boundary:** Read-only independent verifier; rejects caller-supplied evidence or self-certified flags and cannot mutate work.
- **Inputs:** Required: proof_contract. Optional: repo_id.
- **Outputs:** Pass/fail/inconclusive verification verdict with per-criterion journal evidence references.
- **Workflow Role:** Proves that a dispatched operation actually completed and met its acceptance contract.
- **How-to guide:** Verify operations, patch proofs and structured claims (`help-operation-proof-contracts`)

## verify_claim

Re-derives proof for one structured assertion directly from GDP-owned operation or patch records.

- **Policy Boundary:** Read-only proof evaluator; agent prose, confidence scores, and caller evidence are treated as assertions only.
- **Inputs:** Required: claim (structured claim object). Optional: repo_id.
- **Outputs:** Verified, contradicted, or unverified claim status linked to exact GDP evidence records.
- **Workflow Role:** Audits critical claims ("tests passed", "patch applied") against machine truth before reporting done.
- **How-to guide:** Verify operations, patch proofs and structured claims (`help-operation-proof-contracts`)

## prove_patch

Classifies one exact incoming patch from durable GDP full-apply receipts and hash-bound verification records.

- **Policy Boundary:** Read-only patch auditor; queue presence alone never counts as apply or verification proof.
- **Inputs:** Required: incoming_id, content_hash. Optional: repo_id.
- **Outputs:** Patch proof classification (applied/verified/pending/rejected) bound to exact content_hash.
- **Workflow Role:** Confirms a specific patch hash landed cleanly on disk and passed post-apply checks.
- **How-to guide:** Verify operations, patch proofs and structured claims (`help-operation-proof-contracts`)

## audit_evidence_gaps

Audits which GDP-owned evidence is still missing, stale, contradictory, or unverifiable for one structured claim.

- **Policy Boundary:** Read-only gap analyzer; reports missing proof honestly as a gap rather than inventing failure or certainty.
- **Inputs:** Required: claim. Optional: repo_id.
- **Outputs:** Categorized list of missing, stale, or conflicting evidence items and what checks close each gap.
- **Workflow Role:** Surfaces hidden proof gaps before sign-off or Git publication.
- **How-to guide:** Verify operations, patch proofs and structured claims (`help-operation-proof-contracts`)

## evidence_diff

Compares a saved canonical proof baseline against a freshly re-derived GDP proof for the same contract.

- **Policy Boundary:** Read-only comparison; re-derives current state strictly from GDP records, never caller-supplied snapshots.
- **Inputs:** Required: baseline, proof_contract. Optional: repo_id.
- **Outputs:** Structured diff of status transitions, newly satisfied checks, and regressions since baseline.
- **Workflow Role:** Tracks exact verification progress across multi-round debugging and fix iterations.
- **How-to guide:** Verify operations, patch proofs and structured claims (`help-operation-proof-contracts`)

## semantic_idempotency_check

Compares a prior MCP call against a proposed follow-up call under one pinned catalog digest to assess replay safety.

- **Policy Boundary:** Read-only static equivalence analysis; never executes either call or grants retry authority.
- **Inputs:** Required: prior_call, proposed_call, catalog_sha256.
- **Outputs:** Idempotency classification, parameter deltas, and duplicate side-effect risk notes.
- **Workflow Role:** Prevents accidental double-submissions when recovering from network hiccups or timeouts.
- **How-to guide:** Recover interrupted or uncertain GDP operations without blind retries (`help-recover-uncertain-operations`)

## inspect_uncertainty

Produces a bounded uncertainty register from GDP operation and proof evidence so unknown outcomes stay explicit.

- **Policy Boundary:** Read-only diagnostic; an empty uncertainty register never substitutes for positive completion proof.
- **Inputs:** Required: operation_id. Optional: proof_contract, repo_id.
- **Outputs:** Structured register of unresolved state questions, stale checks, and unconfirmed effects.
- **Workflow Role:** Prevents premature "done" claims when async operations or checks have ambiguous states.
- **How-to guide:** Verify operations, patch proofs and structured claims (`help-operation-proof-contracts`)

## build_recovery_plan

Derives a bounded, no-authority recovery recommendation from exact GDP operation evidence and optional call comparison.

- **Policy Boundary:** Advisory read-only planner; never executes rollbacks, retries, or cancels automatically.
- **Inputs:** Required: operation_id. Optional: proof_contract, prior_call, proposed_call, catalog_sha256, repo_id.
- **Outputs:** Ordered safe recovery steps, required pre-checks, and stop conditions.
- **Workflow Role:** Guides operators and agents cleanly out of stalled, partial, or failed patch cycles.
- **How-to guide:** Recover interrupted or uncertain GDP operations without blind retries (`help-recover-uncertain-operations`)

## rehearse_failure

Simulates how GDP safety guards and recovery rules evaluate an existing operation across standard failure scenarios.

- **Policy Boundary:** Pure read-only simulation over recorded journal evidence; never injects live failures or mutates repository state.
- **Inputs:** Required: operation_id. Optional: proof_contract, prior_call, proposed_call, catalog_sha256, repo_id.
- **Outputs:** Predicted guard responses, recovery classifications, and precondition checks per failure mode.
- **Workflow Role:** Stress-tests recovery assumptions before high-stakes releases or risky refactors.
- **How-to guide:** Recover interrupted or uncertain GDP operations without blind retries (`help-recover-uncertain-operations`)
