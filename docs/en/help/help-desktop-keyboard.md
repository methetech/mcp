# Navigate GDP Desktop with the keyboard

> **Canonical Live Page:** https://methe.tech/help/gdp/gdp-desktop-keyboard-shortcuts/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-desktop-klavye-kisayollari/](../../tr/help/help-desktop-keyboard.md)  
> **MCP `doc_id`:** `help-desktop-keyboard` · **Collection:** `help` · **Updated:** 2026-12-25

Keyboard shortcuts depend on focus. The installed build's F1 or Ctrl+/ shortcut guide is always authoritative.

---

## Open Desktop pages

In native Windows GDP Desktop, there are three primary sidebar pages: press **Alt+1** for **Home** (Workspaces, Account, Health & Diagnostics, and Updates), **Alt+2** for **Inspect**, and **Alt+3** for **Settings**. Press **F1** or **Ctrl+/** at any time to open the shortcut guide built into your installed version. Follow that guide if your build exposes additional bindings.

## Switch repository tabs and workspace layouts

**Ctrl+Tab** and **Ctrl+Shift+Tab** cycle through pages, or through open repository tabs when the Inspect tab bar was last focused and multiple repositories are open. Inside Inspect, **Ctrl+Page Up** and **Ctrl+Page Down** cycle repository tabs regardless of focus. When the repository tab bar is focused, **Left/Right Arrow** navigates tabs and **Delete** closes the focused tab after confirming you intend to remove it.

**Ctrl+K** opens the quick repository switcher in GDP Desktop (and opens the command palette in [GDP Web](https://gdp.methe.tech)). Inside Inspect, **Ctrl+1**, **Ctrl+2**, **Ctrl+3**, and **Ctrl+0** switch between workspace layout presets (balanced, code-focused, terminal-focused, and default reset). After switching repositories, confirm the active tab before applying changes or running checks.

## Toggle the sidebar, terminal, and settings controls

**Ctrl+B** smoothly collapses or expands the sidebar, and **F11** toggles borderless fullscreen. In the Inspect terminal, **Enter** runs the typed command, **Shift+Enter** inserts a newline, **Up/Down** browses command history, **Ctrl+R** runs reverse history search, **Tab** completes commands, **Ctrl+C** cancels or copies according to selection, **Ctrl+F** and **F3** search output, and **Ctrl+L** clears the visible lane without stopping running jobs.

In **Settings**, **Arrow** keys and **Delete** let you navigate and remove Allowed/Blocked command rule chips directly from the keyboard. Review the installed **F1** / **Ctrl+/** guide before using an unfamiliar shortcut, because several bindings depend on which pane holds focus.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
