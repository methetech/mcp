# Recover interrupted or uncertain GDP operations without blind retries

> **Canonical Live Page:** https://methe.tech/help/gdp/recover-uncertain-gdp-operations/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/belirsiz-gdp-islemlerini-kurtarma/](../../tr/help/help-recover-uncertain-operations.md)  
> **MCP `doc_id`:** `help-recover-uncertain-operations` · **Collection:** `help` · **Updated:** 2026-12-28

Reconcile the original operation, compare semantic intent and use read-only recovery and failure-rehearsal tools before another effect.

---

## Reconcile the original result first

After a timeout, disconnect, cancellation or partial result, retain the original typed operation and inspect its receipt, current repository and proof state. `build_recovery_plan` derives a bounded recommendation from exact GDP-owned evidence and optional pinned semantic comparison. The plan itself grants no authority and cannot repair or rerun anything.

## Compare exact intent rather than similar prose

Use `semantic_idempotency_check` for two exact MCP call objects against one pinned caller-effective catalog SHA-256. GDP validation and preview evidence may establish how the requests compare, but a matching intent or duplicate key does not independently authorize replay, prove prior failure or guarantee the same target state. Verify current branch, paths, policy, fingerprints and external receipts where applicable.

## Rehearse failure and select a safe next step

`rehearse_failure` simulates standard failure-recovery classifications for an existing operation using the recorded journal, optional schema-v2 contract and prior/proposed call comparison. It does not trigger a real failure, retry or modify a file. Read the recommendation and unmet preconditions. If the original effect happened, verify or repair only what remains; if it did not happen and retry is safe and explicitly permitted, use the exact intended request. When evidence is insufficient, stop and report uncertainty. Never turn an advisory recommendation into an automatic destructive action.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
