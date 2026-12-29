# GDP with Unity

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/unity  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/unity](../../tr/integrations/gdp-with-unity.md)  
> **MCP `doc_id`:** `gdp-with-unity` · **Collection:** `integrations` · **Updated:** 2026-12-30

Use GDP with the Unity installation on your own device. Start by matching the editor version to the selected project.

---

Use GDP with the Unity installation on your own device. Start by matching the editor version to the selected project.

Inspect Unity scenes, review viewport captures and run approved builds.

## Connection Modes

- Local editor
- GDP Desktop policy

## WORK WITH UNITY PROJECTS.

### Match the editor version

Discover the Unity installation that matches the project version.

### Inspect scene objects

Read the hierarchy and diagnostics of the selected scene.

### Capture the viewport

Use a graphics-capable session to verify what the editor shows.

## Product and tool pages

- **Unity Editor** (`gdp-with-unity-unity-editor`): Inspect Unity scenes, review viewport captures and run approved builds. — https://mcp.methe.tech/gdp/with/unity/unity-editor

> GDP is independent of Unity Technologies and its affiliates. Unity is a trademark or registered trademark of Unity Technologies or its affiliates in the U.S. and elsewhere.

## Frequently Asked Questions

Unity compatibility and setup.

### Which editor does GDP use?

Discover a supported Unity 2021.3 through Unity 6 installation that matches the project’s recorded version.

### Where does the editor run?

Unity runs on the connected GDP Desktop device where it is installed.

### What should I check before selecting a Unity project?

Choose the GDP device with the Unity installation and the approved workspace containing Assets and ProjectSettings. That is the project root the editor expects.

### Can I use this from an AI client on another computer?

A GDP-connected client can target the authorized device that has Unity and the project. Keep that device online and check that its editor bridge is available before starting.

### Unity is installed. Why does GDP still report a license issue?

Open Unity Hub on the device running Unity. Check that the local user is signed in and has an active Editor license, then rerun discovery or launch the editor again.

### What can I check before enabling editor changes?

Use inspect_local_app to discover the installation and check the selected project. With an authorized editor session you can also inspect the scene hierarchy and diagnostics using read-only operations.
