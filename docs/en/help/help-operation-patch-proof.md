# Verify an operation or patch with GDP evidence

> **Canonical Live Page:** https://methe.tech/help/gdp/verify-operations-and-patches-with-gdp-proof/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-proof-ile-operation-ve-patch-dogrulamak/](../../tr/help/help-operation-patch-proof.md)  
> **MCP `doc_id`:** `help-operation-patch-proof` · **Collection:** `help` · **Updated:** 2026-12-07

Start with the exact repository and operation. The patch result, command result, and optional MCP proof each answer a different question.

---

## Start with the exact operation

1. In Inspect, select the repository that received the work. Identify the patch or check and read its current result.
2. If your MCP connection exposes inspect_operation, pass the exact typed operation_id from that operation, such as incoming:<id>, suggestion:<id>, run:<id>, task:<id> or publication:<id>. This reads recorded evidence for the selected repository.

If an Account Mode capability call times out and returns an op_cap_ operation ID, inspect that exact ID with the returned node ID and repo_id set to @node. This is a receipt lookup, not a retry. If the result is still unknown or not found, reconcile the original operation and actual state before sending another mutation.

## Set criteria and read the proof

1. If both tools are available, use build_proof_obligations with the operation_id and the criteria you want to check. The resulting contract describes the checks to make.
2. Pass the frozen contract unchanged to verify_operation. GDP evaluates bounded, GDP-owned journal evidence. Do not substitute your own assertion of success for a missing record. Read the reported evidence and any conditions GDP could not verify. Neither proof tool executes the operation or creates the evidence it is missing.

> You can read the result in Desktop if your client does not expose these tools.

## Verify the exact patch version

If prove_patch is available, use the incoming_id and exact lowercase SHA-256 content_hash for the patch version you are checking. Its contract looks for matching full-apply records and patch-linked verification.

> If you applied selected files, read their diff locally. A partial apply does not establish that the full patch landed.

## Use the evidence before deciding to retry

1. Compare the latest working-tree diff and the check output with the outcome you expected.
2. If evidence is incomplete, find the missing apply or check result before retrying. One passing command cannot substitute for a full patch apply record.

> **Surface:** `cross-surface` · **Category:** `reference` · **Source Reviewed:** 2026-12-07
