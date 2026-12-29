# GDP with Godot Foundation

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/godot  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/godot](../../tr/integrations/gdp-with-godot.md)  
> **MCP `doc_id`:** `gdp-with-godot` · **Collection:** `integrations` · **Updated:** 2026-12-30

Use the open-source Godot Engine with GDP on your device. Verify the project and editor before inspecting scenes or preparing exports.

---

Use the open-source Godot Engine with GDP on your device. Verify the project and editor before inspecting scenes or preparing exports.

Inspect Godot scenes and export an approved build using a project preset.

## Connection Modes

- Local editor
- GDP Desktop policy

## WORK WITH GODOT PROJECTS.

### Confirm the project

Match the editor installation to project.godot on the selected GDP device.

### Read scene trees

Inspect nodes, resources and diagnostics in the approved scene.

### Check imported assets

Verify that the intended resource imported into the approved project and can be loaded.

## Product and tool pages

- **Godot Engine** (`gdp-with-godot-godot-engine`): Inspect Godot scenes and export an approved build using a project preset. — https://mcp.methe.tech/gdp/with/godot/godot-engine

> Me the Tech uses the Godot name and logos under a permissive license granted by the Godot Foundation. GDP is an independent integration.

## Frequently Asked Questions

Using the Godot Engine editor with GDP.

### Which Godot installation should I use?

Use a supported Godot 4 installation on the GDP device and match the project requirements.

### Can I use Godot without a visible editor window?

Supported headless operations run without a window. Viewport capture needs a graphics-capable session.

### Do I need a Godot Foundation account?

You connect to the authorized GDP Desktop device with Godot Engine installed. Editor discovery uses the Godot installation and workspace on that device.

### Which folder should I open if I have multiple Godot games in a repository?

Find the project.godot file for the game you want to work on and identify that project within the approved workspace. Confirm the project and scene when you run inspection.

### Godot opens manually. Why can GDP not find it?

Make sure discovery is targeting the same device where you opened Godot. Check the installed version and discovery result for that device before requesting a session.

### What can I do before giving permission to write files?

Check the editor and project through discovery. In an authorized session, inspect the selected scene and review its nodes, resources and diagnostics with read-only operations.
