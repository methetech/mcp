# Fix a rejected patch in GDP Desktop

> **Canonical Live Page:** https://methe.tech/help/gdp/patch-was-rejected/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/patch-reddedildi/](../../tr/help/help-patch-rejected.md)  
> **MCP `doc_id`:** `help-patch-rejected` · **Collection:** `help` · **Updated:** 2026-12-07

Use the error from Patch Doctor or the status bar to decide whether the diff needs repair or the connector needs attention.

---

## Read the rejection in context

1. Select the intended repository in Inspect. Read the status bar or the reported preflight result.
2. For a diff you have on hand, open it in Patch Input. In the native Windows shell, right-click Patch Input and choose Run Patch Doctor (Preflight Check) and review the diagnostic report before choosing Apply. Patch Doctor reads the current Patch Input; it does not write repository files.

> If you deliberately rejected an incoming item, first decide whether you want to request a new proposal.

## Refresh the files and correct the diff

1. If a hunk does not match, inspect the current file in the intended repository. Ask for a new diff against that version, or correct the patch yourself.
2. Check that the diff names the expected files. Run Patch Doctor on the corrected diff and read the report before applying. If the error concerns an invalid path or policy, resolve that cause instead of trying the same patch again.

When a compatible MCP client submits a patch, submit_patch includes its normal Patch Doctor preflight. A separate Patch Doctor check is useful for standalone diagnosis or a failed preflight, not a required extra call before every submission.

A held_stale_file_fingerprint or CONCURRENT_MODIFICATION result means supplied base file evidence does not match the current disk state. Read the exact affected files again, confirm the repository and full-file SHA-256, and reconcile the latest edits before preparing the corrected diff. A truncated or redacted preview is not a complete source file. Do not substitute a guessed fingerprint or overwrite another worker's changes. If an incoming ID already exists, reconcile that item before submitting a replacement.

## Use Patch Input when delivery fails

1. If the connector could not deliver a valid diff, first confirm whether a previous attempt already arrived or changed files.
2. Paste the diff into Patch Input or use Browse, then review and preflight it locally. Applying from Patch Input still uses the local checks.

> **Surface:** `desktop` · **Category:** `troubleshooting` · **Source Reviewed:** 2026-12-07
