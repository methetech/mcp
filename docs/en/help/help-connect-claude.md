# Connect Claude to GDP

> **Canonical Live Page:** https://methe.tech/help/gdp/connect-claude-to-gdp/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/claudeu-gdpye-baglamak/](../../tr/help/help-connect-claude.md)  
> **MCP `doc_id`:** `help-connect-claude` · **Collection:** `help` · **Updated:** 2026-12-25

Local GDP work does not require an account. Claude remote connectors use the public GDP MCP endpoint and link directly to your signed-in Windows, macOS, or Linux GDP node.

---

## Prepare your local GDP node

Start GDP on the **Windows**, **macOS**, or **Linux** computer that holds your repository and confirm the local Node daemon is running. Approve the intended Git repository—in **Inspect** on Windows, or through the native Menu Bar / System Tray, `gdp repo approve <path>`, or **[GDP Web](https://gdp.methe.tech)** on macOS and Linux. Local repository work does not require a Me the Tech account, while remote Claude access uses your signed-in account.

Claude's remote MCP connector reaches the server from Anthropic's service rather than your local loopback interface. Use the public HTTPS GDP endpoint `https://mcp.methe.tech/gdp/mcp`. Complete browser OAuth authorization with your Me the Tech account; if the authorization page offers **Continue in GDP Desktop** (or opens the `gdp://` handler on macOS/Linux), confirm the handoff so your local node binds cleanly.

## Add and authorize the Claude connector

Remote MCP custom connectors are available on Claude, Cowork, and Claude Desktop for Free, Pro, Max, Ultra, Team, and Enterprise plans. Free accounts are limited to one custom connector.

To add the connector to a Team or Enterprise organization, open **Organization settings → Connectors → Add → Custom → Web**. On Team, only Owners and Primary Owners can add custom connectors. On Enterprise, Owners, Primary Owners, and users with a custom role that includes **Manage access to Libraries** can add them. Once the organization connector is available, each member opens **Customize → Connectors** in Claude, finds **Git Diff Patcher**, and selects **Connect**.

For an individual Free, Pro, Max, or Ultra account, open **Customize → Connectors**, select **+ Add**, choose **Add custom connector**, then enter `Git Diff Patcher` and `https://mcp.methe.tech/gdp/mcp`. Complete the Me the Tech browser OAuth flow when prompted. See [Anthropic's remote MCP connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) for current plan and organization steps.

## Verify the Claude workspace

In the conversation, use the **+ menu → Connectors** to enable **Git Diff Patcher**. Refresh tool discovery if GDP tools are missing. List the available devices and workspaces, then select the exact GDP node and repository workspace. Begin with a read-only `git_status` check when available.

If the connector is authorized but your repository is missing, confirm GDP is running, signed in with the same Me the Tech account, and that the folder is approved. Verify incoming patches, working-tree diffs, and terminal results directly in GDP Desktop **Inspect** or **[GDP Web](https://gdp.methe.tech)**—connector authorization alone never proves a local change ran.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Add Claude using the single canonical endpoint `https://mcp.methe.tech/gdp/mcp` (Desktop handoff or account-linked OAuth), confirm allowed tools in Settings → **MCP Tools**, and inspect receipts in GDP Web **Gateway Activity** (swipe right).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Connect Claude to `https://mcp.methe.tech/gdp/mcp` with your macOS Menu Bar runtime Online, select your Mac node if you have multiple devices, and verify tool receipts in GDP Web **Gateway Activity**.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Connect Claude to `https://mcp.methe.tech/gdp/mcp` while your Linux `gdp-node` service is Online, then confirm exact node targeting and receipts in GDP Web **Gateway Activity**.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
