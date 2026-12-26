# Review an incoming patch in Inspect

> **Canonical Live Page:** https://methe.tech/help/gdp/review-a-proposed-change/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/onerilen-degisikligi-inceleme/](../../tr/help/help-review-change.md)  
> **MCP `doc_id`:** `help-review-change` · **Collection:** `help` · **Updated:** 2026-12-07

Open the correct repository tab in GDP Desktop and follow the patch from the incoming queue to the working tree.

---

## Open the right repository and inspect the diff

1. In Inspect, select the tab for the intended repository. Check Uncommitted Changes for any work already in the working tree.
2. Find the proposed patch under Incoming Patch Files. Review its paths and changes. If a different repository is selected, switch tabs before continuing.
3. For a patch you paste yourself, use Patch Input. In the native Windows shell, right-click Patch Input and choose Run Patch Doctor (Preflight Check); review the result before applying. Patch Doctor reads Patch Input; it does not write repository files.

## Apply the intended change

1. Use Apply for the full reviewed patch. To apply only selected incoming files, select those rows, right-click, and choose Apply Selected File(s) in the native Windows shell.
2. Read the status bar for the outcome and snapshot reference if shown. If apply fails, inspect the error before retrying.

> An incoming patch is a proposal. Applying selected paths changes only that selected fragment in the working tree. It does not complete the rest of the patch.

Rejecting an incoming item is different from undoing a change already written to disk. Reject updates the queue item; it is not a rollback of previously applied files. If part of a patch was applied before rejection, inspect those files and use the separate rollback or deliberate corrective-change workflow if you need to undo them.

## Confirm what landed and what passed

1. Open the affected files under Uncommitted Changes and read Diff Preview. If you applied selected files, check which files remain incoming.
2. If the change needs verification, open its check result and confirm the command and exit status. A check suggestion can remain queued after the patch is applied.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- In GDP Desktop Inspect, right-click any diff or incoming patch to run **Patch Doctor (Preflight Check)**, apply selected files, or reject cleanly — or perform the exact same review in GDP Web (swipe right).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Incoming patches stay strictly queued (`queued=true, applied=false`) on your Mac until you run Patch Doctor and click Apply in GDP Web Inspect (or allow bounded automation via policy).

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Inspect incoming diffs, run offline Patch Doctor preflight validation, and approve or reject file writes on your Linux node directly from GDP Web Inspect.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
