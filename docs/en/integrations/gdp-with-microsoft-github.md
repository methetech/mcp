# GDP with GitHub

> **Canonical Live Page:** https://mcp.methe.tech/gdp/with/microsoft/github  
> **Turkish Version:** [https://mcp.methe.tech/gdp/ile/microsoft/github](../../tr/integrations/gdp-with-microsoft-github.md)  
> **MCP `doc_id`:** `gdp-with-microsoft-github` · **Collection:** `integrations` · **Updated:** 2026-12-26

Review the patch and checks, choose the exact files to publish, then confirm which commit reached your GitHub branch. Supported nodes can also create a private remote for a new local repository.

---

**Repository publishing** — Review the patch and checks, choose the exact files to publish, then confirm which commit reached your GitHub branch. Supported nodes can also create a private remote for a new local repository.

## Technical Connection Profile

- **Direction:** GDP Node → GitHub remote
- **Channel:** `Git`
- **Authentication:** Local Git credentials and repository access
- **Authority:** Repository policy and authorized publication
- **Key GDP Tools:** `probe_git_publication_admission`, `request_git_publication`, `inspect_git_publication`
- **GitHub documentation:** https://docs.github.com/en/get-started/git-basics/managing-remote-repositories (The GDP workflow below starts from your approved local repository.)

## How It Works

### 1. Review the work

Read the diff and independent test results for the local repository.

### 2. Choose what to publish

Specify the exact file paths or the already applied GDP patch, then check the branch and remote.

### 3. Authorize the operation

Use the publication request that matches the reviewed paths and target.

### 4. Confirm remote HEAD

Read the publication receipt and compare the verified remote commit with the requested commit.

## Step-by-Step Setup

### 1. 1. Open the repository in GDP

Select the exact local repository. Confirm the branch and configured remote.

### 2. 2. Confirm your GitHub access

Confirm that the local environment has access to the target remote. For a new remote, check whether the selected GDP Node supports GitHub bootstrap.

### 3. 3. Review the publication

Inspect the diff and check receipts. Give GDP the reviewed file list or applied patch ID, then verify the exact target before authorizing publication.

## Example Starter Prompts

- **Review publication readiness:** "For [repository], review [paths] and check publication readiness for [branch] on [remote]. Show what would be included and make no changes."
- **Verify the published commit:** "Inspect GDP publication receipt [ID]. Compare the expected commit to the verified remote branch HEAD and report the evidence."

## Cross-Tool Handoff Recipes

### Prepare and test a patch
- **Flow:** Codex → GDP patch and checks → GitHub
- Use Codex for the repository work, then review the GDP patch and checks before publishing it.

### Follow a Git-connected Pages deployment
- **Flow:** GitHub commit → Pages deployment → Verify
- For a Git-connected Pages project, check the deployment and serving URL after verifying the remote commit.

## Local Security & Authority Boundaries

- Git credentials and publication decisions remain subject to local GDP policy and GitHub repository permissions.
- A verified remote commit establishes what was pushed. Deployment and CI status can be checked in their own systems.

> Independent integration built by Me the Tech. Not affiliated with or endorsed by Microsoft.

## Frequently Asked Questions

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
