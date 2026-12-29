# GDP with Unreal Engine

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/epic-games/unreal-engine  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/epic-games/unreal-engine](../../tr/integrations/gdp-with-epic-games-unreal-engine.md)  
> **MCP `doc_id`:** `gdp-with-epic-games-unreal-engine` · **Collection:** `integrations` · **Updated:** 2026-12-30

Use GDP Desktop with Unreal Engine 5 to inspect levels and actors, review editor diagnostics, and run supported asset workflows in your project.

---

**Local editor** — Use GDP Desktop with Unreal Engine 5 to inspect levels and actors, review editor diagnostics, and run supported asset workflows in your project.

## Technical Connection Profile

- **Direction:** GDP Desktop → local Unreal Engine
- **Channel:** `Local Application Bridge`
- **Authentication:** Approved GDP device and workspace
- **Authority:** Editor access and GDP Desktop policy
- **Key GDP Tools:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`

## How It Works

### 1. Find the Unreal installation

Discover the editor and verify the intended .uproject on the selected device.

### 2. Inspect levels and actors

Review the loaded level and actor inventory in the authorized editor.

### 3. Review asset imports

Choose an approved source file and verify the resulting asset destination after import.

### 4. Verify editor results

Check scene details or a viewport image when the editor has graphics support.

## Step-by-Step Setup

### 1. Open the approved project

Open the workspace containing the .uproject file. Install Unreal Engine 5 and enable its Python Editor Script Plugin for the intended project.

### 2. Discover the editor

Target the exact GDP Desktop device and project. Check the installation and enabled operations before starting a session.

```text
inspect_local_app(app="unreal", operation="discover")
```

### 3. Open the intended level

Use approved editor access and inspect the level before changing assets or running an editor script.

## Example Starter Prompts

- **Verify the Unreal project:** "Discover Unreal on this GDP device. Identify the .uproject associated with the approved workspace and report editor or plugin prerequisites before starting."
- **Inspect the current level:** "Inspect the current Unreal level using the approved editor session and summarize actors and diagnostics. Do not save or change any assets."

## Cross-Tool Handoff Recipes

### Prepare assets in Blender for Unreal Engine
- **Flow:** Blender asset → Approved export → Inspect in the editor
- Export a reviewed FBX asset into the approved workspace and inspect its import into the target project.

### Review project changes in GitHub
- **Flow:** Editor change → Review the diff → Approved Git publication
- Review the intentional Unreal Engine project changes in GDP before publishing approved source files and settings.

## Local Security & Authority Boundaries

- The Python bridge runs in Unreal Editor. Operations depend on the installed editor, project configuration and local GDP policy.

> GDP is an independent integration. Unreal Engine is a trademark or registered trademark of Epic Games, Inc.

## Frequently Asked Questions

Unreal Editor project and level workflows.

### What project path should I select?

Select the approved workspace containing the intended .uproject file. If you have several projects, confirm the exact target.

### Does this work inside a packaged Unreal game?

The integration uses the editor’s Python environment. Use Unreal Editor for these workflows.

### The Python plugin is enabled. Why does the bridge still fail to start?

Check the plugin in the exact project you are opening and restart Unreal Editor if it requests a restart. Launch the same .uproject and review the editor log if discovery succeeds but the session fails.

### Can I get a viewport image from a headless Unreal session?

A session using -nullrhi has no rendering for viewport PNG captures. Use a graphical editor session for a viewport image and use read-only level inspection for a text summary of actors.

### Where does an asset go when I import it?

Review the source file inside the approved workspace and the destination in the project’s Content Browser. Unreal denotes the project content root as /Game. After importing, check the returned asset path in that folder.

### How do I verify what is in the currently loaded level?

Run a read-only scene inspection and check the reported level before relying on the actor inventory. If you need visual context, capture the viewport in the same graphical session.

### What should I do before stopping a managed Unreal session?

Check which level and assets have unsaved changes and save what you intend to keep. Stopping a managed session can close the editor and interrupt unsaved edits.

### How do I verify an asset is usable after import?

Open the returned asset in the target project’s Content Browser. Review import warnings, verify the asset type, and check that the intended materials or linked resources are present before placing it in a level.
