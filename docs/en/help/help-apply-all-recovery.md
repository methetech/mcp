# Recover after an Apply All error

> **Canonical Live Page:** https://methe.tech/help/gdp/recover-when-apply-all-stops/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/apply-all-yarida-kalirsa-kurtarmak/](../../tr/help/help-apply-all-recovery.md)  
> **MCP `doc_id`:** `help-apply-all-recovery` · **Collection:** `help` · **Updated:** 2026-12-07

Apply All is not an atomic transaction. Inspect the individual outcomes and current diff before retrying.

---

## Review the queue before applying

In Inspect, select the intended repository and review the incoming patch items. If you want only one item or specific paths, apply that selection instead of choosing Apply All.

## Understand the Apply All sequence

In the native Windows workbench, GDP attempts eligible pending and partial patches one at a time. Each patch has its own apply checks and snapshot step. An individual failure is recorded and later items can still be attempted. Apply All is not one atomic transaction: successful changes can remain in the working tree even when the aggregate result reports an error.

Other Desktop builds can stop at the first failed item instead. Do not assume either that the entire batch failed or that all remaining items were attempted. Read the actual result for the build you are using.

## Confirm what already changed

After an error, refresh Inspect. Review Uncommitted Changes and compare the current diff with the affected patch paths. Check Incoming Patch Files to identify work still waiting. Read individual patch IDs and errors when available.

## Continue without replaying successful items

Fix failed patches against current files, including changes made by other items. Reconcile any ambiguous applied or queued state before submitting another request. Apply a corrected item individually and verify the result before continuing. Use rollback only after reviewing its actual file scope and preserving later work. Verify associated checks separately.

> **Surface:** `desktop` · **Category:** `troubleshooting` · **Source Reviewed:** 2026-12-07
