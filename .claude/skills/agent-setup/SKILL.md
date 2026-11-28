---
name: agent-setup
description: Set-up skill for the agent builder. Walks the user through choosing a documentation provider (Confluence, Superhuman Docs, or Google Docs) and a Git provider (GitHub, GitLab, Bitbucket, or any other), checks and installs the dependencies each needs, and saves the choices to .claude/agent-builder.config.json. Use on first run, when agent-builder reports missing config, or when the user says "set up", "configure", or "switch provider".
---

# Agent Setup

Prepares everything `agent-builder` depends on. Safe to re-run: it reads the existing config and only changes what the user asks to change.

Provider details (tool names, CLI commands, fallbacks) live in `.claude/skills/agent-builder/providers.md`. Read it first.

## Steps

### 1. Read current state
Read `.claude/agent-builder.config.json` if present and show the user the current choices. Check which MCP connectors are available in this session (look for Confluence/Atlassian, Superhuman Docs, Google Drive/Docs tools) and which CLIs are installed (`git --version`, `gh --version`, `glab --version`, `bitbucket`/`curl` for APIs).

### 2. Choose the documentation provider
Ask the user (one question, with these options):
- **Superhuman Docs**
- **Confluence**
- **Google Docs**
- **Other / none**: the build log is written to `agent-builds/<name>/BUILD_LOG.md` in the repo.

Mark options whose connector is already available as "connected".

Then ask for the **parent page** where build logs go: a page URL (Superhuman Docs, Confluence, or Google Docs folder/doc). For Superhuman Docs decode it with `url_convert` (action `decode`, scope `page`) and confirm it is readable with `page_describe` before saving. Each build creates a child page under it.

### 3. Choose the Git provider
Ask the user (one question):
- **GitHub** (`gh`)
- **GitLab** (`glab`)
- **Bitbucket** (API/`git` only)
- **Other**: any host that speaks plain `git` (Gitea, Azure DevOps, self-hosted, ...). Ask for the host URL and how pull/merge requests are opened (CLI, web link, or none).

Also ask for the default remote (e.g. `origin`) and the default target branch.

### 4. Check and install dependencies
For each chosen provider, follow its checklist in `providers.md`:
- **Connector missing**: tell the user which connector to enable and where (never try to create accounts or accept terms for them). Continue with the fallback if they decline.
- **CLI missing**: show the install command (for example `brew install gh`) and run it only after the user says yes.
- **Not authenticated**: tell the user to run the login command themselves (for example `gh auth login`). Never ask for, type, or store passwords, tokens, or API keys.

Then run a safe verification for each: a read-only call (list or search a doc; `git ls-remote`, `gh auth status` / `glab auth status`).

### 4b. Databricks (only if bi-builder is installed)
Skip this step unless `.claude/skills/bi-builder/` exists. Command details live in `.claude/skills/bi-builder/databricks-reference.md`.
1. Check the CLI: `databricks --version`. If missing, show the install command for the user's platform and run it only after an explicit yes.
2. Ask for the CLI **profile** name, the SQL **warehouse id**, and the default **catalog** and **schema**. The host is optional and used only as a cross-check.
3. If the profile does not exist or is not valid (`databricks auth profiles`), tell the user to run `databricks auth login --host <host> --profile <p>` THEMSELVES. Never run it, never ask for tokens or passwords.
4. Run the read-only preflight with that profile: `databricks auth profiles`, `databricks current-user me --profile <p>`, `databricks warehouses list --profile <p>` (the warehouse id exists; report its state). Do not write the user name anywhere.
5. Explain the optional keys: `workspace_base_path` (default `/Workspace/Users/{current_user}/bi-builder`); `job_compute` is `serverless` (default) or the id of an existing cluster, used as the job task's `existing_cluster_id`; `default_target` (default `dev`) is the bundle target used for every deploy/validate/summary (a prod target still needs its own confirmation); `sql_row_limit` (default 1000) and `sql_wait_timeout` (default `30s`) bound the guarded read-only SQL.
6. Only with the user's confirmation, add the `databricks` block to `.claude/agent-builder.config.json` (see the example file for all keys and defaults).

### 5. Choose the self-adjust mode
Explain: if the agent builder cannot do a job (unsupported provider, a failing adapter, repeated QA failure caused by the builder itself), it can adjust itself, but only in a **local clone** and only after human approval. Ask for:
- the path or URL of the agent-builder repository to clone (default: this repo),
- whether self-adjust is `ask` (default, asks before each change), or `off`.

### 6. Save config
Write `.claude/agent-builder.config.json` (no secrets, ever):

```json
{
  "docs": { "provider": "superhuman | confluence | google-docs | file", "parent_url": "", "parent_uri": "" },
  "git": { "provider": "github | gitlab | bitbucket | other", "host": "", "remote": "origin", "default_branch": "main", "review_cli": "gh | glab | none" },
  "self_adjust": { "mode": "ask | off", "repo": "", "clone_dir": ".claude/.self-adjust" }
}
```

If step 4b ran, the file also holds the `databricks` block from `agent-builder.config.example.json` (profile name, ids and defaults only; never a token).

The file holds private doc URLs, so make sure `.claude/agent-builder.config.json` is in `.gitignore` (add it if not). `agent-builder.config.example.json` is the committed template.

### 7. Report
Show a table: dependency, status (ready / needs user action / using fallback), and the one thing the user must do next, if any. Then offer to run `agent-builder`.

## Rules
- Never enter or store credentials. Authentication is always done by the user.
- Never create accounts, accept terms, or change account settings for the user.
- Install software only after an explicit yes.
