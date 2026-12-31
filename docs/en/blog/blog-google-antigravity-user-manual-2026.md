# Google Antigravity User Manual 2026

> **Canonical Live Page:** https://methe.tech/blog/google-antigravity-user-manual-2026/  
> **Turkish Version:** [https://methe.tech/blogum/google-antigravity-kullanim-kilavuzu-2026/](../../tr/blog/blog-google-antigravity-user-manual-2026.md)  
> **MCP `doc_id`:** `blog-google-antigravity-user-manual-2026` · **Collection:** `blog` · **Updated:** 2026-12-29

Why does typing iz miss İzmir? Set up your first project, review the agent’s plan and test the fix in a browser.

---

## What you will build in your first session

Type `iz` into a search box. Would you expect to see **İzmir**? Try `ığ` for **Iğdır**. A perfectly ordinary JavaScript filter can miss both cities. I like this as a first Antigravity task because you can tell whether the agent fixed it in about five seconds.

We'll give the agent a failing test, read its plan, let it edit one file, then try the result in a browser. You can follow along in a new folder. You'll need Git and a recent Node.js installation with the [built-in test runner](https://nodejs.org/api/test.html). The optional browser exercise uses Python 3 or a local web server you already have. You can do the whole programming exercise without installing a single npm package.

**Updated December 29, 2026.** The April 8 edition described an editor with an Agent Manager. Google launched the [standalone Antigravity App on May 19](https://antigravity.google/blog/introducing-google-antigravity-2/). These instructions follow the desktop App in its Software Engineering layout. The [release notes](https://antigravity.google/docs/changelog/) track the App, CLI and editor integrations separately.

## Choose the App, terminal or editor

For a first run, start with the **Antigravity App**. You can keep the conversation beside the plan, terminal and page you are testing. A project tells the agent which folders it can work with. Each conversation gives it a task within that project.

- **Already in a terminal?** Use the [Antigravity CLI](https://antigravity.google/docs/cli/using/). The executable is `agy`. Start it in the project folder. Commands beginning with a slash go in its conversation prompt.
- **Already editing code?** Install the extension for your editor. In [VS Code](https://antigravity.google/docs/ide/extensions/vscode/), for example, you can keep your editor and use the agent in a side panel.
- **Away from your computer?** The [web app](https://antigravity.google.com/) can connect to a computer you have paired or start work in the cloud. We'll get to the difference when we move the project between machines.

If you came here to choose a faster model, investigate a quota warning or compare Swarm with a single agent, go to [Google Antigravity Tips](https://methe.tech/blog/antigravity-tips/). This guide follows one task from start to finish.

## Install Antigravity and sign in

1. Choose your platform in [Google's setup guide](https://antigravity.google/docs/getting-started/). On Windows pick the installer for your processor. On macOS open the disk image and drag the App into Applications. On Linux look for the Debian package or AppImage appropriate to your distribution.
2. Launch the App and select **Sign in**. Complete the browser step, then return to the App. Check the account shown there. A work account can have a different plan and a different set of tools from a personal one.
3. In **Settings → General → Interface Layout**, select **Software Engineering**. Keep the default settings elsewhere for now.

If you also want the CLI, follow the CLI tab of the setup guide and open a new terminal. Run `agy --version`. Run `node --version` and `git --version` separately to check the tools used below.

<div class="article-troubleshoot">

### The App opens but a command is missing

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Symptom</div>

Your shell says `agy: command not found` or PowerShell cannot find `agy`.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">What to check</div>

Check whether you installed the CLI. In a new shell use `command -v agy` on macOS or Linux, or `Get-Command agy` in PowerShell. See [CLI path troubleshooting](https://antigravity.google/docs/cli/troubleshooting/). If the browser sign-in never returns, use [Google's sign-in checks](https://antigravity.google/docs/troubleshooting/).

</div>

</div>

## Create a project and choose where files change

Start in a directory where you keep practice projects. Choose a fresh name if `city-search` already exists. Run the following in your own terminal.

```bash
git init city-search
cd city-search
git status --short --branch
```

In the App, click **New Project** in the left sidebar, then **Add Folder**. Select `city-search` and click **Create**. For the first message, I would ask for a quick orientation.

```text
Show the current folder, Git branch and files you can see.
If there is no first commit yet, say so. Make no changes.
```

When the App asks where to work, choose **Local**. The files you see in your terminal and the ones the agent edits should now be the same. In a brand-new repository, an empty list and no commits are exactly what you want.

**New Worktree** gives a conversation a separate Git working directory. Try it after your first commit if you want to compare two fixes. Run your tests in the directory that contains the fix. In a project with several folders, non-Git folders can remain shared across worktrees. See [Projects and worktrees](https://antigravity.google/docs/projects/).

<div class="article-troubleshoot">

### The worktree selector is missing

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Symptom</div>

A new conversation goes straight into the folder.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">What to check</div>

Check the interface layout. Knowledge Work uses the project's folders directly. In Software Engineering, check that you opened the intended Git repository. For this exercise, Local is enough.

</div>

</div>

## Find the model picker and check your allowance

Open the model picker by the message box. My starting choice for the three-city exercise is **Gemini Helium**. The example has a small input, a precise rule and a cheap test. Keep the same model until you know which step failed.

As of December 29, Google lists **Helium** and **Hydrogen** on all plans. **Neon** and **Carbon** have narrower availability. Some eligible accounts also offer **Claude Sonnet 5.5** and **Claude Opus 5.5**. If you see a thinking level such as High or Extra, that setting controls how much reasoning the model can use. You can leave it alone for this exercise. Check the [current model table](https://antigravity.google/docs/models/) when your picker differs.

If your picker includes **Orchestrator**, one model can plan and review while a second edits and runs the tests. For example, you might use Neon to assess a change across several packages and Helium to implement it. For a single filter I would keep one model.

For a personal account, open **Settings → Usage** to see which allowance you are using and when it resets. In the CLI, try `/usage` for quota and `/credits` for the credit balance. Before enabling extra spending, check [which plan and credits apply](https://antigravity.google/docs/plans/).

The [sign-in guide](https://antigravity.google/docs/install/) also covers personal Gemini API keys and Google Cloud accounts. A personal key can move local Gemini usage onto your API bill. You can follow this tutorial with an eligible Google account and leave API keys, Vertex AI configuration and SDK setup for a separate project.

## Decide what the agent may run

Open **Settings → Permissions** in the App. I use **Request Review** for a first project. On a machine with a terminal sandbox, commands can still run inside it without a prompt. A command that needs the network or access outside the sandbox may ask you to decide.

Read the command, its working directory and what it will touch. For our example, `node --test search.test.mjs` should run a local test. If the agent asks to install a database or start a public tunnel, ask which step needs it. The example uses three strings in an array.

**Auto** can evaluate actions outside the sandbox. **Turbo** disables the terminal sandbox and allows much wider access. The CLI has its own starting behavior. Inspect `/permissions` there. A request in your message to keep files untouched is useful direction. The [permission settings](https://antigravity.google/docs/permissions/) enforce the limits you configure.

<div class="article-troubleshoot">

### A project opens in Restricted Mode

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Symptom</div>

A project hook or local integration is unavailable.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">What to check</div>

Read the repository's scripts and configuration before trusting it. Where [Workspace Trust](https://antigravity.google/docs/workspace-trust/) is enabled, a single untrusted folder can restrict the project. Remove an unrelated folder from the project if you don't need it.

</div>

</div>

## Reproduce the bug before asking for a fix

Save these two files in `city-search` as UTF-8. You can use any text editor. The first file, `search.mjs`, contains a deliberate bug.

```js
const cities = ['Ankara', 'İzmir', 'Iğdır']

export function findCities(input) {
  const query = input.trim().toLowerCase()
  return cities.filter(city => city.toLowerCase().includes(query))
}
```

Save the second as `search.test.mjs`. Ankara is the control case. It checks that the filter handles extra spaces and a partial match.

```js
import { test } from 'node:test'
import assert from 'node:assert/strict'
import { findCities } from './search.mjs'

test('Ankara', () => {
  assert.deepEqual(findCities('  ANK '), ['Ankara'])
})

test('İzmir', () => {
  assert.deepEqual(findCities('iz'), ['İzmir'])
})

test('Iğdır', () => {
  assert.deepEqual(findCities('ığ'), ['Iğdır'])
})
```

Run this in the project terminal.

```bash
node --test search.test.mjs
```

**Expect one pass and two failures on the first run.** Ankara passes. Both İzmir and Iğdır fail. If Node reports a missing module, check the filenames and the `./` in the import before investigating the search logic.

In this throwaway repository I keep the failing example in a local commit. That gives Review a starting point for comparing the agent's change. Read the staged diff before committing. If Git asks for an identity, you can keep working on a copy of the files and postpone the Git steps.

```bash
git add search.mjs search.test.mjs
git diff --cached
git commit -m "Reproduce the Turkish city search bug"
```

## Ask for a plan and correct it

In the App, type `@` and select each file from the suggestions. You can also [quote a selection or terminal output](https://antigravity.google/docs/at-mentions/). I would include the failing assertion and send this message.

```text
/plan Explain why 'iz' misses İzmir and 'ığ' misses Iğdır.
Both the query and the data are Turkish. Keep the original
spellings in results. An empty query should show every city.
Do not add a package. Propose a change to search.mjs only.
Wait for me to review the plan.
```

Open the [Implementation Plan](https://antigravity.google/docs/implementation-plan/) card. Read the proposed behavior before you read the code. If it says “remove all accents”, try the question **Should igdir match Iğdır?** In this project the answer is no. In a travel search it might be yes. That decision changes the tests.

Leave a comment on the relevant part of the plan and ask for a revision. When the plan matches your decision, use **Proceed** and ask the agent to run the existing tests. [Planning with /plan](https://antigravity.google/docs/plan/) gives you an opportunity to settle this question before it turns into an implementation.

## Read the fix and add the cases the agent missed

First, run `node --test search.test.mjs` again. All three tests should pass with the original expectations intact. Here's one implementation you can compare with the agent's version.

```js
const cities = ['Ankara', 'İzmir', 'Iğdır']

function key(text) {
  return text.normalize('NFC').toLocaleLowerCase('tr')
}

export function findCities(input) {
  const query = key(input.trim())
  return cities.filter(city => key(city).includes(query))
}
```

The default lowercase mapping turns `İ` into a lowercase `i` followed by a combining dot. That invisible extra character sits between `i` and `z` in the search key. In Turkish, `İ` pairs with `i`, while `I` pairs with `ı`. The [locale-aware lowercase operation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLocaleLowerCase) applies those pairs. [NFC normalization](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize) lets the same letter arrive in composed or decomposed form.

Notice where the converted text goes. We compare two keys and return the original city names. Now ask the agent to extend the test file, or append these three cases yourself. Add them once.

```js
test('NFC', () => {
  assert.deepEqual(findCities('I\u0307z'), ['İzmir'])
})

test('igdir', () => {
  assert.deepEqual(findCities('igdir'), [])
})

test('empty query', () => {
  assert.deepEqual(findCities('   '), ['Ankara', 'İzmir', 'Iğdır'])
})
```

The new run should show **six passes**. The last test also checks that the original order survives. If the agent's version passes by hard-coding the three city names, add `İzmit` to a scratch copy of the data. Searching for `iz` should then return both cities. Leave the main example unchanged.

## Try the same search in a browser

A passing function test leaves one important question open. Does the page actually use that function? Save this as `index.html` beside `search.mjs`. The Turkish labels mean “Search for a city”, “City” and “No results”.

```html
<!doctype html>
<html lang="tr">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Şehir ara</title>
<label>Şehir <input id="q" type="search"></label>
<p id="result" role="status"></p>
<script type="module">
  import { findCities } from './search.mjs'
  const q = document.querySelector('#q')
  const result = document.querySelector('#result')
  function draw() {
    result.textContent = findCities(q.value).join(', ') || 'Sonuç yok'
  }
  q.addEventListener('input', draw)
  draw()
</script>
</html>
```

From the practice folder, start a [local server](https://docs.python.org/3/library/http.server.html). Use `py -m http.server 8000 --bind 127.0.0.1` on Windows if you have the Python launcher. Serve only the practice folder.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. Leave the terminal running. In the App, you can ask the agent to check the page in its built-in browser. On a setup that uses the Chrome integration, follow the [browser connection instructions](https://antigravity.google/docs/browser/) and use `/browser` where available.

```text
Open http://127.0.0.1:8000/ and record the initial list.
Enter iz, ığ and igdir in turn, replacing the previous value. Then clear the field.
Report the visible result after each step and any console error.
Do not change files. If the page is unreachable, tell me where
the browser is running.
```

Look for three cities, then İzmir, then Iğdır, then **Sonuç yok**, then all three again. Verify one result yourself. Stop the server with `Ctrl+C` when you're done.

<div class="article-troubleshoot">

### The input appears but the list is blank

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Symptom</div>

Node passes all six tests and typing does nothing.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">What to check</div>

Check the address bar for `http://`. Open the browser console and inspect the request for `search.mjs`. A missing file, an HTML response to a module request or a server running from the wrong folder can all leave the field visible.

</div>

</div>

## Review the changes and the walkthrough

In **Overview → Review**, select **Uncommitted**. The list includes staged and unstaged changes in the repository. Review under an individual response opens a narrower view. If the header says **For Turn**, clear that filter to inspect the whole change. The [Review guide](https://antigravity.google/docs/review-changes/) shows both views.

Read the test file first. Did the expected result for `iz` stay as `['İzmir']`? Then read the function. Are both sides using the same key? Finally, check that `index.html` imports the file you just reviewed. A second filter copied into the page would let the browser and Node drift apart.

For a line comment, I'd write “What does this return when the user clears the input? Show me the assertion.” If the agent produces a [Walkthrough](https://antigravity.google/docs/walkthrough/), compare it with the terminal output and the browser result. A useful one records the command, the six test results and what was actually visible.

## Keep the right files and recover from mistakes

If you made the first commit, your changes should now be confined to the two JavaScript files and the new HTML page. In Review, use the plus sign next to each file to stage it. Check the staged list and leave **Include unstaged changes** off. Alternatively, use the following commands one at a time and read the diff before the last one.

```bash
node --test search.test.mjs
git status --short
git add search.mjs search.test.mjs index.html
git diff --cached
git commit -m "Fix Turkish city search and add a browser example"
```

A commit records a local revision. A push sends commits to a remote. Publishing a website depends on the project's release process. This exercise ends locally. For a real site, see [how I verify a public web release](https://methe.tech/blog/verify-a-public-web-release/).

<div class="article-troubleshoot">

### The agent changed a file I wanted to keep

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Symptom</div>

You want to undo the last instruction without losing edits you made yourself.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">What to check</div>

Save a copy first. In the App's **Confirm Undo** dialog, clear **Revert file changes** to keep the files while rewinding the conversation. The CLI's [`/rewind`](https://antigravity.google/docs/cli/conversations/) can also revert file edits. **Discard unstaged changes** in Review can delete untracked files immediately. Inspect the diff before using it.

</div>

</div>

## Return to the same task in the CLI

Open a terminal in `city-search` and run `agy`. If the CLI asks you to sign in, follow its browser prompt. Start a short conversation asking for a read-only review of the three files. There's no need to recreate the App conversation.

- Use `/diff` for the CLI's [change viewer](https://antigravity.google/docs/cli/commands/diff/). If you've committed the fix, look at the commit history.
- Run `/resume` to choose a [previous CLI conversation](https://antigravity.google/docs/cli/commands/resume/). The working directory matters. Starting in the parent directory can produce a different list.
- In the App, use `Ctrl+K` on Windows or Linux, or `Cmd+K` on macOS, to [search conversations](https://antigravity.google/docs/search/). Search for an unusual word like `igdir`.

When I come back to a project, I ask a question that requires looking at the files.

```text
Read search.test.mjs and the current Git status. Is 'igdir'
supposed to match Iğdır? Show the test that answers this.
Run the test file and tell me whether the current code agrees.
```

If the answer is “yes”, you've found a disagreement between the agent's intuition and the requirement you saved.

## Save project decisions and repeatable checks

Put the enduring decision in `AGENTS.md` at the project root. If there's already a file, read it and add only the missing instruction. These are optional additions after the exercise.

```markdown
Use Turkish case mapping for city names.
Keep the original spelling and order in search results.
Run node --test search.test.mjs after changing the filter.
```

For an optional review you want to invoke by name, create `.agents/skills/check-city-search/SKILL.md` with the following content.

```markdown
---
name: check-city-search
description: Review the city filter when search behavior changes.
---

1. Run node --test search.test.mjs and report the result.
2. Compare the browser import with the module under test.
3. List any browser steps you could not verify. Leave files alone.
```

Try `/check-city-search` in a fresh conversation. [Rules](https://antigravity.google/docs/rules/) supply standing instructions. [Skills](https://antigravity.google/docs/skills/) package a procedure. For an older Markdown workflow, see the [migration guide](https://antigravity.google/docs/migration/workflows-to-skills/). A [hook](https://antigravity.google/docs/hooks/) can run a command at a specific event. Read the command and test its failure behavior before enabling it.

## Connect a tool and hand the work to another agent

A [Model Context Protocol server](https://antigravity.google/docs/mcp/) can give the agent tools for an external service. In the App, open **Plugins → Installed → MCP Servers → Add MCP Server**. Check who operates the server and what access it requests. Start with a read, such as listing the projects your account can see.

A [plugin](https://antigravity.google/docs/plugins/) can bundle a server connection, rules and skills. One example is [gdp-agy](https://github.com/methetech/gdp-agy), the independent Git Diff Patcher plugin we build at Me the Tech. If you want to use it, install it from the CLI and follow [our GDP sign-in guide](https://methe.tech/help/gdp/connect-antigravity-to-gdp/). The plugin already includes the GDP connection.

```bash
agy plugin install https://github.com/methetech/gdp-agy
```

Suppose another agent will take over the search feature. Ask the first agent to save the decision about `igdir`, the tested commit and the six results in the GDP task. With the same GDP account connected in the next session, ask the second agent to find that record and compare it with the active checkout before proposing edits.

<div class="article-troubleshoot">

### GDP can see the task but cannot read my folder

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Symptom</div>

You can retrieve a saved decision and still see no matching repository.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">What to check</div>

Check which device is online and which workspace it exposes. Reading local files through GDP requires an authorized GDP Desktop or Node. Antigravity can still use its own local editor. See [reviewing a proposed change](https://methe.tech/help/gdp/review-a-proposed-change/).

</div>

</div>

## Try a second approach without mixing files

Now consider the policy we set aside. What if customers expect `igdir` to find Iğdır on a keyboard without Turkish letters? Keep the six passing tests in the original working copy. In the App, use **Fork Conversation → Fork in New Git Worktree** from a completed turn and try the alternative there.

Ask for examples of names that could become indistinguishable. Define the new expectations in the experiment before changing the filter. Compare the two sets of results, including `iz`, `ığ`, `igdir` and a blank input. For a parallel review, give a [subagent](https://antigravity.google/docs/subagents/) the job of finding ambiguous matches and leave editing to one agent.

A CLI [`/fork`](https://antigravity.google/docs/fork/) branches the conversation and can leave both threads using the same files. Check `git worktree list` and the current directory before running two edits. If both copies run a preview, give the second server a different port.

## Continue on another device and verify the result

With [Remote Control](https://antigravity.google/docs/remote-control/) you operate the original computer. It must stay awake and connected. With [Remote Agents](https://antigravity.google/docs/remote-agents/) the work runs in a Google-managed environment. Attach the resources available to your account and check the setup there. A cloud browser opening `127.0.0.1` looks for a server in its own environment.

For a handoff, I would write down the branch and commit, the command `node --test search.test.mjs`, the six expected passes and the decision that `igdir` gives no results. If you kept the project local, the cloud agent will need an authorized copy of those files before it can reproduce the result.

My last check is to clear the search box. All three cities should return in their original spelling and order. If that works, you have verified something the first two failing tests couldn't tell you. The page can recover after a search with no matches.
