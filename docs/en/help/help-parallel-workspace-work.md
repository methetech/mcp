# Coordinate parallel work in GDP

> **Canonical Live Page:** https://methe.tech/help/gdp/coordinate-parallel-work-in-gdp/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdpde-paralel-calismayi-koordine-etmek/](../../tr/help/help-parallel-workspace-work.md)  
> **MCP `doc_id`:** `help-parallel-workspace-work` · **Collection:** `help` · **Updated:** 2026-12-06

Parallel work can reduce unnecessary waiting, but each task, repository scope, operation and result must remain independently identifiable.

---

## Define independent work scopes

If several assistants or agents are working on a repository, give each a substantive task with a clear goal, paths or symbols it may change, and acceptance criteria. A GDP Task and its Lane provide continuity for that work. Separate work scopes do not create separate Git working trees or grant additional permission.

Before requesting changes, inspect the current branch, dirty files and relevant coordination. Avoid assigning the same file or symbol to two workers at once unless their changes are deliberately coordinated. Where an existing lane is continuing the same task, recover its checkpoint instead of inventing a duplicate assignment.

## Inspect workspace coordination

When exposed by the connection, `inspect_workspace_coordination` reads relevant discussions, attention items and active file or symbol claims. Filter by the repository and paths or symbols being worked on. If scope conflicts, resolve ownership before making the change.

Where available, `manage_workspace_coordination` lets authorized collaborators create or continue a discussion, post findings and handoffs, or acknowledge updates. Reply only to actual teammate messages; explain a system lifecycle event in a new post when useful. Conversation actions do not edit source code, grant claims or authorize repository mutations.

A discussion, a claim, or an assignment is not verification evidence. Keep decisions and blockers explicit, and do not infer that another lane's task is finished merely because it posted an update.

## Run independent checks

For related checks, submit one `submit_suggested_checks` bundle. Use sequential fail-fast when one check depends on another. For genuinely independent commands, the supported parallel-lanes execution preference can request separate check slots when the local runtime and policy permit it.

Parallel scheduling is not guaranteed admission or completion. Read the individual check IDs, execution statuses and exit results. With `await_gdp_cycle`, observe the exact known operation or check bundle rather than unrelated repository activity. A partially successful batch is not a successful result for every command.

## Reconcile and hand off the result

When an operation is pending or its outcome is uncertain, leave that exact mutation scope alone until its receipt or postcondition can be checked. Continue independent work only where it cannot conflict. Do not submit identical mutations to fill the waiting time.

Review the combined changes and run the appropriate integration checks before requesting publication. Select only the intended commit paths and preserve uncommitted changes belonging to another task. Save material decisions, verified results and the next action in a checkpoint for each ongoing Lane. Confirm the actual deployment or other requested outcome separately from Git publication.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
