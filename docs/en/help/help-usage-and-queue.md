# Understand GDP Cloud usage and waiting jobs

> **Canonical Live Page:** https://methe.tech/help/gdp/understand-gdp-cloud-usage-and-queue/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-cloud-kullanim-ve-kuyrugunu-anlamak/](../../tr/help/help-usage-and-queue.md)  
> **MCP `doc_id`:** `help-usage-and-queue` · **Collection:** `help` · **Updated:** 2026-12-07

Cloud usage, hosted job status and the local Inspect queue describe different parts of the workflow. Read the exact queue reason before retrying.

---

## Read usage for your account

Use the usage figures for the signed-in Me the Tech account and current plan. Check the account period and remaining Gateway Token budget before comparing figures.

Gateway Tokens account for both data and infrastructure work under the current resource metering model. Read [Understand GDP Gateway Tokens](https://methe.tech/help/gdp/understand-gdp-gateway-tokens/) for reservations, settlement and remaining capacity.

## Read the hosted job’s status and reason

If a client or account view shows a Cloud job, read its status and reason. A job can wait while earlier work holds the same repository, shared capacity is full, database pressure is high, or the account reaches an active-job, burst or queued-job limit. A hard quota or security rejection is a block, not a waiting job. If a result is uncertain, inspect the same job before sending another request.

## Confirm the local outcome in Inspect

Open the target repository in Desktop. Use Incoming Patch Files for the proposal, the diff for applied changes and the terminal for check results. A hosted usage count or job status does not confirm a local file change or passing check.

> **Surface:** `cloud` · **Category:** `reference` · **Source Reviewed:** 2026-12-07
