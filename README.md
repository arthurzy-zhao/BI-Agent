# BI-Agent

A Claude Code skill (`bi-builder`) with three role agents that builds BI reports on **Databricks** from a plain-language requirement: a runnable **notebook**, an **AI/BI (Lakeview) dashboard**, or both, packaged as a Databricks Asset Bundle.

Workflow: Requirement Prompt -> Design (`bi-design`, Opus) -> Review -> Build (`bi-build`, Sonnet) -> QA (`bi-qa`, Opus, a different model from the builder) -> Review -> confirmed dev deploy -> Human Review -> Final Review -> Git. The build is logged to your configured docs provider.

## What's here

| Path | Role |
|---|---|
| `.claude/skills/bi-builder/SKILL.md` | Orchestrator skill |
| `.claude/skills/bi-builder/artifact-contract.md` | Shared contract: artifact choice, layout, manifest |
| `.claude/skills/bi-builder/databricks-reference.md` | Command lists (read-only vs mutating), SQL guard, templates |
| `.claude/agents/bi-design.md` | Design agent (read-only) |
| `.claude/agents/bi-build.md` | Build agent (never deploys) |
| `.claude/agents/bi-qa.md` | QA agent (read-only checks) |
| `.claude/agent-builder.config.example.json` | Config template with an empty `databricks` block |
| `.claude/skills/agent-setup/SKILL.md` | Setup skill with an optional Databricks step |

## Requirements

- [Claude Code](https://claude.com/claude-code)
- The `agent-builder` skill set (provides `providers.md`, `agent-builder` and `agent-enhance`): https://github.com/arthurzy-zhao/Claude-Code-Agent-Builder
- Databricks CLI (v1.28.0 was used for testing) and a logged-in profile. Log in yourself; no agent runs it for you:

  ```bash
  databricks auth login --host <your-workspace-url> --profile <profile>
  ```

- A SQL warehouse and Unity Catalog tables to report on. Local files must be loaded into Unity Catalog first.

## Install

1. Copy `.claude/skills/bi-builder/` and `.claude/agents/bi-*.md` into your project's `.claude/` (or `~/.claude/`).
2. Copy `.claude/agent-builder.config.example.json` to `.claude/agent-builder.config.json` and fill in `docs`, `git` and `databricks` (profile, warehouse_id, catalog, schema), or run the `agent-setup` skill. Never commit your filled-in config.
3. Ask Claude Code: "Build a dashboard of ... from catalog.schema.table".

## Safety

- Subagents use read-only Databricks commands only. SQL runs through a guard that allows SELECT, WITH, EXPLAIN, DESCRIBE and SHOW.
- Only the orchestrator deploys, and every workspace write (deploy, run, publish, destroy) needs your explicit confirmation.
- No agent handles tokens or passwords. Hosts, warehouse ids and user names come from your config and CLI profile, never from the files.
- Nothing is pushed to Git without your confirmation of the remote and branch.

## Known limits

- The `.lvdash.json` dashboard shape is checked structurally, but `databricks bundle validate` does not check dashboard content. It is proven only by a confirmed dev deploy and a `lakeview get` round trip.
