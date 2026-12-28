# Prepare a handoff from Inspect evidence

> **Canonical Live Page:** https://methe.tech/help/gdp/review-and-export-proofloop-evidence/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/proofloop-evidence-incelemek-ve-context-export-almak/](../../tr/help/help-proofloop-context-export.md)  
> **MCP `doc_id`:** `help-proofloop-context-export` · **Collection:** `help` · **Updated:** 2026-12-28

A handoff carries verified task state, not execution authority. ProofLoop and Context Export controls vary by Desktop build.

---

## Read the latest local result

Select the intended repository in Inspect. Identify the applied changes, still-pending proposals and actual check results. Record the repository and branch along with exact operation IDs when available.

## Assemble a small handoff

Record the goal, constraints, relevant changed paths, verified results, unresolved problems and the next action. Copy only the diff or output the next reader needs.

For an account-linked connection that exposes checkpoint_context, save the existing Lane's current state and verify the saved checkpoint. Use the conversation continuity guide before changing chats.

## Review the material before sharing

Remove credentials, private paths, unnecessary source material and unrelated output. Distinguish confirmed actions from pending or uncertain outcomes. Some development Desktop builds expose ProofLoop Evidence, Context Export or Provider Preview dialogs; do not assume those controls are present in the native Store shell.

## Review the destination and draft

Open the intended conversation or provider and inspect the draft before sending. A handoff is not a new authorization, tool execution or proof of completion. Recheck the selected repository and outstanding receipts when work resumes.

On a supported route, `submit_reviewer_reply` consumes a reviewed Context Export `context_packet` and `reply_text` and queues a detected diff for local review. It does not apply the patch, run commands or send it to an external provider. Check the effective tool contract first.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
