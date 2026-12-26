# Understand GDP Gateway Tokens

> **Canonical Live Page:** https://methe.tech/help/gdp/understand-gdp-gateway-tokens/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-gateway-token-kullanimini-anlamak/](../../tr/help/help-gateway-tokens.md)  
> **MCP `doc_id`:** `help-gateway-tokens` · **Collection:** `help` · **Updated:** 2026-12-07

GDP Gateway Tokens describe managed Gateway usage, not AI model tokens or local execution permission. Check your remaining quota and the status of existing work before repeating a request.

---

## What Gateway Tokens measure

GDP Gateway Tokens are the usage unit for the managed GDP Gateway. The V2 metering model combines request and response bytes with attributable infrastructure costs such as Worker requests and CPU time, D1 row reads and writes, Durable Object requests and duration, and WebSocket messages. The Gateway records whether each resource metric is observed or estimated; when telemetry is unavailable, it uses path-specific estimates. Different operations can therefore consume different amounts; one tool call is not a fixed number of Gateway Tokens.

Gateway Tokens are not the input or output tokens charged by your AI model provider. A model subscription or model API balance is separate from your GDP account quota. Local GDP Free use without a Me the Tech account is also distinct from managed Gateway usage.

## Read usage and reservations

In your signed-in Me the Tech profile, go to GDP Cloud and check the current plan, usage and remaining Gateway Tokens. Compare figures within the same usage cycle.

Before admitting an operation, the service can reserve an estimated amount of quota. Settlement records the final metered amount using observed transport bytes and available resource measurements, with estimates where telemetry is missing, then releases unused reservation capacity. Reservations have a five-minute default lease; expired reservations are reclaimed during a later quota check. Remaining capacity reflects both settled usage and outstanding reservations. Multiple devices using the same account can draw on the same account allowance.

## Respond to low or unavailable quota

If a managed request cannot be admitted because of quota, check the applicable account, current allowance and usage period. Use Pricing for current plan comparisons; your account is the source for the entitlement that applies to you. For pending work or an uncertain result, inspect its existing operation or job status before sending another request. A new request does not prove that the previous one failed.

Keep requested data focused on the repository, files and evidence needed for the task. Narrow reads can reduce unnecessary transfer, but the resource cost of processing a request also matters.

## Separate usage from local proof

Quota availability does not authorize local execution, repository access, or publication. A reserved or settled amount does not prove that a patch was applied, a check passed, or a commit was pushed. Verify the selected workspace and the corresponding operation evidence in GDP Desktop.

> **Surface:** `cloud` · **Category:** `reference` · **Source Reviewed:** 2026-12-07
