# Continue a long conversation in a new chat

> **Canonical Live Page:** https://methe.tech/help/gdp/continue-a-long-conversation/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/uzun-konusmaya-yeni-sohbette-devam-etme/](../../tr/help/help-continue-conversation.md)  
> **MCP `doc_id`:** `help-continue-conversation` · **Collection:** `help` · **Updated:** 2026-12-30

A handoff helps a new conversation continue. Use the current repository and results to confirm what is still valid.

---

## Choose the context to carry over

Summarize the goal, repository, latest confirmed changes, checks that actually ran and the next open step. Remove unrelated or sensitive content.

A GDP **Task** identifies the work you want to finish. A **Lane** tracks that work over time, and a **Segment** identifies a continuation of the Lane. A saved checkpoint holds a bounded summary of observable work rather than a copy of the entire chat.

If your authorized MCP client exposes the continuity tools, ask the assistant to save a checkpoint for the existing Task and Lane before moving to a new chat. The `checkpoint_context` tool records the goal, constraints, decisions, changed paths, evidence references, unresolved problems and precise next action. Ask it to confirm the saved checkpoint using `inspect_continuity` or `recall_context`.

For example, ask: "Save a GDP checkpoint for this task with the verified changes, pending checks and the exact next step. Confirm that it was saved."

The tool schema has no dedicated changed_paths field. If paths matter to the handoff, include them in latest_checkpoint or important_references rather than assuming they are captured automatically.

## Review the new chat before resuming

Start a new conversation in your compatible MCP client and connect GDP using an authorized account and workspace. Ask it to find your saved task, for example: "Find my saved GDP documentation task for this repository and resume its latest checkpoint."

When available, `discover_contexts` searches saved work across a single repository (`repo_id`), an explicit multi-repository set (`repo_ids`), or all authorized workspaces (`scope="all_authorized"`). Use `inspect_continuity` to confirm the exact Task, Lane, and checkpoint by exact ID rather than title similarity; then `resume_context` can retrieve the saved context (and link approved companion repositories via `add_repo_ids` when work spans multiple repos). A supported, verified new provider conversation may become another Segment of the same Lane.

Compare the recovered goal, constraints, evidence and next action with what you intended. Recheck the device, repository, branch, current changes and outstanding operation receipts before continuing.

If the client does not expose the continuity tools, the account cannot access the saved context, or no matching checkpoint exists, use the reviewed manual handoff instead. Open the intended conversation, paste the summary and confirm its contents before sending it. Do not treat a missing checkpoint as proof that a previous operation failed.

## Treat a new direction as a separate task

If the goal changed, write the new goal explicitly and keep it separate from the existing Task and Lane. A continuation is for the same substantive work, not an unrelated assignment with a similar title.

A saved context carries information, not execution authority. It does not transfer credentials, repository approval, claims or leases, and it does not prove that a patch, check, push or deployment succeeded. Inspect the exact existing operation when an outcome is uncertain rather than automatically submitting it again.

Only mark the saved task complete after its requested outcome has been verified. A conversation ending or a completion record by itself is not evidence that the work succeeded.

Use `complete_context` only after the requested outcome has been verified, with the exact Lane and Task and an existing matching checkpoint ID. Changing saved task state is not proof of execution or completion.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-30
