# GDP Tools: LOCAL MODELS & APPLICATIONS (5 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-local-ai.md)  
> **MCP `doc_id`:** `gdp-tools-local-ai` · **Collection:** `reference` · **Updated:** 2026-12-30

5 GDP tools in LOCAL MODELS & APPLICATIONS: local_model, inspect_local_app, manage_local_app_session, manage_local_app_assets, run_local_app_script.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **5 tools** in the **LOCAL MODELS & APPLICATIONS** group of the GDP Tool Atlas.

## local_model

Discover installed Ollama models, inspect digests, run single or durable batch inference, observe, resume or cancel jobs.

- **Policy Boundary:** Connected node must permit local inference; data mode controls exposure. Cancellation interrupts work; output_path may overwrite a workspace file.
- **Inputs:** action; depending on action: repo_id, provider, model, messages, expected_digest, data_mode, output_path, job_id.
- **Outputs:** Model metadata, job status, result or local artifact.
- **Workflow Role:** Discover, pin model, infer or batch-submit, observe, read result.
- **How-to guide:** Use Local LLMs with Ollama and local_model (`help-local-model-ollama`)

## inspect_local_app

Discover and inspect installed Blender, Unity, Unreal Engine or Godot profiles, sessions, scene metadata and viewport images.

- **Policy Boundary:** Read-only; requires an eligible node, approved workspace and supported installed application. Profile availability is not a guarantee that a specific operation works.
- **Inputs:** app, operation (discover, status, list_sessions, inspect_scene, look, snapshot); repo_id, session_id as applicable.
- **Outputs:** Installation, policy/session status, scene diagnostics, optional PNG.
- **Workflow Role:** Discover exact runtime before any app mutation.
- **How-to guide:** Work with Unity, Unreal Engine and Godot (`help-local-app-game-engines`)

## manage_local_app_session

Launch GUI/headless sessions, attach to authorized local loopback sessions or stop managed app sessions.

- **Policy Boundary:** Local policy and workspace grants apply; stopping a managed process may interrupt unsaved work.
- **Inputs:** app, operation (launch, attach, stop); repo_id, mode, session_id, scene_file or port as applicable.
- **Outputs:** Session and lifecycle status.
- **Workflow Role:** Bind to exact application session before operations.
- **How-to guide:** Work with Unity, Unreal Engine and Godot (`help-local-app-game-engines`)

## manage_local_app_assets

Import/export workspace assets with provenance options, save scenes and run or poll engine builds or tests.

- **Policy Boundary:** Path-fenced, policy-controlled writes; may create or overwrite workspace files.
- **Inputs:** app, operation (import_asset, export_asset, save_scene, build); repo_id, session_id, paths and operation-specific options.
- **Outputs:** Asset/build result, status and supported provenance manifests.
- **Workflow Role:** Preview supported exports, then verify output and hashes.
- **How-to guide:** Work with Unity, Unreal Engine and Godot (`help-local-app-game-engines`)

## run_local_app_script

Run bounded application-native scripts in supported Blender, Unity, Unreal or Godot sessions, optionally capture viewport after.

- **Policy Boundary:** May change scene state or workspace files; local approval, PathFence and Emergency Pause apply.
- **Inputs:** Required app and code; optional repo_id, session_id, oneshot, look_after.
- **Outputs:** Script result and optional viewport PNG.
- **Workflow Role:** Perform tightly scoped authoring and inspect its result.
- **How-to guide:** Work with Unity, Unreal Engine and Godot (`help-local-app-game-engines`)
