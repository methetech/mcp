# GDP with Ollama

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/ollama/ollama  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/ollama/ollama](../../tr/integrations/gdp-with-ollama-ollama.md)  
> **MCP `doc_id`:** `gdp-with-ollama-ollama` · **Collection:** `integrations` · **Updated:** 2026-12-26

Use the Ollama models already installed on your GDP device. Start with one inference, then run and monitor a batch while controlling which results can leave the device.

---

**Local models and batch inference** — Use the Ollama models already installed on your GDP device. Start with one inference, then run and monitor a batch while controlling which results can leave the device.

## Technical Connection Profile

- **Direction:** GDP Node → local Ollama
- **Channel:** `127.0.0.1:11434`
- **Authentication:** Enabled inference capability on the connected device
- **Authority:** Repository scope, local policy and output sharing mode
- **Key GDP Tools:** `local_model`, `external_agent`
- **Ollama documentation:** https://docs.ollama.com/api/introduction (GDP connects to the local Ollama service on the selected device.)

## How It Works

### 1. Check availability

Read service health and the installed model inventory on the selected device.

### 2. Run one inference

Select a model by its exact tag and optionally pin its digest before running an inference.

### 3. Submit and monitor a batch

Submit approved inputs, keep the job ID, and use it to observe progress or read completed output.

### 4. Choose result visibility

Return metadata, write a local artifact or allow a masked remote response according to device policy.

## Step-by-Step Setup

### 1. 1. Open Ollama on the GDP device

Run the local service and confirm that the model you want is installed on that device.

### 2. 2. Set GDP permissions

Enable the applicable discovery or inference permissions. Choose an output sharing mode appropriate to the input.

### 3. 3. Discover and test one model

Use local_model to discover installed models. Choose the exact tag and start with a small request in an approved repository.

## Example Starter Prompts

- **Discover installed models:** "On my selected GDP device, check Ollama health and list installed models with exact tags. Report which models are available to this workspace."
- **Check a batch by ID:** "Observe local inference job [job ID]. Report completed and pending items and use the configured output sharing mode."

## Cross-Tool Handoff Recipes

### Use local batch output in a code review
- **Flow:** Ollama batch → Local artifact → Codex
- When policy allows a local artifact, record its path in the task and review it from the same approved repository.

### Check a local job from ChatGPT
- **Flow:** ChatGPT → GDP job ID → Ollama
- Use an authorized GDP connection to inspect the local job status. Output follows the device’s configured sharing mode.

## Local Security & Authority Boundaries

- This workflow uses installed models through the approved loopback Ollama adapter. The device’s policy and output mode govern visibility.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Ollama Inc..

## Frequently Asked Questions

Local models, batch jobs and result visibility.

### Where does the model run?

On the device where GDP connects to the local Ollama service. Start by verifying that the installed model is local.

### Can GDP install a missing model?

Install models in Ollama on the device, then use GDP to discover their tags and run inference.

### What can leave the device?

The local policy can allow metadata only, local artifact output, or masked text in a remote reply.

### How do I resume a batch?

Keep the job ID. Inspect its progress and use the resume operation for an eligible checkpointed job.

### How do I keep the model version consistent?

Discover the installed tag and its digest, then supply the expected digest when starting an inference that must use that model revision.
