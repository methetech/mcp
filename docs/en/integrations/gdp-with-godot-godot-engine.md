# GDP with Godot Engine

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/godot/godot-engine  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/godot/godot-engine](../../tr/integrations/gdp-with-godot-godot-engine.md)  
> **MCP `doc_id`:** `gdp-with-godot-godot-engine` · **Collection:** `integrations` · **Updated:** 2026-12-26

Connect GDP Desktop to a Godot 4 project. Inspect scene trees and resources, review asset imports, and export using a configured target.

---

**Local editor** — Connect GDP Desktop to a Godot 4 project. Inspect scene trees and resources, review asset imports, and export using a configured target.

## Technical Connection Profile

- **Direction:** GDP Desktop → local Godot Engine
- **Channel:** `Local Application Bridge`
- **Authentication:** Approved GDP device and workspace
- **Authority:** Editor access and GDP Desktop policy
- **Key GDP Tools:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`

## How It Works

### 1. Confirm the project

Match the editor installation to project.godot on the selected GDP device.

### 2. Read scene trees

Inspect nodes, resources and diagnostics in the approved scene.

### 3. Check imported assets

Verify that the intended resource imported into the approved project and can be loaded.

### 4. Export with a project preset

Check that the preset and export templates are installed before requesting the approved export.

## Step-by-Step Setup

### 1. Open the approved project

Open the workspace containing project.godot and install the matching Godot 4 editor.

### 2. Discover the editor

Target the exact GDP Desktop device and project. Check the installation and enabled operations before starting a session.

```text
inspect_local_app(app="godot", operation="discover")
```

### 3. Inspect before exporting

Inspect the intended scene. Before an export, verify the project preset, export templates and destination.

## Example Starter Prompts

- **Find Godot and check the project:** "Discover Godot on this GDP device. Report the editor version and whether this project can be inspected. Leave the project unchanged."
- **Review a Godot scene:** "Inspect the selected Godot scene and summarize nodes, resources and any import problems. Do not write files or export."

## Cross-Tool Handoff Recipes

### Prepare assets in Blender for Godot
- **Flow:** Blender asset → Approved export → Inspect in the editor
- Export a reviewed glTF asset into the approved workspace and inspect its import into the target project.

### Review project changes in GitHub
- **Flow:** Editor change → Review the diff → Approved Git publication
- Review the intentional Godot project changes in GDP before publishing approved source files and settings.

## Local Security & Authority Boundaries

- Export targets depend on the project preset and installed Godot templates. Local approvals cover file writes and exports.

> Me the Tech uses the Godot name and logos under a permissive license granted by the Godot Foundation. GDP is an independent integration.

## Frequently Asked Questions

Godot editor inspection and project exports.

### What is required for a Godot export?

Configure the project export preset, install matching export templates and approve the intended destination.

### Can I inspect a scene without exporting?

Yes. Start with the supported read-only inspection to review scene nodes, resources and diagnostics.

### How do I target a specific Godot scene?

Give the target scene path inside the approved project and check the scene reported in the result. This matters when a game has separate menu, test and gameplay scenes.

### What does a cold import cache mean?

Godot may still need to process assets before it can load their imported resources. Open the project in the matching editor and let the import finish, then inspect the same resource again.

### Where should I look when a scene reports a GDScript parse error?

Open the project in Godot and follow the file and line reported in the diagnostic. Fix or review that script, then inspect the original scene again to check whether it loads.

### Why is my export platform missing?

Check Project → Export for a preset for that platform and verify that the approved project contains export_presets.cfg. Confirm that the installed export templates match your Godot version.

### What does res:// mean in an imported asset path?

It refers to the root of the active Godot project. Open the path in Godot’s FileSystem dock and verify that it points to the file in the project you selected.

### How do I verify a finished Godot export?

Check the returned export result and open its output location. Confirm the preset and expected files, then run the artifact on the target platform when you have a suitable test environment.
