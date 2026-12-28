# Track GDP operations, checks and restart requirements

> **Canonical Live Page:** https://methe.tech/help/gdp/track-gdp-operations-and-restart-requirements/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-islemlerini-ve-yeniden-baslatma-gereksinimlerini-izleme/](../../tr/help/help-operation-tracking-and-restart.md)  
> **MCP `doc_id`:** `help-operation-tracking-and-restart` · **Collection:** `help` · **Updated:** 2026-12-28

Follow exact incoming patch and check IDs, distinguish cancellation and failure, and assess runtime freshness after changes.

---

## Diagnose and track the exact operation

`doctor_patch` is a standalone dry run for diagnosing a diff; normal `submit_patch` already performs Patch Doctor preflight and can attach verification commands. Keep the returned incoming ID and inspect the matching `inspect_operation` result or `list_incoming_patches`. A preflight pass, queue acceptance, apply, verification and publication are separate states.

## Wait for and read exact checks

Use `submit_suggested_checks` for a separate bundle, with one repository target and bounded commands. Keep check IDs; `list_suggested_checks` lists durable suggestions, whereas `list_check_runs` lists run records (detail=status omits command/output previews). `await_gdp_cycle` waits for exact receipts; `read_check_run_output` reads recorded output, using the next offset for incremental reads. `list_activity_feed` reports operational events, not hidden model reasoning or whole-task proof.

Use `cancel_operation` only on the exact intended running item or lane. Cancellation or timeout does not guarantee that no effect occurred. Examine actual diff, command outcomes and fresh state before retrying, and distinguish failed, cancelled, skipped and pending checks.

## Evaluate restart advice and runtime freshness

`inspect_restart_requirements` classifies explicit repository-relative changed paths into bounded restart, reconnect, cache invalidation and Browser Companion reload advice, with content-free freshness counters. It does not restart GDP Desktop or the Node, reconnect Gateway, reload the extension, clear caches or prove lifecycle completion. If a change requires lifecycle work, obtain appropriate permission and verify the actual new runtime and functionality independently.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
