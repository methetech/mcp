# Connect ChatGPT to GDP

> **Canonical Live Page:** https://methe.tech/help/gdp/connect-chatgpt-to-gdp/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/chatgptyi-gdpye-baglama/](../../tr/help/help-connect-chatgpt.md)  
> **MCP `doc_id`:** `help-connect-chatgpt` · **Collection:** `help` · **Updated:** 2026-12-25

Local GDP work needs no account. Remote ChatGPT access uses the official Git Diff Patcher plugin or a custom MCP server with OAuth 2.1 to reach your signed-in Windows, macOS, or Linux GDP node.

---

## Choose local use or account-linked access

GDP works locally without signing in, but remote ChatGPT access requires your local GDP node (Windows GDP Desktop, macOS Menu Bar app, or Linux GDP Node) to be signed in with the **same Me the Tech account** you authorize during ChatGPT OAuth. Approve the intended repository first—in **Inspect** on Windows, or via the Menu Bar, System Tray, `gdp repo approve`, or **[GDP Web](https://gdp.methe.tech)** on macOS and Linux.

Check device status in **Home → Health & Diagnostics** and **Home → Account** on Windows, or in the Menu Bar / System Tray on macOS and Linux. If you authorize ChatGPT in the browser while your local GDP app is still signed out, sign into the same Me the Tech account in GDP (or accept the `gdp://` browser handoff when offered) so your local node appears automatically in ChatGPT. See the [GDP with ChatGPT overview](https://mcp.methe.tech/gdp/with/openai/chatgpt) for workflows and cross-provider handoffs.

## Add and authorize the GDP MCP server

**Fastest path — Official ChatGPT Plugin:** Open the approved [Git Diff Patcher plugin in ChatGPT](https://chatgpt.com/apps/git-diff-patcher-bridge/asdk_app_6a11f8d088cc8191b6b6abf3eea51778), select **Connect**, and complete browser OAuth authorization with your Me the Tech account. Developer Mode is not required.

**Custom MCP server plugin (Business, Enterprise, and Edu):** Open **Plugins** in the ChatGPT web sidebar, select **+**, then choose **Add custom MCP server**. Enter the name `Git Diff Patcher` and the endpoint `https://mcp.methe.tech/gdp/mcp`. Configure the authentication method requested by the server, complete browser authorization, acknowledge the risk notice, and choose **Create as a plugin**. Inspect the discovered tools and descriptions before enabling the plugin in a conversation. See the [OpenAI guide to custom MCP servers](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) for the current interface.

Full custom MCP support is plan-dependent. Business, Enterprise, and Edu support full MCP capabilities on the web. In a Business workspace, only an administrator or owner can create and publish custom MCP server plugins; check **Workspace settings → Members** to confirm these roles. Enterprise and Edu admins and owners can create and test custom MCP connections. Admins can use RBAC to grant selected members the **Create plugins with MCPs** permission, but only admins and owners can publish. Pro accounts connecting custom MCP servers may receive read and fetch permissions rather than full write-capable MCP access.

For the retained custom-app publishing flow, an admin or owner selects the intended workspace in Admin Console, opens **Plugins → Manage Legacy Apps**, selects **Drafts**, and chooses **Publish**. After publication, workspace members can find the app in **Settings → Plugins**. If GDP is missing there, check that it was published to this workspace and that the member has access. Creating a personal connector is not the same as publishing an app to the workspace.

## Confirm the target and authority

Keep GDP running on the Windows, macOS, or Linux computer that owns the repository. Enable **Git Diff Patcher** for the conversation, refresh tool discovery if its tools are missing, list the available devices and workspaces, and select the exact GDP node and repository workspace. Start with a read-only repository status request when available.

Plugin or connector authorization and tool visibility do not select a repository or bypass local policy. Review incoming patches, working-tree diffs, and check output in GDP Desktop **Inspect** or **[GDP Web](https://gdp.methe.tech)** before treating any request as complete.

## Platform-Specific Notes (Windows, macOS & Linux)

### Windows (GDP Desktop + Node)

- Connect ChatGPT to `https://mcp.methe.tech/gdp/mcp` using either Me the Tech Account OAuth or direct `gdp://` Desktop handoff (even in Local Mode), and verify live calls in GDP Web **Gateway Activity** (swipe right).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Connect ChatGPT to `https://mcp.methe.tech/gdp/mcp` while your macOS Menu Bar runtime is Online, then audit every `list_repos`, `doctor_patch`, and `submit_patch` receipt in GDP Web **Gateway Activity**.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Connect ChatGPT to `https://mcp.methe.tech/gdp/mcp` with `gdp-node` online on Linux (`gdp status`), then confirm live tool routing and execution receipts in GDP Web **Gateway Activity**.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
