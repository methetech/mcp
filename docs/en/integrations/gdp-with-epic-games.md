# GDP with Epic Games

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/epic-games  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/epic-games](../../tr/integrations/gdp-with-epic-games.md)  
> **MCP `doc_id`:** `gdp-with-epic-games` · **Collection:** `integrations` · **Updated:** 2026-12-26

Find the Unreal Engine environment for your project and see which local editor workflows are available through GDP.

---

Find the Unreal Engine environment for your project and see which local editor workflows are available through GDP.

Inspect Unreal levels and assets from an approved local editor session.

## Connection Modes

- Local editor
- GDP Desktop policy

## INSPECT PROJECTS IN UNREAL EDITOR.

### Find the Unreal installation

Discover the editor and verify the intended .uproject on the selected device.

### Inspect levels and actors

Review the loaded level and actor inventory in the authorized editor.

### Review asset imports

Choose an approved source file and verify the resulting asset destination after import.

## Product and tool pages

- **Unreal Engine** (`gdp-with-epic-games-unreal-engine`): Inspect Unreal levels and assets from an approved local editor session. — https://mcp.methe.tech/gdp/with/epic-games/unreal-engine

> GDP is an independent integration. Unreal Engine is a trademark or registered trademark of Epic Games, Inc.

## Frequently Asked Questions

Using Unreal Engine with GDP.

### Which Epic Games product is supported here?

The guide covers local Unreal Engine 5 projects and the Unreal Editor Python workflow.

### What does the Python Editor Script Plugin do?

It provides the Unreal Editor Python environment GDP uses for supported editor operations.

### Do I link my Epic Games account to GDP?

The workflow uses a local Unreal Editor installation through GDP Desktop. Start by choosing the authorized device where Unreal and the project are available.

### There are several Unreal versions on my device. Which should I choose?

Check the engine association on the project’s .uproject file and compare it with the installations reported by discovery. Launch using the editor that matches the project.

### What is a safe first check for a new Unreal project?

Discover Unreal on the selected GDP device and confirm the project path and plugin requirements. Once the intended level is open, inspect its actor list and editor diagnostics.

### Who controls whether an editor script can run?

The local GDP workspace policy controls editor scripts. Use discovery to check which operations are available and review the intended project and effect before authorizing a script.
