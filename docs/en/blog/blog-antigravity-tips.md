# Google Antigravity Tips for Faster, More Reliable Coding

> **Canonical Live Page:** https://methe.tech/blog/antigravity-tips/  
> **Turkish Version:** [https://methe.tech/blogum/antigravity-ipuclari/](../../tr/blog/blog-antigravity-tips.md)  
> **MCP `doc_id`:** `blog-antigravity-tips` · **Collection:** `blog` · **Updated:** 2026-12-30

Diagnose slow Antigravity sessions fast, follow a reading-time bug to a passing test, pick the right Gemini or Claude model, and manage quotas cleanly.

---

## What to measure when Antigravity feels slow

If **Google Antigravity feels slow or freezes**, do not start by tweaking random GPU flags. Separate three bottlenecks first: (1) **UI lag** from long conversations or open diff/browser panels, (2) **first-token/tool latency** from permissions or MCP round trips, and (3) **stalled background commands** waiting for input or holding a dev server port.

Before touching settings, send a concrete diagnostic prompt instead of a throwaway "hello":

```text
Where does the reading time on this post come from?
Trace the blog card and the article page back to the
calculation. Can they disagree for the same text?
Show me both paths before changing any files.
```

Either message tells me the connection works. The second also tells me whether the agent can see the right project, open the files and understand the problem. If it stalls, I have a useful question to ask. Did it manage to open the first file?

I picked this example because the original source of this very post had a field called `readTime`. You could change the number, reload the page and see exactly the same estimate. The listing and the article both calculate it from the Markdown body at build time. The first plausible number the agent finds can be a wonderfully convincing dead end.

**Updated December 30, 2026.** I published the original on February 24. When trying a command, check whether you are in the desktop App, the terminal (CLI) or an editor. Google keeps a [separate release history for each](https://antigravity.google/docs/changelog/). If you pair Antigravity with local Git review and multi-tool MCP workflows, see [Connect Google Antigravity to GDP](https://methe.tech/help/gdp/connect-antigravity-to-gdp/) and the [GDP overview](https://mcp.methe.tech/gdp).

## A five-minute performance check

When somebody tells me Antigravity freezes, I want to know what they can still do while they wait. Try the closest match first.

- **Letters appear late as I type.** With the agent idle, try typing the same sentence in a short chat and a long one. Close a large diff or browser panel and repeat. Check which process is using CPU, memory or disk while the lag is visible.
- **I can type, but the first response takes ages.** In a fresh chat, ask a short question that needs no tools. Then ask for one fact from a named local file. Keep the model and effort fixed. The second request also tests permissions, file access and the tool round trip.
- **The agent gets stuck on a command.** Expand the last tool call. Is it waiting for approval, running tests or listening on a port? A development server can occupy a terminal for as long as it works. Probe its local URL to see whether it is ready.
- **Replies are quick but the job goes nowhere.** Count visits to the same file. If two edits produce the same failing assertion, ask for an experiment that could disprove the first diagnosis before accepting a third edit.

### Time the first passing test

For a comparison, start from the same commit, the same working files and the same task. Change one setting per experiment. Record a cold launch separately, then take the middle result of three runs. Here is the whole worksheet I would use.

```text
Build / operating system / model / effort
Send → first visible response
Send → first successful tool call
Send → first passing acceptance test
Pending approvals / retries / manual corrections
```

A model that edits the wrong file in 15 seconds and needs two more turns can easily lose to one that passes the right test in 40. Those are illustrative numbers. Leave out the last row and you also leave your own time out of the comparison.

### GPU flags, RAM and settings.json

I removed the blanket GPU launch flags from this guide. I have no repeatable measurement that would justify overriding a driver workaround on every reader's machine. If your editor offers `Developer: Reload Window`, save your changes first. Check any separate terminal processes afterwards. A responsive window tells you very little about which child processes are still running.

Record the version before changing settings. For instance, App 2.40.1 fixed excessive background disk writes during active sessions and long-running commands. If that sounds familiar, check your build first. Your editor settings, the CLI's `~/.gemini/antigravity-cli/settings.json` and the MCP configuration serve different purposes. Start with [App troubleshooting](https://antigravity.google/docs/troubleshooting/) or [CLI troubleshooting](https://antigravity.google/docs/cli/troubleshooting/) for the program you actually have open.

## What changed since February?

- **March and April.** Linux terminal sandboxing, MCP improvements and agent permissions arrived. A command that ran automatically in an early tutorial may now be waiting for a decision.
- **May and June.** On May 19, [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2/) brought the desktop App, CLI and SDK to the foreground. Gemini 3.5 Flash arrived. June brought a redesigned quota screen.
- **July and August.** Gemini 3.6 and 3.7 Flash, queued messages, MCP timeouts, Remote Control, an embedded terminal and Git controls arrived. Several updates addressed performance in long conversations.
- **September and October.** Gemini 3.8 Flash and then Gemini 4 Argon joined the lineup. This period also brought `/boost`, `/plan`, Windows sandboxing, automations, `/compact` and the built-in browser.
- **November.** Carbon, Hydrogen and Neon changed the model choices. Remote Agents, `/swarm`, Dynamic Workflows, SSH and MCP Apps landed.
- **December.** Local conversation forks, personal Gemini API keys and revised permissions arrived, followed by [Gemini Helium](https://antigravity.google/blog/gemini-helium-in-google-antigravity/) on December 18. App 2.43.0 opened Remote Agents to all personal plans and began rolling out Workspace Trust on December 22. The December 24 patch, 2.43.1, fixed a missing language menu.

Use these dates to troubleshoot a missing feature. The App, standalone IDE, editor extensions, CLI and SDK follow [different release schedules](https://antigravity.google/docs/changelog/).

## Which Antigravity are you using?

For hands-on edits beside the cursor, start with an editor extension. For several conversations and visual plan reviews, I would use the App. For the same experiment across several branches, use `agy` in a terminal. If a Python application needs to manage tools, sessions and structured output itself, look at the [SDK](https://antigravity.google/docs/sdk/overview/).

In a terminal I first check the working tree, the models I can actually select and the quota I have left. This example assumes a Git repository.

```bash
git status --short --branch
agy models
agy usage
```

Run `agy models` in your shell. Use `/model` inside an interactive `agy` session. If a model identifier copied from a tutorial fails, take one from your own list. The [command cheat sheet](https://antigravity.google/docs/cheatsheet/) shows where each command works.

Coming from Gemini CLI? Review the import checklist on first launch. You can import extensions with `agy plugin import gemini` or use `/migrate-agent-settings` in the App. Check what came across before adding the same MCP server by hand. [Gemini CLI migration guide](https://antigravity.google/docs/cli/gcli-migration/)

## Choose a model for the hardest decision

**Gemini Helium and Hydrogen.** Both are available on all plans. Helium is the default on Free, Plus and standard Pro trials. For a well-defined transformation, a small fix or a unit test, I would start with Helium. If the same task keeps needing clarification, try a few of the same inputs on Hydrogen and compare the corrections.

**Gemini Neon and Carbon.** Suppose two workers can claim the same record. Before writing code, you need to decide which sequence of events should be legal. I would ask Neon or Carbon to draw the sequence and then construct a second ordering that breaks the proposed fix. These models are available on paid Pro, Ultra and eligible business plans. Some premium-device trials qualify too.

**Claude Sonnet 5.5 and Opus 5.5.** Look for these on paid Pro, Ultra and eligible enterprise catalogs. Standard Pro trials have different entitlements. To get an independent review, give the second model the same failing case, files and expected behavior. Hold back the first diagnosis until you have a test that distinguishes the two explanations.

**Older names.** Google's current table lists Gemini Argon, 3.8, 3.7 and 3.6 Flash and 3.1 Pro in the Enterprise column. That can explain why an older video shows choices you cannot find. Nano Banana 2 serves a separate role in the image generation tool. [Current model and plan matrix](https://antigravity.google/docs/models/)

### Where to set thinking effort

Helium and Neon have Low, Medium, High and Extra levels. High is the default. Extra maps to `xhigh` in the CLI. Both models support up to 512K tokens of context. Set effort in the model picker or use [`/effort`](https://antigravity.google/docs/cli/commands/effort/) in a supported single-model CLI session. Writing `thinking_level="high"` in a prompt gives you no confirmation that the client changed the setting.

Try lower effort when applying a known validation rule to twenty forms. Raise it when you need to work out which of the twenty should be exempt. Keep the first input that exposes a mistake. You can run it again when the next model ships.

### When to choose Orchestrator

Orchestrator pairs a planner and an executor in one conversation. The default pairing where available is Neon and Helium, with Hydrogen as a fallback executor. Opus 5.5 can plan and Sonnet 5.5 can execute on eligible accounts. In the App, open **Settings → Models → Orchestrator Settings**. In the CLI, select the Orchestrator row in `/model`. Set the effort for each role there. Changing the model during a turn leaves the current turn on the old model. Start your comparison with the next message.

For our reading-time example, the planner needs to notice that the blog and Help share a function. The executor can change the calculation and measure both collections. I would skip the handoff for a typo.

## Quota, context and billing

Context measures how much information the conversation carries right now. Quota measures how much capacity your account can use over time. Running `/compact` can make room in a conversation. It cannot refund usage.

- Google lists a weekly limit on Free and Plus. Standard Pro trials have a lower allowance subject to capacity.
- Paid Pro and Ultra have five-hour refreshes and weekly ceilings. Gemini models in the same group draw on a shared allowance. Sending each one a warm-up message buys no extra capacity.
- Open **Settings → Usage** in the App or **View Usage** in the model menu. In the CLI use `/usage`, or run `agy usage --json` in your shell. Your administrator may handle usage reporting on a managed account.
- If credit overages are enabled on an eligible plan, exhausting the included quota can start spending AI credits. Check that setting before leaving a long run unattended.

Adding a personal Gemini API key to the desktop App routes local Gemini inference and commit message generation to your API account. If the key hits its limit, the App won't fall back to your subscription automatically. Third-party models also disappear locally. To return to the plan, remove the key in settings and relaunch. Cloud Remote Agents continue to use your plan. [Quotas and credits](https://antigravity.google/docs/plans/) · [API key scope](https://antigravity.google/docs/models/)

## How to give the agent a reproducible problem

Back to reading time. If I say “the estimates are too long, shorten them,” multiplying every result by 0.8 satisfies the request. A better request gives the agent a piece of writing that could expose a bad fix.

```text
/plan Trace the reading estimate for three inputs.
A. A 600-word post.
B. The same post plus 60 nonblank code lines and six images.
C. The same visible text as A, with long link destinations
   and hidden HTML comments.

A and C should agree. B should take longer.
Find the callers in the blog listing, article and Help.
Show the baseline in English and Turkish before editing.
Give me the plan and what would make you abandon it.
```

Even the definition of a word involves a choice. `get_user_profile` is one function name. Split on underscores and it becomes three words. Charge for an example image tag inside a code block and you have also counted a picture nobody sees.

If a product decision comes first, use `/grill-me`. The code cannot tell you whether the estimate should include the time a reader spends installing and running an example. It can tell the agent which pages use the calculation. [Design interview](https://antigravity.google/docs/commands/grill-me/) · [Review a plan](https://antigravity.google/docs/plan/)

### Work one result out by hand

Our old English estimate allowed 200 words per minute, two seconds per line of code and ten seconds per image. B came to three minutes of prose, two minutes of code and one minute of images. Six minutes in total.

With 240 words per minute, one second per nonblank line and four seconds per image, B takes 150 + 60 + 24 = 234 seconds. Rounded to the nearest minute, that is **4 minutes**. At our Turkish setting of 210 words per minute the same word count takes about 255 seconds including code and images, also 4 minutes. These are editorial estimates for this site. They exclude time spent running the example.

C is the interesting test. If extending a link destination or adding a hidden comment changes the estimate, adjusting the reading speed again will leave the underlying bug in place.

## Keep long conversations anchored to the files

It is frustrating when an agent forgets a decision after three hours. A subtler failure happens when it remembers the decision perfectly but somebody else has edited the file it was based on. When I pick up a conversation, I compare the last summary with what is on disk.

1. **Narrow the context.** Use `@` to select the calculator and the two components that call it. In the App you can also mention a past conversation. For a thousand-line build log, start with the failing command, the first error and a few surrounding lines.
2. **Take a side question.** Try `/btw Where do Help pages get their image count?` while the main job continues. The side chat stays out of the main history. If it changes the plan, carry the decision back yourself.
3. **Measure and compact.** In the CLI, [`/context`](https://antigravity.google/docs/cli/commands/context/) shows what is taking up space. When exploration ends, run `/compact`. On its own it creates a checkpoint and waits. Add an instruction and the agent will also answer it using the smaller context.
4. **Reconcile on return.** Use [`/resume`](https://antigravity.google/docs/cli/commands/resume/) to pick a CLI conversation. Have the agent check changed files, the last passing test and outstanding operations. If a publication request timed out, check whether it landed before sending it again.

```text
/compact Keep the formula decision, files to leave alone,
failing example and last passing test command.
Now compare the working changes with that summary.
Flag contradictions and skip edits already in place.
```

### If I fork from an earlier message, do my files go back too?

No. In the App, **Fork in Current Folder** continues with the same files. **Fork in New Git Worktree** starts at the current commit and tries to copy your staged, unstaged and untracked changes. A fork from an earlier turn can therefore include edits made after that turn.

In the CLI, `/fork` branches the conversation only. To compare two approaches, check `git rev-parse HEAD` and `git status --short` in both working directories. The same commit can hide two different starting states. These fork options apply to local conversations.

[Mentions](https://antigravity.google/docs/at-mentions/) · [Side questions](https://antigravity.google/docs/commands/btw/) · [Compaction](https://antigravity.google/docs/commands/compact/) · [Forks](https://antigravity.google/docs/fork/)

## One agent, Swarm or Dynamic Workflows?

It is tempting to start three agents for a change that touches three files. If all three files depend on the same formula, let one agent own the decision. Give the others independent ways to challenge it.

- **Subagents.** Ask one to investigate old examples and another to trace which pages would change. Request the path and line behind each finding.
- **[`/boost`](https://antigravity.google/docs/boost/).** Use this for one hard problem, such as an intermittent double save when two tabs submit together. On paid plans, several agents can develop and challenge a solution over multiple rounds.
- **`/swarm`.** Use a shared board when independent parts of the job need to exchange findings. Swarm is in preview on all plans. Assign file ownership explicitly and use separate working copies for edits that could overlap.
- **`/run-workflow`.** For the same review across dozens of posts, this coordinates agents through a Python script. Inspect which folders it reads, how much work runs in parallel and where failures go.
- **`/teamwork`.** For larger projects on paid plans, this adds a scoping interview, a dedicated project directory and milestone reviews.
- **`/goal`.** Use it when you can define the finish line. There is no fixed iteration cap. Name the tests that must pass before handing over a job as broad as “improve the site.” Tool permissions still apply.

### Three parallel investigations

```text
/swarm Investigate tag links in read-only mode.
A inventories source tags and generated URLs.
B traces redirects and canonical handling.
C tests R&D, geliştirici and an invented tag.
Report input, expectation, observation and evidence.
Ask the verifier to resolve disagreements. No file edits.
```

When an agent reports that everything passed, my first question is “How many did you find?” If you expect 321 addresses, 320 successes might conceal a failure or a test that was never generated. Save the expected list before starting. Match the results against it by URL. A small script can do that job. Let the agent explain the remaining differences.

[Agent patterns](https://antigravity.google/docs/learn/choosing-an-agent-pattern/) · [Swarm](https://antigravity.google/docs/swarm/) · [Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows/) · [Teamwork](https://antigravity.google/docs/teamwork/) · [Goal](https://antigravity.google/docs/commands/goal/)

## The bug a browser can hide behind HTTP 200

A broken link that redirects to the home page can still finish with a 200. A reader looking for a tag archive has gone to the wrong place. The `R&D` tag on Me the Tech makes a handy test because the label, its HTML representation and the URL segment look different.

- A reader sees **R&D**. The HTML source might say `R&D`.
- The tag in our URL is `r%26d`. Encode it twice and you get `r%2526d`.
- A test that checks only the final status can pass on the wrong archive or on the home page.

Try this in the App's built-in browser or a session that supports `/browser`. Substitute a URL and expected behavior from your own project.

```text
/browser Open https://methe.tech/blog/tag/r%26d
Record the final URL and visible heading after redirects.
Do the results belong to R&D? Open the first result, go
back and check for horizontal overflow at 390 pixels.
List failed requests separately from console errors.
Mark anything you could not observe as unverified.
```

Our tag archives deliberately use `noindex, follow`. An unknown tag should return 404. Pair the known tag with an invented one. If both open the same page, the fix still needs work. To see the first HTTP response without following a redirect, run this in a macOS or Linux shell.

```bash
curl -sS -D - -o /dev/null 'https://methe.tech/blog/tag/r%26d'
```

In Windows PowerShell, use `curl.exe` and `NUL` as the output destination. The command prints response headers. Inspect the document itself for HTML canonical and robots tags. [Browser tools](https://antigravity.google/docs/browser/)

After deployment, open the same URL as a visitor. My guide to [verifying a public web release](https://methe.tech/blog/verify-a-public-web-release/) shows how to match what you see to the commit that shipped.

## Where to keep reusable instructions

When I catch myself typing the same instruction again, I ask how often the agent really needs it.

**For every task**, put a short rule in `AGENTS.md` at the project root. For example, “When changing a post URL, check the translation and incoming links.” For a rule that applies only to certain files, use a scoped file under `.agents/rules/`.

**For a repeatable procedure**, write a small skill. Here is a starting point for `.agents/skills/article-check/SKILL.md`.

```markdown
---
name: article-check
description: Review both language versions of a blog post before release.
---

1. Locate both files by their shared article ID.
2. Compare the card and article time within each language.
3. Verify that the pages link back to each other.
4. Report the failing URL, expected value and observation.
5. Leave the files untouched and stop before publication.
```

Invoke it with `/article-check`. Try a deliberately incomplete test copy first to see whether it catches the omission. For older Markdown workflows, look at `/migrate-workflows` in the App. You can also use `/learn` to propose a rule or skill from a conversation. Read the proposal for customer data and one-off directions before saving it.

**For a check that must give a consistent answer**, put the assertion in a test. If useful, run it at the right lifecycle event through `.agents/hooks.json`. For example, check formatting after an edit. Try a failing case once and confirm that the agent receives the failure.

[Rules](https://antigravity.google/docs/rules/) · [Skills](https://antigravity.google/docs/skills/) · [Workflow migration](https://antigravity.google/docs/migration/workflows-to-skills/) · [Learn](https://antigravity.google/docs/commands/learn/) · [Hooks](https://antigravity.google/docs/hooks/)

## MCP connections and permissions

Try one read operation as soon as you connect a tool. For a repository, ask for the name, branch and current commit. Compare them with your terminal. Catching a wrong target now is much easier than untangling a plausible patch in a different project.

In the App, restart or temporarily disable an individual connection under MCP Servers. User configuration lives in `~/.gemini/config/mcp_config.json`. In the CLI, inspect connections with `/mcp`. If you suspect a slowdown, repeat the same local read with that connection on and off. Measure the initial authorization separately.

### Before you dismiss another approval prompt

I would start with **Request Review** in the App. On supported systems some commands can run directly in the sandbox. **Auto** also evaluates certain actions outside it and can approve them. **Turbo** turns terminal sandboxing off and broadens file access. CLI defaults depend on account and host, so inspect the active mode with [`/permissions`](https://antigravity.google/docs/cli/commands/permissions/).

In an unfamiliar project, review hooks, local server commands and workflow scripts. Where Workspace Trust is enabled, a single untrusted folder can keep an entire multi-folder App project in Restricted Mode. Check for that banner if a tool you expected is missing.

[MCP](https://antigravity.google/docs/mcp/) · [Permissions](https://antigravity.google/docs/permissions/) · [Terminal sandbox](https://antigravity.google/docs/sandbox/) · [Workspace trust](https://antigravity.google/docs/workspace-trust/)

## Resume a ChatGPT task in Antigravity with gdp-agy

Suppose you worked out the four-minute estimate for example B in ChatGPT. You open Antigravity the next morning and the blog card still says six minutes. Did anyone change the calculator? Did the test run? Which version of the page are you looking at?

We built [Git Diff Patcher for Antigravity (gdp-agy)](https://github.com/methetech/gdp-agy) at Me the Tech for handoffs like this. Antigravity keeps its own editor, search and terminal. The plugin connects to GDP over MCP and bundles six skills, including `resume-interrupted-work` for [picking up a task in a new conversation](https://methe.tech/help/gdp/continue-a-long-conversation/).

Install the plugin from the Antigravity CLI.

```bash
agy plugin install https://github.com/methetech/gdp-agy
```

[Sign in to GDP in your browser](https://methe.tech/help/gdp/connect-antigravity-to-gdp/) using the same account you used in ChatGPT. You can read a saved checkpoint while your desktop is offline. To inspect a local repository through GDP, bring the authorized GDP Desktop or Node online.

Before switching, ask ChatGPT to save the expected result, the files it changed and the last test output to the GDP task. Then try this in Antigravity.

```text
Find the reading-time task in GDP. Show the last checkpoint.
Confirm the repository and branch. Compare the current diff
with the saved changes. Is anyone working on the calculator?
Show the last completed test for example B and what changed
since it ran. If the result is missing, say so. Make no edits.
```

If [another agent is editing the calculator](https://methe.tech/help/gdp/coordinate-parallel-work-in-gdp/), I would leave that file alone and trace the number on the card. If the [last test run](https://methe.tech/help/gdp/run-tests-and-checks/) already shows four minutes for B, I would check which build produced the card before changing the formula again.

## What keeps running when you close your laptop?

**Remote Control** lets you steer your computer from a phone. You can use its local files, but the host needs to stay awake. With **SSH**, work runs on the remote Linux machine. **Remote Agents** run in the cloud. Ask the agent to identify its branch and commit before assuming it has your latest local edits.

Use `/schedule` to wake the current conversation later, for instance to check a build in ten minutes. The session and its host need to stay up. For a report every Monday, use `/automation`. Cloud automations have separate plan requirements from ordinary Remote Agents. Local automations can continue the same conversation or start fresh on each run.

For a weekly link check, I would start fresh and read the previous results from a dated file. Watch the first run. An action that would ask for approval can be denied automatically during an unattended run. That is another reason to ask for the number of URLs actually checked alongside “zero errors.”

[Remote options](https://antigravity.google/docs/learn/working-remotely/) · [Timers](https://antigravity.google/docs/commands/schedule/) · [Automations](https://antigravity.google/docs/commands/automation/)

## Before accepting the change

In the App, open **Review** under the response to see that turn's work. Compare it with the full project diff. In the CLI, [`/diff`](https://antigravity.google/docs/cli/commands/diff/) lets you inspect one turn or the entire working tree. When you leave a line comment, give the input that will break. “This line encodes `R&D` a second time. Show me the final URL” gives the agent a specific check to run.

You can also request a one-off review from the shell. Here `-p` runs once and the JSON option gives another program a response it can parse.

```bash
agy -p "List changed files and untested cases. Do not edit." --output-format json
```

If a script consumes that response, capture the test command's actual exit status separately. Valid JSON tells you the response can be parsed. You still need a test result. [CLI output formats](https://antigravity.google/docs/cli/headless/) · [Reviewing changes](https://antigravity.google/docs/review-changes/)

When the agent finishes fixing reading time, I will open the blog listing first. I will read the estimate, open the article, and check whether the number agrees. Then I will switch languages and go back to the other listing. Those four clicks answer the question I put in the very first message.

## Frequently asked questions about Google Antigravity

### Why is Google Antigravity slow or freezing?

Most slowdowns come from one of three causes: UI lag from very long conversations or open diff/browser panels, tool and MCP round-trip latency, or a background command waiting for approval or holding a dev-server port. Test typing in a fresh chat with no tools first to isolate UI lag from model or permission latency, and verify you are on a recent build (App 2.40.1+ fixed excessive background disk writes).

### Do GPU launch flags speed up Google Antigravity?

Not reliably. Blanket GPU flags override driver workarounds without reproducible cross-machine gains. Measure time to first response, first tool call, and first passing test on the same commit instead, and use `/compact` or close heavy diff/browser panels before changing launch flags.

### Which model should I choose in Google Antigravity?

Start with **Gemini Helium** for routine fixes, unit tests, and well-scoped edits (available on all plans). Switch to **Gemini Neon**, **Carbon**, or **Claude Opus 5.5 / Sonnet 5.5** (on eligible paid plans) when a bug involves concurrency, architecture boundaries, or an independent second opinion, or use **Orchestrator** to separate planning from execution.
