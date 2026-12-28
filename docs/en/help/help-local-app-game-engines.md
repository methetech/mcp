# Work with Unity, Unreal Engine and Godot

> **Canonical Live Page:** https://methe.tech/help/gdp/work-with-unity-unreal-and-godot/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/unity-unreal-ve-godot-ile-calisma/](../../tr/help/help-local-app-game-engines.md)  
> **MCP `doc_id`:** `help-local-app-game-engines` · **Collection:** `help` · **Updated:** 2026-12-28

Discover engine readiness, inspect an exact project, import verified assets and collect build evidence using GDP’s typed local app tools.

---

## Discover the installed engine and bind the project

Using `inspect_local_app` with `operation: "discover"`, select `app: "unity"`, `"unreal"` or `"godot"` and the approved project repository. Unity discovery can match ProjectSettings/ProjectVersion.txt; Godot discovery can match project.godot. GDP does not install missing engines or SDKs. Check version and readiness before `manage_local_app_session` launch or attach; a slow startup can report starting rather than ready. Do not attach to a different project or kill an editor opened by the user.

## Inspect, author and import assets

Use `inspect_scene`, `look` or `snapshot` on the exact session to read scene state and viewport evidence. Use `run_local_app_script` only for authorized bounded engine scripts: Unity C#, Unreal Python or Godot GDScript. Choose supported operations by engine readiness, not solely the umbrella schema.

For Blender-to-engine workflows, preview or export using a matching profile (unity_mobile_ar, unity_humanoid, unreal_fbx or godot_glb). With `manage_local_app_assets.import_asset`, supply a workspace-relative asset path and expected source SHA-256; target Unity Assets/…, Unreal /Game/… or Godot res://… as appropriate. Unity supports configurable rig import, optional prefab creation and scene binding. Use `skip_if_unchanged` when provenance matches and verify the imported asset in the editor.

## Build and verify the actual output

Save the exact scene to an approved path; use the asset tool's `build` operation only for a supported engine and build target, with the required export templates or SDKs installed. Unity supports asynchronous builds returning a build_id for polling status, logs and output hash; it also exposes EditMode and PlayMode test selection. Do not claim build success from a build ID. Inspect actual artifact path, SHA-256, compiler/test results and relevant viewport state. Repository PathFence, local application grants and Emergency Pause remain enforced.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- On Windows, `local.app_bridge.v1` discovers Unity, Unreal Engine, and Godot installs directly and binds managed editor processes to Windows Job Objects (`KILL_ON_JOB_CLOSE`).
- Manage engine grants via **Settings → Automation & Local AI** or `gdp app-bridge grant <app_id> --repo <repo_id>`.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- On macOS Apple Silicon, GDP scans `/Applications` `.app` bundles cleanly without third-party plugins and confines all staged assets to the approved repository `PathFence`.
- Monitor remote tool permissions and execution logs in **GDP Web**.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- On Linux `x86_64`, GDP runs Godot and headless engine tasks inside process-group custody with secret-stripped child environments and `127.0.0.1`-only loopback RPC.
- Inspect grants with `gdp app-bridge list` and monitor activity from **GDP Web**.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
