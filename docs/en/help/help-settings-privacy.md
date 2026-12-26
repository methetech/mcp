# Privacy and Permissions Settings Reference

> **Canonical Live Page:** https://methe.tech/help/gdp/settings-privacy-and-security/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ayarlar-gizlilik-ve-guvenlik/](../../tr/help/help-settings-privacy.md)  
> **MCP `doc_id`:** `help-settings-privacy` · **Collection:** `help` · **Updated:** 2026-12-26

Every privacy and confirmation setting in GDP Desktop, explaining how outbound context redaction, custom secret terms, and Local AI return ceilings stay pinned locally.

---

## Configure the outbound context privacy filter

GDP applies outbound masking before repository snippets, logs, or diagnostics leave your device for an AI client or cloud relay:

- **`privacy_context_mode`** — *Outbound Context Privacy Filter* (`Local Security Policy · Pinned`, default: `Practical`). Options:
  - `Strict (Mask Sensitive Identifiers)`: Masks sensitive identifiers, host paths, tokens, and secret-shaped values aggressively.
  - `Practical (Recommended)`: Masks secret values, bearer headers, private keys, and host paths while preserving code structure for reliable patch generation.
  - `Off (Raw Context)`: Sends unmasked workspace text (explicit local opt-in only; `PathFence` secret-file bans still apply).
- **Custom secret terms:** Inside **Settings → Privacy**, you can also maintain a local list of project-specific tokens, internal hostnames, or customer identifiers that GDP automatically redacts from outbound context alongside built-in detectors.

## Control cloud tool approval and patch intake

Three switches govern confirmation friction for cloud-triggered commands and incoming patch submissions without allowing remote web sessions to weaken local security:

- **`gateway_approval_policy`** — *Cloud Tool Execution Confirmation Policy* (`Local Security Policy · Pinned`, default: `Balanced`). Options: `Strict (Always Confirm)`, `Balanced (Recommended)`, `Low Friction (Trusted Only)`. Cannot be weakened remotely via GDP Web Settings.
- **`confirm_terminal_command`** — *Confirm verification commands before execution* (`Local Policy · Persistent`, default: `On`). Requires explicit confirmation before running terminal verification steps unless the target repository holds an active Auto-Run grant.
- **`allow_patch_submit`** — *Allow incoming patch submissions to review queue* (`Local Security Policy · Pinned`, default: `On`). Allows connected MCP clients to stage unified diffs into your Inspect review queue. Ungranted repositories still enforce global `confirm_incoming_apply` before any file on disk changes.

> Disabling `allow_patch_submit` turns your connected GDP Desktop into a read-only inspection target: AI clients can still read approved repository context, while every incoming patch submission is rejected at intake.

## Set the Local AI data transfer ceiling

When running local Ollama models through `local_model`, you control how much local output is permitted to cross back to the hosted MCP client:

- **`local_inference.data_transfer_mode`** — *Local AI Data Transfer Ceiling* (`Local Policy · Persistent`, default: `Remote Response`). Options:
  - `Metadata Only (Hashes & Metrics)`: Returns only SHA-256 digests, token counts, timings, and completion status — zero generated text leaves your machine.
  - `Local Artifact (Repo File Only)`: Writes generated output into an explicitly approved `PathFence`-validated file inside the repository and returns only artifact metadata remotely.
  - `Remote Response (Privacy Masked)`: Applies your active `privacy_context_mode` redaction filter before returning masked text to the remote caller.

> **Surface:** `desktop` · **Category:** `reference` · **Source Reviewed:** 2026-12-26
