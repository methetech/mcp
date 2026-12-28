# Automate Blender and Local Desktop Apps with GDP’s Local App Tools

> **Canonical Live Page:** https://methe.tech/help/gdp/automate-blender-and-local-apps/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/blender-ve-yerel-uygulamalari-otomasyonla-yonetmek/](../../tr/help/help-local-app-blender.md)  
> **MCP `doc_id`:** `help-local-app-blender` · **Collection:** `help` · **Updated:** 2026-12-28

How GDP’s single permanent local application bridge runs Blender in live GUI or headless mode with zero third-party plugins, strict PathFence staging, and non-overridable safety guardrails.

---

## How the local application bridge works

GDP separates hosted application profiles from a single permanent, provider-neutral local execution capability (`local.app_bridge.v1`). Instead of installing third-party MCP plugins, `uvx` wrappers, or per-application desktop updates, GDP Node exposes five universal primitives that hosted profiles compose safely:

- **Safe cross-platform discovery (`discover`):** Searches bounded operating system install roots, multi-drive locations, user home directories, and macOS `.app` bundles without executing untrusted paths.
- **Managed live sessions (`launch`, `status`, `list_sessions`, `stop`):** Launches applications with file-backed `session.log` capture (preventing Windows pipe deadlocks), tracks slow startup cleanly (`starting` to `ready`), and binds child processes to Windows Job Objects (`KILL_ON_JOB_CLOSE`) or POSIX process groups.
- **Already-running attach & loopback RPC (`127.0.0.1` only):** Communicates with live sessions exclusively over `127.0.0.1` using pure standard-library `http`, `tcp`, or WebSocket framing with zero redirects; detaching from a user-opened app never kills it.
- **One-shot headless runs:** Executes bounded scripts with inline `{{...}}` argument placeholders, `PathFence`-validated `staged_workspace_files`, and multi-image PNG/JPEG/WebP capture.
- **Hosted engine profiles:** the current hosted descriptor lists Blender, Unity, Unreal Engine and Godot. Use `inspect_local_app` to establish installation and action readiness; supported profiles do not guarantee that all operations are available on every version or device. The old `local_app` name is an unadvertised compatibility alias.

## Run zero-plugin Blender workflows

GDP’s Blender profile supports Blender 3.x, 4.x, and 5.x purely through Blender’s built-in Python and `bpy` (`--python`), with zero external addons to install or maintain:

- **Read actions:** `discover` (locate installed Blender executables and versions), `status`, `list_sessions`, `inspect_scene` (returns structured scene metadata: objects, mesh polygon/vertex counts, materials, collections, active camera, resolution, render engine), and `look` (captures viewport/camera images at `256`–`1280` width and `256`–`1024` height across `solid`, `material`, `rendered`, or `wireframe` shading and camera angles `front`, `back`, `left`, `right`, `top`, `isometric`, or `three_quarter`).
- **Mutation actions:** `launch` (supports both interactive `gui` mode using main-thread-safe `bpy.app.timers` and `--background` `headless` mode), `import_asset`, `export_asset`, `save_scene`, `exec_code` (runs up to `48000` characters of `bpy` Python inside the live or headless session), and `stop`.

> Ask your AI client to call `inspect_local_app` with `app: "blender"` and `operation: "discover"` before launching or editing. Session lifecycle uses `manage_local_app_session`, asset/save/build operations use `manage_local_app_assets`, and bounded authoring uses `run_local_app_script`.

## Enforce security guardrails and CLI grants

`local.app_bridge.v1` enforces strict non-overridable security invariants even when **Hold My Beer** is active:

- **Non-overridable binary blocklist:** Generic shells (`cmd`, `powershell`, `pwsh`, `bash`, `zsh`), script interpreters (`python`, `node`, `perl`, `ruby`), terminals, downloaders (`curl`, `wget`), container CLIs (`docker`, `kubectl`), and OS admin utilities can never be launched through `local.app_bridge.v1`.
- **Sanitized child environment:** Every launched application inherits a stripped environment with zero GDP or cloud tokens, and only narrow app-prefixed variables (`BLENDER_*`, `GDP_APP_*`, etc.) are permitted.
- **Workspace `PathFence` and explicit grants:** Every `scene_file`, `asset_path`, and `export_path` is validated inside your approved repository. Under Hold My Beer, approved repositories run smoothly without approval friction; otherwise manage explicit local grants from the CLI:

```powershell
gdp app-bridge list
gdp app-bridge grant blender --repo <repo_id>
gdp app-bridge grant blender --repo <repo_id> --no-code-exec
gdp app-bridge revoke blender --repo <repo_id>
```

Enabling **Emergency Pause** immediately halts all `local.app_bridge.v1` local app operations across every workspace.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
