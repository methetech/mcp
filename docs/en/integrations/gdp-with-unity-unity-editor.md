# GDP with Unity Editor

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/unity/unity-editor  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/unity/unity-editor](../../tr/integrations/gdp-with-unity-unity-editor.md)  
> **MCP `doc_id`:** `gdp-with-unity-unity-editor` · **Collection:** `integrations` · **Updated:** 2026-12-30

Connect GDP Desktop to a Unity project. Inspect scene objects and diagnostics, capture the editor viewport, and run supported builds under local policy.

---

**Local editor** — Connect GDP Desktop to a Unity project. Inspect scene objects and diagnostics, capture the editor viewport, and run supported builds under local policy.

## Technical Connection Profile

- **Direction:** GDP Desktop → local Unity Editor
- **Channel:** `Local Application Bridge`
- **Authentication:** Approved GDP device and workspace
- **Authority:** Editor access and GDP Desktop policy
- **Key GDP Tools:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`

## How It Works

### 1. Match the editor version

Discover the Unity installation that matches the project version.

### 2. Inspect scene objects

Read the hierarchy and diagnostics of the selected scene.

### 3. Capture the viewport

Use a graphics-capable session to verify what the editor shows.

### 4. Build an approved target

Check build scenes and installed platform support, then review the output and logs.

## Step-by-Step Setup

### 1. Open the approved project

Open the Unity project root and install the editor version recorded in ProjectSettings/ProjectVersion.txt.

### 2. Discover the editor

Target the exact GDP Desktop device and project. Check the installation and enabled operations before starting a session.

```text
inspect_local_app(app="unity", operation="discover")
```

### 3. Inspect a scene first

Use an approved editor session to inspect the scene and confirm build settings before requesting a build.

## Example Starter Prompts

- **Find the matching editor:** "Discover Unity on the selected GDP device and report whether its version matches this project. Do not start an editor session."
- **Read a Unity scene:** "Use the approved Unity session to read the current scene hierarchy and diagnostics. Report missing objects or errors without changing the scene."

## Cross-Tool Handoff Recipes

### Prepare assets in Blender for Unity
- **Flow:** Blender asset → Approved export → Inspect in the editor
- Export a reviewed FBX asset into the approved workspace and inspect its import into the target project.

### Review project changes in GitHub
- **Flow:** Editor change → Review the diff → Approved Git publication
- Review the intentional Unity project changes in GDP before publishing approved source files and settings.

## Local Security & Authority Boundaries

- Scene changes, scripts and builds require the applicable local policy. Viewport capture requires graphics support.

> GDP is independent of Unity Technologies and its affiliates. Unity is a trademark or registered trademark of Unity Technologies or its affiliates in the U.S. and elsewhere.

## Frequently Asked Questions

Scene inspection and builds in Unity.

### What if the editor version differs?

Check the version in ProjectVersion.txt and discover the matching editor before starting work.

### Can a headless session capture the viewport?

Use a graphics-capable session for viewport capture and check that the editor supports the requested operation.

### How can I tell which scene GDP is inspecting?

Check the project and scene paths in the inspection result before acting. If several scenes have similar names, give the workspace-relative .unity path explicitly.

### Why does an Android build fail even though the scene opens?

Check the build diagnostics and verify Android Build Support for that exact Unity version in Unity Hub. Also check the SDK and NDK configuration reported for the project.

### How do I check a long build without starting it again?

Keep the build_id returned by an asynchronous Unity build. Use it to check progress, Console logs and the verified output hash when it becomes available.

### What should I check if a glTF or GLB asset is missing after import?

Review the import warnings and check whether the project has a compatible glTF importer such as glTFast. An FBX export can be an option for an asset intended for Unity’s standard model importer.

### When is a scene change written to disk?

An editor operation can change the open scene. Read the operation result, check the scene in Unity, and use the approved save operation when you want to keep the changes in the scene file.

### Can GDP run tests already set up in my Unity project?

The Unity test operation requires Unity Test Framework in the project. Check the package and requested test mode, then review the test result and Console errors from the run.
