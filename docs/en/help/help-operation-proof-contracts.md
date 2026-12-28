# Verify operations, patch proofs and structured claims

> **Canonical Live Page:** https://methe.tech/help/gdp/verify-gdp-operation-and-patch-claims/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-islem-ve-yama-iddialarini-dogrulama/](../../tr/help/help-operation-proof-contracts.md)  
> **MCP `doc_id`:** `help-operation-proof-contracts` · **Collection:** `help` · **Updated:** 2026-12-28

Freeze explicit criteria, use GDP-owned journal evidence and distinguish verified results from missing or contradictory proof.

---

## Freeze proof obligations against one identity

Choose an exact typed operation ID (incoming:, suggestion:, run:, task: or publication:). `build_proof_obligations` freezes one to 24 explicit keyed success criteria into a schema-v2 proof contract. A frozen contract is a plan for evidence, not completed verification. Keep the returned contract unmodified; do not invent evidence IDs or set verification flags yourself.

## Verify the operation, patch or claim

`verify_operation` uses GDP-owned bounded journal evidence to evaluate the frozen contract. `prove_patch` classifies the exact incoming patch from durable full-apply receipts and hash-bound verification records; queue presence and a passing unrelated check cannot prove full application or verification. `verify_claim` re-derives one supported structured operation or patch_verified assertion. Agent prose, confidence, identity and caller-supplied evidence are not authoritative.

## Audit and compare the result

`audit_evidence_gaps` identifies missing, stale, contradictory or unverifiable proof; absence is not automatically failure. `evidence_diff` compares a saved canonical verify_operation baseline with a freshly re-derived proof. `inspect_uncertainty` provides a bounded uncertainty register; an empty register is not completion proof. These are read-only tools and never apply, execute, retry or publish. Treat proof as scoped to the frozen criteria and separately verify actual behavior beyond those criteria.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
