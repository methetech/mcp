# GDP data flow and what to share

> **Canonical Live Page:** https://methe.tech/help/gdp/gdp-data-flow-and-privacy/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-veri-akisi-ve-gizlilik/](../../tr/help/help-data-and-privacy.md)  
> **MCP `doc_id`:** `help-data-and-privacy` · **Collection:** `help` · **Updated:** 2026-12-28

GDP executes repository, local-model, and local-app work on your computer. Account-linked MCP and GDP Web sessions transmit selected workspace data under explicit privacy and redaction rules.

---

## Check whether the task uses a remote connection

For local manual patch work without an account, repository data stays on your machine. In account-linked MCP or **[GDP Web](https://gdp.methe.tech)** sessions, the managed Gateway carries requests and selected repository context or results—including file contents, diffs, patch state, and check output. Account-linked workspace sync sends a bounded snapshot when an approved repository changes (up to 200 file entries and up to 80 non-binary text files, capped at 32 KiB per file and 360 KiB total), which can include tracked files and eligible untracked files.

Before upload, GDP passes file content and status/diff text through local privacy settings and custom-term masking (**Settings → Privacy Context...**: `practical` default, `strict` expanded masking, or `off`). Masking is defense-in-depth rather than an absolute guarantee that every secret is caught—review your active privacy mode and material before enabling sync.

Transient tool-call payloads and intentionally saved records are distinct. Once the Gateway packages a terminal result, it clears stored argument, result, and error payloads from the transient call row before returning the response. Unprotected terminal call rows prune on a 5-minute threshold; task-history and check-run summaries have a 30-day cleanup threshold, while signed node-delivery records and Account Mode continuity checkpoints (capped at 500 rows per repository) are stored separately. Never put passwords, access tokens, or private keys into checkpoints or prompts. For account-level data requests, use the contact path in the [Privacy Policy](https://methe.tech/privacy-policy).

> Start with a scratch repository when testing remote connections before exposing private project code.

**Image tools, local models, local apps, and feedback.**

- **`local_model` (`local.inference.v1`):** Runs inference directly on your local machine against Ollama. Explicit privacy modes control what returns to the remote client: `metadata_only` returns run stats without prompt/response text, `local_artifact` writes the output inside the approved repository, and `remote_response` returns the bounded model output to the caller.
- **Local app tools (`inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script` over `local.app_bridge.v1`):** Launch local desktop tools (such as Blender, Unity, Unreal Engine, or Godot) with a **secret-stripped child environment** (API keys and credential environment variables are withheld), enforce **`PathFence`** workspace staging so scripts cannot escape the approved repository, and restrict live session RPC strictly to **`127.0.0.1` loopback** with no external network bridge.
- **`feedback`:** Only sends user-initiated diagnostic or feature reports, and automatically runs secret and local-path redaction before submission.
- **Image tools (`submit_image_asset` / `transform_image_asset`):** Only share images you intend to transmit over an eligible route; staging a review item never modifies or deletes the repository file on disk until explicitly applied locally.

## Limit the work to the intended repository

1. Approve only the exact Git root or project folder you intend to expose. Verify the selected GDP node and workspace before asking a remote client to read files or run tools.
2. Confirm results in **Inspect** or **GDP Web**—even locally executed commands can print sensitive environment details or project paths in stdout/stderr.

## Review what you send or publish

- Before sharing a patch or ZIP archive, inspect its exact contents—tracked files and eligible untracked files may be included.
- Before sharing screenshots, redact account emails, local usernames/paths, terminal output, and private source code where appropriate.
- Keep credentials, `.env` secrets, and private keys out of prompts, checkpoints, and exports.

> **Surface:** `cross-surface` · **Category:** `reference` · **Source Reviewed:** 2026-12-28
