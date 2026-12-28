# Work with external coding agents

> **Canonical Live Page:** https://methe.tech/help/gdp/work-with-external-coding-agents/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/harici-kodlama-ajanlariyla-calismak/](../../tr/help/help-external-agent-runtime.md)  
> **MCP `doc_id`:** `help-external-agent-runtime` · **Collection:** `help` · **Updated:** 2026-12-25

GDP bridges supported local coding agent sessions through your authorized Windows, macOS, or Linux node. Discover the runtime and its effective permissions before creating or messaging a session.

---

## Discover the local agent runtime

When your account-linked connection exposes `external_agent`, discover runtimes for your selected repository. The Node implementation recognizes Antigravity, Codex, Gemini CLI, Claude Code and Ollama; installation and qualification for each action must be established by discovery. OpenCode and `other` appear in the schema but are not verified as working adapters on this Node.

A runtime identifies the local agent harness rather than a hosted model subscription, and GDP does not install missing tools or guarantee your local provider sign-in is active. If you only need direct single-turn local model inference (without a multi-turn coding agent harness), use the dedicated `local_model` (`local.inference.v1`) capability instead, which routes directly to the local Ollama loopback endpoint under explicit privacy controls.

## Choose the session and its permission scope

Confirm the exact GDP device and repository. Ask the assistant to select an existing authorized session or create a new one with a clear task, bounded paths, and acceptance criteria. With `create_session`, choose the runtime and repository explicitly; a session can carry a separate title and, where supported, a native IDE or CLI conversation visibility setting.

Review the effective external-agent policy from discovery. Choose approval for each action, automatic work in the selected repository, or automatic work in all approved repositories only when that scope is intended and permitted. Requests to broaden or remember a permission may require local operator approval. Emergency Pause, blocked commands, and approved repository boundaries always remain enforced. Never place credentials or private account tokens in an agent prompt.

## Observe and message the exact session

Use the exact `session_id` returned by discovery or creation. The `observe` action reads available incremental events; `await` can wait for new events or for the current turn to finish within a bounded timeout. Use the returned event cursor to avoid rereading the whole session. For Codex and Antigravity, V2 indexes authorized local profile history read-only; it can expose session titles, timestamps, message counts, published summaries and masked tool/command timelines without sending a message.

To send a new instruction or cancel a running turn, GDP uses an exact session and its current runtime generation. If the runtime restarted, rediscover the session before sending another instruction. A send request also carries an idempotency key. Never retry a possibly accepted send as a new task merely because its response timed out.

## Recover and verify the work

A session created successfully, an accepted message, or a completed agent turn is not proof that the requested change succeeded. A turn can end with an error, cancellation, or incomplete work. Read its final status and the relevant available output.

Inspect the actual repository changes, verification commands, and exit statuses through GDP Desktop **Inspect** or **[GDP Web](https://gdp.methe.tech)**. Confirm the changed paths match the assignment, preserve other work in the repository, and request publication only when explicitly intended and allowed. If an agent fails, keep any verified progress, reconcile the exact session result, and decide whether to resume it or hand off a new bounded task.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
