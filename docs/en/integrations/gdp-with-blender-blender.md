# GDP with Blender

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/blender/blender  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/blender/blender](../../tr/integrations/gdp-with-blender-blender.md)  
> **MCP `doc_id`:** `gdp-with-blender-blender` · **Collection:** `integrations` · **Updated:** 2026-12-30

Open Blender on your connected GDP device, inspect scene state and capture the viewport. Review local script and asset export requests against the exact workspace and output path.

---

**Local scene inspection and asset export** — Open Blender on your connected GDP device, inspect scene state and capture the viewport. Review local script and asset export requests against the exact workspace and output path.

## Technical Connection Profile

- **Direction:** GDP Node → local Blender
- **Channel:** `Local Application Bridge`
- **Authentication:** Approved GDP device and repository
- **Authority:** Local application permissions and workspace path checks
- **Key GDP Tools:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`
- **Blender download:** https://www.blender.org/download/ (A supported local installation and a connected GDP device are required.)

## How It Works

### 1. Inspect the scene

Read the scene state and object hierarchy from the selected Blender session.

### 2. Capture visual evidence

Capture the viewport and compare it with the expected state before saving changes.

### 3. Review an asset export

Choose the output path and export preset. Use dry-run checks to review the requested asset export.

### 4. Verify the written output

Check the reported export result and output files in the approved workspace.

## Step-by-Step Setup

### 1. 1. Discover Blender

Use GDP to discover a supported Blender installation on the intended device and check policy readiness.

### 2. 2. Select the workspace and scene

Choose the approved repository and exact .blend path. Use an authorized application session to open it.

### 3. 3. Take a read-only snapshot

Read the scene hierarchy and request a viewport PNG to check that you opened the intended scene.

## Example Starter Prompts

- **Inspect a scene:** "In the authorized Blender session for [repository], inspect [scene] and capture a viewport PNG. Report the main objects. Make no edits."
- **Review an export:** "Dry-run the export from [scene] to [workspace-relative path] with [preset]. Report the target, warnings and checks before writing the asset."

## Cross-Tool Handoff Recipes

### Publish reviewed asset changes
- **Flow:** Blender export → Approved repository → GitHub
- Review the scene and exported files first, then select the exact paths for Git publication if needed.

### Review the project around the asset
- **Flow:** Blender snapshot → GDP checkpoint → Codex
- Record verified output paths and findings so the next code review can use those exact assets.

## Local Security & Authority Boundaries

- Blender runs on the connected GDP device. Scene edits, scripts and saves follow the device’s local application policy and workspace boundaries.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Blender Foundation.

## Frequently Asked Questions

Blender scenes, viewport evidence and local asset files.

### Does the scene open on my GDP device?

Yes. GDP connects to the supported Blender installation running on the selected device.

### Can I check a scene before editing?

Use scene inspection and a viewport PNG to confirm the hierarchy and visible state first.

### Can I preview an export before it writes files?

Use the export dry run with the target path and preset. Review its manifest and warnings before requesting the export.

### Where do exported files go?

They go to the requested repository-relative location inside the approved workspace.

### Can I capture the viewport after a script runs?

An authorized script can request an immediate viewport PNG with look_after. Check the capture and workspace changes before saving or publishing.
