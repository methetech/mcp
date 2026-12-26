# Use Local LLMs with Ollama and local_model

> **Canonical Live Page:** https://methe.tech/help/gdp/use-local-llms-with-ollama/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/ollama-ile-yerel-modelleri-kullanmak/](../../tr/help/help-local-model-ollama.md)  
> **MCP `doc_id`:** `help-local-model-ollama` · **Collection:** `help` · **Updated:** 2026-12-26

How GDP’s local.inference.v1 broker connects connected AI clients to your installed Ollama models with SHA-256 digest pinning, shared GPU concurrency caps, and strict data-transfer ceilings.

---

## Understand the loopback-pinned Ollama architecture

GDP’s `local_model` MCP tool maps onto the trusted local capability `local.inference.v1`, allowing cloud or IDE agents to invoke locally installed models on your own GPU without weakening Windows PSEC / AppContainer isolation or opening an arbitrary HTTP proxy:

- **Reviewed loopback target only:** The active provider adapter is `ollama`, pinned strictly to `127.0.0.1:11434` with zero redirect following (`3xx` responses are rejected fail-closed). Requests containing arbitrary `url`, `base_url`, `host`, `port`, `proxy`, or custom `headers` fields are rejected automatically.
- **Zero destructive model lifecycle mutations:** `local_model` never pulls, downloads, deletes, copies, or modifies installed models and never starts or stops your Ollama system service. Install or update models yourself locally (`ollama pull <model>`), then let GDP discover and run them.
- **Untrusted model output boundary:** Native single-turn and batch inference treat local model output strictly as data and never execute model-emitted tool calls or shell commands. Multi-turn local Ollama agent sessions are gated separately under `external_agent`.

> While `local.inference.v1` uses an extensible provider-adapter contract designed for additional local engines in future releases, `ollama` on `127.0.0.1:11434` is the currently active supported provider.

## Configure Local AI permissions and GPU ceilings

Open **Settings → Automation** and scroll to the Local AI / Inference Broker block (all controls are `Local Policy · Persistent` and cannot be escalated remotely from GDP Web):

1. Verify **`local_inference.enabled`** is **On** (turning it off stops all local inference immediately, even under Hold My Beer).
2. Choose **`local_inference.permission_mode`**:
   - **`Inherit GDP Policy (HMB)` (default):** Follows Hold My Beer for approved repositories.
   - **`Discovery Only`:** Restricts remote callers to read-only `health`, `discover`, and `inspect_model`.
   - **`Explicit Scope Toggles`:** Enforces only the specific checkboxes you enable below (`allow_discovery`, `allow_inference`, `allow_batch`, `allow_agent_session`).
3. Set **`local_inference.max_concurrency`** (`1`–`4`, default `1`) to share one concurrency semaphore across native inference, batch jobs, and Ollama agent sessions so VRAM is never oversubscribed.
4. Set **`local_inference.max_keep_alive_seconds`** (`0`–`3600`, default `300`) to cap how long a model remains resident in GPU memory after a call completes.

## Run single inference, durable batches, and control data return

`local_model` exposes eleven canonical actions scoped to an exact approved `repo_id`:

- **Inventory and health:** `health`, `discover`, and `inspect_model` (returns model metadata and exact SHA-256 digest; pass `expected_digest` on inference or batch calls to fail closed if the model tag changed).
- **Execution and observation:** `infer` (single-turn chat with up to `64` messages, `256000` input characters, and strictly validated sampling options such as `temperature`, `top_p`, `seed`, `num_ctx`, `num_predict`), `batch_submit` (up to `200` inline items or `20000` manifest items with checkpointing), `batch_resume`, `observe`, `await` (wait up to 60 seconds per call), `read_result`, `cancel` (hard cancellation), and `list_jobs`.
- **Data transfer ceiling (`Settings → Privacy → local_inference.data_transfer_mode`):** Choose `Metadata Only` (zero text leaves your machine — hashes and metrics only), `Local Artifact` (writes output inside a `PathFence`-validated repository path and returns metadata only), or `Remote Response` (applies your active `privacy_context_mode` redaction filter before returning masked text).

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-26
