# FAQ: GDP integrations — AI clients, cloud, web, commerce and local applications

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile](../../tr/faq/faq-gdp-integrations.md)  
> **MCP `doc_id`:** `faq-gdp-integrations` · **Collection:** `faq` · **Updated:** 2026-12-26

257 page-specific answered questions across 37 source sections.

---

## GDP Ecosystem Hub

How GDP connects multiple AI providers, preserves Task and Lane continuity across sessions, supports bidirectional local agent control, and protects local machine authority.

### Why does GDP say "With" instead of only "AI clients"?

GDP supports inbound MCP access and policy-controlled outbound work through connected local nodes and authorized services. Discover local agents with external_agent: current session adapters include Codex, Antigravity, Claude Code, Gemini CLI and separately gated Ollama. OpenCode is a recognized schema option, not a verified execution adapter. Action readiness varies by runtime, installed node and policy.

### Does GDP work beyond AI clients?

The product registry also covers Cloudflare Pages, D1 and Workers; Google Cloud, Search Console, Analytics, PageSpeed Insights, Tag Manager, Merchant Center and Business Profile; GitHub, Azure Virtual Machines, WSL2, Ollama, Blender, Wix Sites, Unity Editor, Unreal Engine and Godot Engine. These are separate integration surfaces, not a claim of universal live access. Discover the enabled tools and verify the authorized target, supported operation and required permissions before acting.

### Is the same tool count available to every user?

No. The effective hosted MCP tools/list depends on account, exposure preset and session; local execution also depends on node capabilities and policy. Use inspect_server and inspect_authority when exposed, rather than treating a documented count as an entitlement.

### Can I start a task in ChatGPT and continue it in Codex, Claude, or Antigravity?

Yes. GDP organizes substantive work into Tasks, Lanes, and Segments. When you save a structured checkpoint with checkpoint_context (capturing goal, constraints, decisions, changed file paths, and next step), another authorized AI connected to the same account and workspace can call discover_contexts and resume_context to continue the same Lane.

### Does a saved GDP checkpoint automatically transfer write permissions to another AI?

No. A saved context carries structured knowledge and evidence pointers, not silent execution authority. Before any new AI mutates files or runs commands, GDP still verifies the selected device, approved repository, active branch, and your local GDP Desktop policy.

### Do I need to buy model tokens through Me the Tech?

No. Your existing OpenAI, Anthropic, and Google subscriptions stay completely yours with zero token markup. GDP Cloud plans only govern hosted MCP Gateway capacity, registered computers, concurrent active jobs, and queue priority.

### Can I use GDP for free without creating an account?

Yes. GDP Free ($0/month) supports local repository inspection, Patch Doctor, and local policy enforcement in GDP Desktop without a Me the Tech account. Account-linked hosted access unlocks remote MCP gateway continuity, multi-device routing, and cloud capacity tiers.

### What is the single MCP endpoint URL for all supported providers?

All hosted MCP integrations share one public HTTPS endpoint: https://mcp.methe.tech/gdp/mcp. Authentication uses OAuth 2.1 in your browser so you never paste static machine tokens into third-party chats.

### Can multiple AI agents work on the same repository without overwriting each other?

GDP provides workspace coordination, file-scope visibility, and chronicle logs (inspect_workspace_coordination, inspect_workspace_chronicle) alongside Patch Doctor preimage checks so parallel or sequential agents can see active claims and avoid clobbering uncommitted work.

### Does GDP support local LLMs?

Yes. GDP v1.0.3.0 introduced local LLM inference. The local_model broker discovers and runs installed Ollama models when permitted by local policy; model output is data, not execution authority. Multi-turn Ollama agent sessions via external_agent are gated separately.

### Which operating system runs GDP Desktop?

GDP supports Windows 10 (build 19041+) and Windows 11 with native GDP Desktop, macOS Apple Silicon (macOS 13+) with GDP Node and Menu Bar, and Linux x86_64 with GDP Node and system tray. On macOS and Linux, use GDP Web with the native node and gdp CLI for visual workbench functionality. Remote clients can target authorized online nodes; platform, runtime and local policy govern available capabilities.

### How does GDP prevent an AI from silently committing or pushing code?

GDP separates repository reading, patch staging, local verification checks, and Git publication into distinct stages. Even after a patch passes tests, Git commit and push remain explicit separate actions governed by GDP Desktop’s local authority.

### What happens if an AI hits a rate limit or context compaction mid-task?

Instead of losing progress or guessing what finished, GDP records durable operation receipts and checkpoints. You can inspect exact operation outcomes with inspect_operation or verify_operation and resume the next step in a fresh session or a different provider.

### Is Me the Tech affiliated with OpenAI, Anthropic, or Google?

No. Git Diff Patcher (GDP) is an independent product built by Me the Tech. It integrates through standard protocols such as MCP, OAuth 2.1, and local agent runtimes while keeping you free from vendor lock-in.

## OpenAI — provider

Answers on connecting ChatGPT and OpenAI Codex to GDP, official Plugin vs. custom MCP setup, plan compatibility, and handing off work beyond OpenAI.

### How do ChatGPT and Codex complement each other inside GDP?

ChatGPT excels at remote planning, mobile triage, architecture discussion, and reviewing verified diffs from anywhere. Codex excels at fast local branch implementation and test iterations. GDP connects both through the exact same Task, Lane, and local policy.

### Does GDP have an official approved ChatGPT Plugin?

Yes. Git Diff Patcher is live in ChatGPT Plugins and connects directly to https://mcp.methe.tech/gdp/mcp over OAuth 2.1. Eligible Business, Enterprise, and Edu workspaces can also add it as a custom MCP server.

### Do I need Developer Mode enabled in ChatGPT to use GDP?

No. Neither the approved ChatGPT Plugin nor the standard custom MCP server plugin flow requires turning on Developer Mode.

### Can ChatGPT Free or Plus accounts use GDP?

Access depends on OpenAI’s current plugin and MCP eligibility per plan. Full custom MCP write capabilities on web are currently plan-dependent (such as Business, Enterprise, and Edu), while the live ChatGPT Plugin provides the smoothest entry path where ChatGPT Apps/Plugins are enabled.

### Can GDP orchestrate my local Codex CLI or app sessions?

Yes. When your account-linked connection exposes external_agent and Codex is installed and qualified on your Windows machine, GDP Desktop can discover, launch, observe, and message bounded local Codex sessions under your explicit permission policy.

### What happens if I start a refactor in ChatGPT and switch to Codex?

Ask ChatGPT to save a structured checkpoint using checkpoint_context with affected file paths and next steps. Open Codex, call inspect_task_context and resume_context, and Codex immediately inherits the verified mission state.

### Can I hand off a Codex branch to Claude or Antigravity for a second review?

Yes. GDP checkpoints and proof receipts are completely provider-neutral. You can finish an implementation in Codex and immediately have Claude, Claude Code, Gemini, or Antigravity audit the diff and check runs.

### Does GDP see or store my OpenAI API key or ChatGPT password?

Never. Your OpenAI authentication stays strictly inside OpenAI’s apps and CLI. GDP only handles its own OAuth 2.1 session and local GDP Desktop authorization.

### Can Codex bypass GDP Desktop’s blocked commands or Emergency Pause?

No. Any action executed through GDP Desktop or coordinated via external_agent obeys your approved repository boundaries, blocked-command rules, and Emergency Pause.

### Why does GDP require separate Git publication even after Codex tests pass?

Because passing a test check and publishing commits to a remote branch are separate risk boundaries. GDP keeps Git commit and push under explicit local Desktop authority so nothing ships silently.

## Anthropic — provider

Answers on connecting Claude and Claude Code to GDP, remote MCP connector permissions, local external_agent orchestration, and cross-provider handoffs.

### How do Claude and Claude Code work together through GDP?

Claude handles architectural reasoning, design specs, and independent code review from web or Claude Desktop, while Claude Code executes rapid terminal edits and test suites locally. GDP ties both together on one Task and Lane with verifiable receipts.

### Which Claude plans support connecting GDP over remote MCP?

Remote MCP custom connectors are available on Claude, Cowork, and Claude Desktop across Free, Pro, Max, Ultra, Team, and Enterprise plans (with Free accounts limited to one custom connector and Team/Enterprise connectors managed by organization admins).

### How does Claude reach my Windows repository if Claude runs in Anthropic’s cloud?

Claude connects over HTTPS to GDP’s managed MCP gateway at https://mcp.methe.tech/gdp/mcp. Your local Windows GDP Desktop maintains an outbound authenticated link to the gateway — you never open inbound firewall ports.

### Why pair Claude Code with GDP if Claude Code already edits files locally?

Because GDP adds cross-provider continuity (hand off to ChatGPT, Codex, Gemini, or Antigravity), multi-agent workspace collision guards, Patch Doctor rollback history, remote monitoring via GDP Web, and separate Git publication gates.

### Can I launch or observe a local Claude Code session from ChatGPT or Claude web?

Yes, when your account-linked connection exposes external_agent and Claude Code is installed and qualified on your authorized Windows machine. Every message uses explicit session_id, runtime generation, and idempotency guards.

### What if a long Claude or Claude Code session hits compaction or usage limits?

Before switching chats or providers, save a bounded GDP checkpoint via checkpoint_context. A fresh Claude session — or Codex, Gemini, or Antigravity — can resume the exact goals, invariants, and evidence pointers.

### Can Claude Desktop and Claude Code share the same approved repository safely?

Yes. GDP Desktop enforces repository boundaries and exposes workspace coordination state so concurrent or sequential sessions stay aware of active scopes and uncommitted changes.

### Does GDP charge extra for Anthropic token usage?

No. Your Claude subscription or Anthropic API billing stays entirely between you and Anthropic with zero markup from Me the Tech.

### Can an organization publish GDP once for all Claude Team or Enterprise members?

Yes. Organization Owners, Primary Owners, or authorized Library managers add https://mcp.methe.tech/gdp/mcp under Organization settings → Connectors → Add → Custom → Web, after which members connect with their own Me the Tech OAuth authorization.

### Does authorizing the Claude connector automatically give Claude write access?

No. Connector authorization only establishes authenticated MCP access. Every repository still requires explicit approval in GDP Desktop Inspect and obeys your chosen local policy mode.

## Google — provider

Answers on using Gemini, Antigravity, Google Cloud, web measurement and commerce products with GDP.

### Which Google products can I use through GDP?

The Google guides cover Gemini, Antigravity, Google Cloud, Search Console, Google Analytics, PageSpeed Insights, Tag Manager, Merchant Center, and Business Profile. Resource access depends on the connection and permissions for that product.

### Can I use one URL to check search, analytics and performance together?

Yes. Use audit_url_full for PageSpeed and CrUX. Include a connected Search Console property and GA4 property ID to enrich the same review with available search and traffic data.

### Which connection should I use for Google Cloud?

Use an approved Google Cloud connection on an online GDP Node for the intended project. Search Console, Analytics and commerce use the relevant Google product authorization.

### How do Gemini and Antigravity fit together in a GDP workflow?

Gemini excels at wide-context repository analysis, tracing cross-file dependencies, and synthesizing logs. Antigravity excels at IDE and CLI execution with multi-step tool use. GDP connects both via structured file packs, shared checkpoints, and local verification.

### How do I connect Antigravity IDE or CLI to GDP?

Install the public GDP plugin with agy plugin install https://github.com/methetech/gdp-agy and sign in through browser OAuth (PKCE). Manual MCP configuration uses https://mcp.methe.tech/gdp/mcp. Hosted account continuity can work without an online device; local repository work requires an authorized online GDP Desktop or GDP Node and applicable local policy.

### Does GDP replace Antigravity’s native file and terminal tools?

No. In a verified local workspace, Antigravity continues using its fast native editor and terminal tools while GDP serves as the shared control plane for continuity checkpoints, Agora workspace coordination, proof verification, multi-node routing, and gated Git publication.

### Can GDP orchestrate local Antigravity or Gemini CLI sessions via external_agent?

Yes. GDP Desktop can describe and coordinate installed, qualified Antigravity and Gemini CLI runtimes under your local permission mode, with explicit session IDs, event cursors, and Emergency Pause.

### How does GDP help Gemini read large repositories cleanly?

Tools like suggest_file_pack, search_repo, and read_files assemble targeted, current repository context directly from your approved machine instead of relying on stale manual uploads.

### Can I start a project in Antigravity and hand off a slice to Codex or Claude Code?

Yes. Record your verified progress and exact file scope with checkpoint_context, check workspace coordination claims, and let Codex or Claude Code resume the exact same GDP Lane cleanly.

### Can Antigravity control a different Windows computer through GDP?

Yes. With multi-node routing (list_gdp_nodes, select_gdp_node, get_selected_gdp_node), Antigravity can target another authorized online GDP Desktop or GDP Node on your account, including Windows, macOS and Linux, without hardcoding private IPs or opening SSH ports. Available operations depend on the target capability and local policy.

### Does GDP resell Google AI or Gemini quotas?

No. Your Google, Gemini, and Antigravity plans remain completely separate from GDP with zero token markup.

### What protects uncommitted changes when multiple Antigravity agents run in parallel?

GDP’s workspace coordination, Agora chronicle, and Patch Doctor preimage checks make active scopes visible and prevent silent overwrites of concurrent local work.

### Can I connect from Antigravity on macOS or Linux?

Yes. Install the public plugin or connect through https://mcp.methe.tech/gdp/mcp. Authorized online targets include Windows GDP Desktop (Windows 10 build 19041+ or Windows 11), macOS GDP Node (Apple Silicon, macOS 13+) and Linux GDP Node (x86_64). macOS and Linux pair GDP Node and the gdp CLI with GDP Web for visual review. Verify runtime capability and local policy before executing work.

## Microsoft — provider

Microsoft products you can use with GDP.

### Which Microsoft products can I use through GDP?

Use GitHub to publish reviewed changes, Azure Virtual Machines for authorized target operations, and WSL2 for scoped checks on a Windows GDP device.

### Who authorizes Azure VM operations?

A human operator must approve the specific plan before execution. The Azure connection also needs permission for the target.

### Does a WSL2 grant apply to all repositories?

The grant belongs to a specific approved repository, distribution and non-root user.

### Whose permissions control a push?

GDP checks the repository’s local publication policy. GitHub checks whether the local Git credentials can write to the target remote and branch.

### How do I confirm the publication?

Read the GDP publication receipt and compare its verified remote HEAD with your intended commit.

## Cloudflare — provider

Cloudflare access and approval in GDP.

### Which Cloudflare products can I use with GDP?

The integration supports Pages, D1, Workers, R2, KV and selected zone, DNS, cache, security and analytics operations. Availability depends on the permissions of your connection.

### Can I connect with read-only permissions?

Yes. Choose read permissions for the Cloudflare products you want to inspect. If you later need to make changes, review and authorize the additional permissions for those operations.

### How do I know the OAuth connection is ready?

After granting access in your browser, check the connection status for the same GDP Node. Once the connection is active, use it to list a resource you expect to see in that Cloudflare account.

### Can I use more than one Cloudflare account?

Yes. List the connections on your GDP Node and select the connection ID for the intended account. If there is only one active Cloudflare Platform connection, GDP can choose it automatically for read operations. Change previews require the connection ID.

### When is local approval required?

Production changes follow exact local SHA-256 approval or your configured Safe Cloud Autopilot lease on the GDP device; destructive and apex/MX/NS DNS actions always require explicit human approval.

### Does a preview change Cloudflare?

A preview records the operation to review. Applying the matching request is a separate action.

### What if I change the target after reviewing a preview?

Generate a new preview for the updated request. The apply call uses the request ID and exact SHA-256 from its matching preview, and any required local approval applies to that exact change.

### What should I check if an operation stops responding?

Look up the change receipt using the original request ID, then read the target resource again to see what Cloudflare reports. Use both results to decide whether any work remains before sending another request.

### Can I purge the cache for selected URLs?

Yes. Preview a URL-scoped purge by supplying the Cloudflare zone and the exact URLs. Review that list before applying the request.

## Ollama Inc. — provider

Using Ollama from GDP.

### Which Ollama installation does GDP use?

GDP uses the local service on your selected device. The Ollama guide explains how to check the installed models and choose an inference mode.

### How do I start with one model?

List the installed models, select the exact tag and try a small request in an approved repository.

## Blender Foundation — provider

Using Blender from GDP.

### Which Blender session does GDP use?

Choose the connected device and approved workspace. The Blender guide shows how to inspect that scene and capture its viewport.

### What should I check before exporting?

Review the output path, preset and warnings from the dry run before requesting the export.

## Wix — provider

Wix and GDP connection questions.

### Does Wix require GDP Desktop?

Wix uses the hosted GDP Gateway and an authorized Wix connection. A local device is optional.

### Which sites can I connect?

Use the sites your Wix account authorizes and select the intended site by ID.

### Where do I authorize my Wix account?

Start the connection from your GDP-enabled client and open the Wix authorization link in your browser. Sign in there and check the account before granting access.

### Why is a site missing from the list?

Check the Wix connection status and the account you authorized. Verify that the same account can open the site in Wix, then list sites again and look for its exact site ID.

### Can I work on several sites from one connection?

Yes, when the connected Wix account can access those sites. Confirm the site ID each time you switch and review the site name before approving a change.

### How do I switch Wix accounts in GDP?

Disconnect the current Wix connection through manage_wix, then start a new connection. Select the intended Wix account in the browser and check the site list after authorization.

## Unity — provider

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

## Epic Games — provider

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

## Godot Foundation — provider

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

## Pages — product / tool

Pages deployments and bindings in GDP.

### How do I verify that a release is serving?

Read the change receipt and query the deployment again. Check the expected URL separately to verify what users receive.

### Can I inspect a D1 database alongside Pages?

Yes. Give the Pages project name and D1 database ID to the project audit.

### Can I change a binding only in preview?

Yes. Specify the preview environment when preparing a binding change, then verify that same environment after applying it. GDP supports bindings to D1, R2 and KV, as well as plain-text environment variables.

### Can GDP show the values of Pages secrets?

Project inspection shows the names of secret variables so you can verify their configuration. Cloudflare keeps the values hidden.

### What do I need to retry or roll back a deployment?

For a retry, specify the Pages project and the deployment ID to retry. For a rollback, select the deployment ID you want to return to. After applying the matching preview, check which deployment is serving.

### Can I attach a custom domain through GDP?

Yes. Preview the custom domain on the selected Pages project. After applying the change, check its status in the project’s domain list and test the address.

## D1 — product / tool

D1 migration and recovery workflows in GDP.

### Where do migration files come from?

GDP reads the ordered SQL files you select from an approved repository on the target node.

### What does a recovery preview identify?

It identifies the target database and the exact Time Travel bookmark for review before applying the restore.

### Can I inspect one table without changing the database?

Yes. Specify the database ID and the exact table name. GDP can show columns, indexes and foreign keys through schema inspection.

### How do I find which SQL migrations are still pending?

Inspect the migration history for the database. Give GDP the approved repository and migration directory so it can compare the recorded migrations with the SQL files.

### Can I find a Time Travel bookmark for a specific time?

Yes. Give GDP the database ID and an ISO 8601 timestamp. Review the bookmark Cloudflare returns before using it in a restore preview.

### How do I check an interrupted migration?

Look up the original change receipt and request a read-only reconciliation if the migration was interrupted or applied without confirmation. GDP checks the migration ledger, schema counts and Time Travel bookmark before you decide how to proceed.

## Workers — product / tool

Worker versions, routes and storage in GDP.

### Does uploading a version activate it?

GDP exposes upload and activation as separate operations. The activation preview identifies the exact version to deploy.

### What can I inspect in R2 and KV?

GDP can list R2 buckets and objects and KV namespaces and keys. The available resources depend on your scoped Cloudflare connection.

### What do I need to upload a Worker version?

Give GDP the Worker name, the approved repository, the path to the built ESM bundle in that repository and its expected SHA-256. The upload preview is tied to that bundle.

### How do I check which Worker handles a route?

List Worker routes for the Cloudflare zone ID and find the matching route pattern. Compare the attached Worker with its deployment information, then check the actual URL if you want to verify what is serving.

### What do I need to change a Worker route?

Preview the change with the Cloudflare zone ID, the route pattern and the target Worker name. Check the route list and the actual URL after applying the change.

### Which storage changes can I preview?

With the necessary permissions, you can preview creating an R2 bucket, creating a KV namespace, or writing or deleting a specific KV key. A KV write can include an expiration period.

## Google Cloud — product / tool

Google Cloud connections, VM changes and verification in GDP.

### Which connection do I use?

Select the approved Google Cloud connection on the online GDP Node for the intended project.

### Can I inspect VMs without changing them?

Yes. List instances through the approved connection and read their reported zone and status.

### Which VM changes can I preview?

The GDP Compute Engine workflow supports previews for creating, starting and stopping an instance.

### Does billing linkage tell me what a VM will cost?

The read shows the project’s billing linkage. Check current cost, credits and quotas separately for the intended machine and region.

### How do I verify a VM change?

Read the change receipt and query the same instance in Compute Engine again.

## Search Console — product / tool

Search properties, URL inspection and sitemaps.

### Why is my property missing?

Check which Google account GDP is connected to and confirm that it can see the property in Search Console.

### Which URL should I inspect?

Use the exact URL you want diagnosed and the Search Console property that covers it.

### Can I see the canonical URL chosen by Google?

Read the URL Inspection result for Google’s reported canonical when it is available.

### Why does a report only include some rows?

Check the filters, dimensions and requested row limit. Use narrower date or page criteria for a focused follow-up.

### Can I submit a sitemap through GDP?

Yes. Preview the exact sitemap URL and target property, then apply the approved request and recheck the sitemap list.

## Google Analytics — product / tool

GA4 properties, report scope and realtime.

### Which identifier do I give GDP?

Give GDP the GA4 property ID for the site or app whose reports you want to read.

### Can I read one page only?

Yes. Use the page-path filter and confirm whether it targets an exact path or a group of paths.

### When should I use realtime?

Use it to observe recent activity in the selected property, for example during a controlled tracking check.

### How do I compare two reports?

Align the property, dates, page filters and metric definitions. Check the returned row cap and any reported sampling information.

### Can I change my tracking from this workflow?

The Analytics workflow reads reports. For tag changes, use the authorized Tag Manager workspace or the relevant site configuration.

## PageSpeed Insights — product / tool

Lab results, real-user data and scope.

### Do I need to connect a Google account?

A public URL is enough for the PageSpeed and CrUX workflow. Private Search Console or GA4 enrichment uses an authorized connection.

### Why are Lighthouse and CrUX different?

Lighthouse runs a lab measurement. CrUX aggregates available real-user observations over time.

### Why is there no field data for my URL?

Check the scope and coverage in the result. CrUX may have data for the overall origin or no eligible field data for the requested scope.

### Can I compare mobile and desktop?

Run each strategy against the same URL and keep the device and field-data scope visible in the comparison.

### How do I check a performance fix?

Measure the published URL again with matching lab settings and track field results as they become available.

## Tag Manager — product / tool

GTM accounts, workspaces and live publication.

### Which workspace am I inspecting?

Match the Google account, container ID and workspace ID to the intended environment before reviewing tags.

### Can I inventory triggers and variables?

Yes. Inspect the selected workspace to read its tags, triggers and variables.

### Does updating a workspace publish live code?

Workspace edits and version publishing are separate operations. Use the live publish preview and its explicit confirmation to release a version.

### What should I verify in the publish preview?

Verify the exact container and version you intend to release and review what that version contains.

### How do I check whether an event is collected?

Test the tag under controlled conditions and observe recent activity in the destination measurement property.

## Merchant Center — product / tool

Merchant accounts, item disapprovals and catalog changes.

### Can I see why a product was disapproved?

Yes. Audit disapprovals for the Merchant account, then review the issue Google reports against the exact product.

### Does the audit inspect the whole catalog?

The result is bounded. Check how many products were scanned before drawing conclusions about the entire account.

### What data source do I use for a product update?

Use the exact Merchant API data source for the affected product and verify it in the change preview.

### Can I review a promotion?

List promotions visible to the account. Preview a supported promotion change with its exact target before applying it.

### How do I check that an item issue cleared?

Read the item and its current diagnostics again. Review the new status reported by Google for the original issue.

## Business Profile — product / tool

Location access, reviews and public updates.

### Why is a location missing?

Check the authorized Google account, the listing’s access permissions and whether Business Profile API access is available to the connection.

### Can I find reviews that need a reply?

Yes. Read the reviews for the selected location and request the unreplied-only filter.

### Will a reply preview publish the text?

The preview shows the target review and reply text. Publishing requires applying the matching approved request.

### Can I update opening hours?

Yes, with the required permissions. Preview the exact location and new hours, then check the displayed result after applying the update.

### How do I compare local performance?

Choose the same location, date range and metrics for each comparison. Review the coverage returned by Google.

## GitHub — product / tool

Review and verification for GitHub publishing in GDP.

### Can I publish just a few files?

Yes. Request selective publication with the exact repository-relative paths or an already applied GDP patch ID.

### Can GDP create a GitHub repository?

A supported node can create a remote when the repository has no origin. The operation requires local authorization and defaults to a private GitHub repository.

### Can I publish a commit I already made?

Yes. Use the existing-commit publication request with the intended branch, remote and full expected commit SHA.

### How do I know the push reached GitHub?

Inspect the publication receipt and compare the verified remote HEAD with the expected commit.

### What if the request times out?

Check the existing publication receipt and current remote HEAD before creating another request.

## Azure Virtual Machines — product / tool

Azure VM targets, approvals and execution records.

### Which VMs can I inspect?

Targets registered for the authorized Azure connection and visible to the current GDP session.

### Who approves execution?

A human operator approves the specific operation. An agent can request approval.

### How do I verify an execution?

Read the recorded target, status and available output using the execution ID.

### What if the result is still uncertain?

Check the existing execution record and resolve its result before retrying.

## WSL2 — product / tool

Repository-scoped WSL2 checks on Windows.

### What does a WSL2 grant cover?

An approved repository, a distribution, a non-root user and a set of permitted operations.

### Who manages the grant?

The operator of the Windows GDP device manages the grant locally.

### How do I verify the backend?

Check the result record for host_wsl_broker_v1 and read the exit code.

### Which scripts can I use?

Reviewed scripts inside the approved repository, when explicitly listed in the grant.

## Ollama — product / tool

Local models, batch jobs and result visibility.

### Where does the model run?

On the device where GDP connects to the local Ollama service. Start by verifying that the installed model is local.

### Can GDP install a missing model?

Install models in Ollama on the device, then use GDP to discover their tags and run inference.

### What can leave the device?

The local policy can allow metadata only, local artifact output, or masked text in a remote reply.

### How do I resume a batch?

Keep the job ID. Inspect its progress and use the resume operation for an eligible checkpointed job.

### How do I keep the model version consistent?

Discover the installed tag and its digest, then supply the expected digest when starting an inference that must use that model revision.

## Blender — product / tool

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

## Wix Sites — product / tool

Inspecting and changing authorized Wix sites.

### What can a site audit read?

The bounded overview reads selected pages, products, orders and CMS collections for the authorized site.

### Does a preview publish my site?

A preview leaves the site unchanged. Publishing requires the matching approval hash and explicit publishing confirmation.

### How many records does a site audit return?

You can request a sample of 1 to 25 items per inspected resource group. The overview is a starting point. Use a targeted resource read when you need details about a particular collection, product or order.

### Can GDP rewrite my page layout in Wix Editor?

This connection supports updates to specific fields such as store products, CMS items and SEO settings. Use Wix Editor or Wix Studio for visual layout changes.

### Can I change the status of a Wix order?

Orders are available for inspection. Handle fulfillment, refunds and other order changes in Wix’s order management tools.

### What if I change the text after approving a preview?

Create a new preview for the revised text or target. The approval hash is tied to the exact change you reviewed, so use the hash from the new preview when applying it.

### Does importing an image place it on a page?

The approved image import adds an asset to Wix Media Manager. Check it there, then use it in the intended page or content through the appropriate Wix workflow.

### How can I check that a publish reached visitors?

After the publish result is returned, open the public page URL and check the changed content. Use the public page when comparing what visitors see with what you approved.

## Unity Editor — product / tool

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

## Unreal Engine — product / tool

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

## Godot Engine — product / tool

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

## ChatGPT — product / tool

Practical answers on the official ChatGPT Plugin, custom MCP setup, OAuth sign-in, plan limits, and safe local repository control.

### Should I use the official ChatGPT Plugin or Add custom MCP server?

Start with the official approved Git Diff Patcher plugin in ChatGPT Plugins whenever available — it points directly to https://mcp.methe.tech/gdp/mcp with zero manual configuration. On Business, Enterprise, or Edu workspaces that manage private apps, admins can also configure the same endpoint via Add custom MCP server.

### Why does ChatGPT say GDP is not connected even after I authorized?

OAuth links your ChatGPT account to the GDP gateway, but repository work requires GDP Desktop to be running online on your Windows PC with at least one repository opened and approved in Inspect. Refresh tool discovery in ChatGPT if tools appear stale.

### Can ChatGPT read my entire hard drive?

No. ChatGPT can only interact with repositories you explicitly opened and approved inside GDP Desktop Inspect. All other folders on your machine remain invisible and inaccessible.

### How does ChatGPT apply code changes safely without breaking files?

ChatGPT submits structured patches through submit_patch and doctor_patch. Patch Doctor checks preimages and hunk context before writing, and GDP Desktop records rollback history for every applied change.

### Can I approve every single patch from ChatGPT manually?

Yes. Set GDP Desktop to Approval mode so every incoming patch and terminal check waits for your explicit review in Inspect before touching disk.

### Can I use ChatGPT on my phone while my Windows PC runs GDP Desktop?

Yes. As long as your Windows GDP Desktop node stays online and your chosen policy permits the requested action (such as read-only inspection or AFK-scoped checks), you can inspect repos and queue tasks from ChatGPT mobile.

### Why did my ChatGPT Pro account only get read/fetch MCP tools?

OpenAI currently ties full write-capable custom MCP server permissions to eligible workspace plans (such as Business, Enterprise, and Edu). Check OpenAI’s current custom MCP plan matrix or use the approved ChatGPT Plugin flow where enabled.

### How do I move a ChatGPT session to Codex or Antigravity?

Ask ChatGPT to call checkpoint_context with the current goal, verified changes, and next step. Then open Codex or Antigravity and call resume_context on the same repository.

### Does GDP send my repository source code to train OpenAI models?

GDP only returns the exact files or diffs requested by your active tool calls inside your own ChatGPT session. Data retention and training settings follow your own OpenAI account or workspace privacy policy.

### How do I revoke ChatGPT’s access to my machine?

You can revoke connected sessions anytime from your Me the Tech profile or GDP Desktop Connections, or pause local execution instantly with Emergency Pause in GDP Desktop.

## Codex — product / tool

Questions on connecting Codex to GDP MCP, orchestrating local Codex sessions via external_agent, workspace claims, and cross-provider handoffs.

### What are the two ways Codex works with GDP?

Inbound: Codex connects to https://mcp.methe.tech/gdp/mcp as an MCP client to read checkpoints, coordinate workspace claims, and prove patches. Outbound: GDP Desktop can also discover and orchestrate local Codex sessions through external_agent when triggered from another AI.

### Why does Codex sometimes show "Your AI App" during OAuth if misconfigured?

Always connect Codex using standard OAuth MCP discovery against https://mcp.methe.tech/gdp/mcp. GDP’s OAuth gateway recognizes Codex client metadata directly so your authorization screen clearly identifies Codex before you approve.

### How does GDP prevent Codex from clobbering uncommitted edits from my IDE?

Codex can call inspect_workspace_coordination and inspect_workspace_chronicle before editing, and GDP Desktop surfaces every modified file in Inspect with rollback history and selective Git publication.

### Is a completed Codex turn automatically considered verified by GDP?

No. In GDP’s contract, turn_complete is never proof of task success. Always verify real git diffs, check runs, and exit codes through GDP before marking a Task complete or publishing.

### How does GDP protect against duplicate tasks if a Codex request times out?

external_agent dispatches carry an explicit idempotency_key, target session_id, and expected_runtime_generation. If a caller times out, GDP reconciles the live operation instead of blindly re-running a duplicate write.

### Can Codex resume a mission started in Claude or Antigravity?

Yes. Because GDP stores checkpoints in a provider-neutral Task/Lane ledger, Codex can call discover_contexts and resume_context to pick up verified work started in Claude, ChatGPT, Gemini, or Antigravity.

### Can I limit Codex to read-only inspection or one repository?

Yes. GDP Desktop enforces per-repository approval and explicit external-agent permission modes (per-action approval, selected repository only, or all approved repositories).

### Does GDP replace my local Codex CLI installation?

No. Codex stays installed and authenticated locally under your own OpenAI account. GDP coordinates continuity, proof, and local policy around it.

### How do I inspect what Codex changed before committing?

Open the repository tab in GDP Desktop Inspect to review clean file diffs, verify check run outputs, edit hunks if needed, and selectively stage only the exact paths you intend to publish.

### Can I pause an active Codex external_agent session immediately?

Yes. You can cancel a running turn cleanly through GDP or trigger Emergency Pause in GDP Desktop to halt local agent work immediately.

## Claude — product / tool

Answers on connecting Claude and Claude Desktop to GDP over remote MCP, organization connectors, local approval boundaries, and cross-provider handoffs.

### How do I add GDP to Claude web or Claude Desktop?

Open Customize → Connectors → + Add → Add custom connector, name it Git Diff Patcher, enter https://mcp.methe.tech/gdp/mcp, and complete browser OAuth with your Me the Tech account.

### Does Claude Free work with GDP’s remote MCP connector?

Yes. Anthropic supports remote custom MCP connectors on Free, Pro, Max, Ultra, Team, and Enterprise plans, with Free accounts limited to one custom connector.

### Why are GDP tools missing in my Claude conversation after connecting?

Open the + menu → Connectors inside that specific conversation and toggle Git Diff Patcher on. If tools still look outdated, refresh tool discovery and verify that GDP Desktop is running online.

### Can Claude apply edits directly without my review?

Only if you explicitly configure a permissive local policy mode in GDP Desktop. In Approval mode, every patch and check proposed by Claude waits for your manual review in Inspect.

### How do Team and Enterprise admins deploy GDP for their workspace?

Owners, Primary Owners, or admins with Manage access to Libraries add https://mcp.methe.tech/gdp/mcp under Organization settings → Connectors → Add → Custom → Web. Each member then authorizes their own Me the Tech account and local Desktop nodes.

### Can Claude verify patches created by Codex or Antigravity?

Yes. That is one of GDP’s strongest patterns: let an implementation agent build and test locally, then have Claude inspect the live diff, proof receipts, and check outputs on the same GDP Lane.

### How do I hand off a Claude design conversation to Claude Code?

Ask Claude to save a structured checkpoint with checkpoint_context (including invariants, file paths, and next steps), then open Claude Code and call resume_context.

### Does Claude need local network access to my Windows computer?

No. Claude talks exclusively to https://mcp.methe.tech/gdp/mcp over HTTPS, and GDP Desktop pulls approved jobs over its own encrypted outbound connection.

### What happens if my PC goes to sleep while Claude is waiting for a check?

GDP never fakes completion. The operation explicitly reports pending or node unavailable, and once your machine is back online you can inspect the exact receipt before deciding whether to retry.

### Can I link multiple Windows machines to one Claude connector?

Yes. On multi-computer GDP plans, you link each GDP Desktop device to your Me the Tech account and pick the exact target device with list_gdp_nodes and select_gdp_node inside Claude.

## Claude Code — product / tool

Answers on connecting Claude Code to GDP MCP, external_agent coordination, avoiding merge collisions, and preserving checkpoints across compactions.

### How do I add GDP’s hosted MCP server to Claude Code?

Register https://mcp.methe.tech/gdp/mcp as an HTTP MCP server in Claude Code (for example via claude mcp add --transport http gdp https://mcp.methe.tech/gdp/mcp) and complete OAuth sign-in in your browser.

### Why use GDP with Claude Code when Claude Code already has local terminal access?

GDP gives Claude Code persistent cross-provider Task/Lane checkpoints, multi-agent collision guards, remote visibility via GDP Web, Patch Doctor rollback snapshots, and explicit Git publication separation.

### Can ChatGPT or Claude web kick off a local Claude Code task through GDP?

Yes. When external_agent is available and Claude Code is installed and qualified on your Windows node, a remote AI can discover, create, observe, and message a bounded Claude Code session under your local policy.

### How does GDP help when Claude Code hits context compaction?

Save a structured GDP checkpoint before compaction or at major milestones. Afterward, inspect_continuity and resume_context restore the exact goal, constraints, verified changes, and open step without hallucinating history.

### How does GDP stop Claude Code and Antigravity from editing the same file simultaneously?

Both agents can query inspect_workspace_coordination and inspect_workspace_chronicle to view claimed scopes and recent events before modifying shared files.

### Does GDP record proof of Claude Code’s test runs?

Yes. Commands and check runs executed or verified through GDP produce observable operation and proof receipts rather than relying on plain terminal prose.

### Can I switch from Claude Code to Codex mid-feature?

Yes. Checkpoint your verified branch state into GDP, and open Codex on the same repository to resume the exact Lane without repeating discovery.

### Are my blocked command lists enforced when Claude Code runs via external_agent?

Yes. Local GDP Desktop blocked-command lists, approved repository scopes, and Emergency Pause apply to every orchestrated external_agent session.

### Does GDP require sending my full repository to the cloud for Claude Code?

No. Claude Code runs locally on your machine; GDP only syncs the bounded metadata, checkpoints, and requested MCP payloads needed for coordination and continuity.

### How do I publish only specific files changed by Claude Code?

Review the working tree in GDP Desktop Inspect and use selective Git publication to commit and push only the exact verified paths you intend to ship.

## Gemini — product / tool

Answers on connecting Gemini and Gemini CLI to GDP, structured file packs, multi-node routing, local authority, and handing off to Antigravity or Codex.

### How does Gemini connect to local repositories through GDP?

MCP-capable Gemini workflows and Gemini CLI connect to GDP’s shared endpoint https://mcp.methe.tech/gdp/mcp via OAuth 2.1, while GDP Desktop enforces repository approval and local execution policy on your Windows machine.

### What makes Gemini especially strong inside a multi-provider GDP workflow?

Gemini shines when analyzing large slices of a codebase, tracing cross-file dependencies, or auditing documentation and logs via suggest_file_pack and read_files — then saving a crisp GDP checkpoint for an execution agent.

### Can GDP Desktop coordinate local Gemini CLI sessions via external_agent?

Yes. GDP Desktop’s external_agent runtime supports discovering and coordinating qualified local Gemini CLI sessions under your explicit repository and approval policy.

### How do I hand off a Gemini diagnosis directly to Antigravity?

Ask Gemini to call checkpoint_context with the verified root cause, file paths, and acceptance checks. Open Antigravity on the same repository and call resume_context to start implementation immediately.

### Can Gemini inspect repositories on more than one Windows machine?

Yes. On multi-computer GDP plans, Gemini can list online nodes with list_gdp_nodes and select the exact target device with select_gdp_node before reading files.

### Does Gemini get automatic write permission when I authorize MCP?

No. Every repository still must be explicitly opened and approved in GDP Desktop Inspect, and write or check operations follow your chosen local policy mode.

### How does GDP prevent hallucinated file paths in Gemini plans?

Gemini reads live repository trees, AST/text searches, and current diffs directly through GDP tools (list_files, search_repo, git_diff) and validates proposed patches with doctor_patch before anything touches disk.

### Can I pair Gemini with Codex or Claude on the exact same task?

Yes. Start research in Gemini, implement in Codex or Claude Code, and audit in Claude — GDP keeps one continuous Task and Lane across all of them.

### Do I pay Me the Tech for Gemini API or Google One tokens?

No. Your Google and Gemini subscriptions remain strictly yours with zero markup from Me the Tech.

### What if I want to inspect every change Gemini proposes before applying?

Keep GDP Desktop in Approval mode. Every patch proposed via submit_patch lands in Inspect for line-by-line review and one-click rollback safety.

## Antigravity — product / tool

Answers on connecting Antigravity IDE and CLI to GDP, Agora coordination, multi-node routing, proof enforcement, and cross-provider handoffs.

### How does GDP complement Antigravity IDE and CLI?

Antigravity provides fast local agentic editing and terminal execution, while GDP acts as the shared control plane for Task/Lane continuity across sessions, Agora workspace coordination, proof verification, multi-node device routing, and gated Git publication.

### How do I connect Antigravity to GDP?

Install the public GDP plugin with agy plugin install https://github.com/methetech/gdp-agy and sign in through browser OAuth (PKCE). Manual MCP configuration uses https://mcp.methe.tech/gdp/mcp. Hosted account continuity can work without an online device; local repository work requires an authorized online GDP Desktop or GDP Node and applicable local policy.

### Why should Antigravity call inspect_task_context before substantive work?

inspect_task_context orients the session on the active repository, Task, Lane, active claims, Agora discussions, and recent checks so Antigravity never duplicates work or collides with a teammate or sibling agent.

### Can Antigravity route work to a different computer using GDP?

Yes. Using list_gdp_nodes, select_gdp_node, and get_selected_gdp_node, Antigravity can target another authorized GDP Desktop node dynamically — and uses GDP’s mediated patch/check tools instead of assuming the local filesystem is that remote node.

### How does GDP protect concurrent dirty files in my Antigravity workspace?

GDP’s coworker rules and workspace coordination track claimed scopes and chronicle entries, helping Antigravity preserve unrelated peer edits and publish only exact intended paths.

### Can I hand off a long Antigravity session to ChatGPT, Codex, or Claude?

Yes. Call checkpoint_context before ending or compacting a long Antigravity session. Any authorized AI connected to the same GDP account and workspace can call resume_context and continue with verified proof pointers.

### Can another AI (like ChatGPT or Claude) trigger a local Antigravity session?

Yes. When external_agent is available and Antigravity is installed and qualified locally, GDP Desktop can create, observe, and message bounded Antigravity sessions under your local policy mode.

### Does GDP let Antigravity push to Git automatically without verification?

No. Under GDP’s Claim ≠ Proof contract, publication via request_git_publication is an explicit final step for exact intended paths after real verification evidence exists, while GDP Desktop retains local Git authority.

### What happens if an Antigravity session hits a quota or context limit?

With GDP checkpoints and durable operation receipts, you never lose state. Inspect pending operations with inspect_operation or await_gdp_cycle, and resume cleanly in a new session or another provider.

### Does GDP work with both Antigravity IDE and Antigravity CLI?

Yes. Both connect through the same hosted MCP endpoint https://mcp.methe.tech/gdp/mcp and share the exact same Task, Lane, Agora, and GDP Desktop control plane.
