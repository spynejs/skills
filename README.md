# SpyneJS skills

Agent skills, a Kiro power and MCP setup files for coding agents working on a SpyneJS frontend application.

## Skills

| Skill | Use |
|---|---|
| `spynejs-create-app` | Create a SpyneJS application. |
| `spynejs-build` | Write or change SpyneJS code under the SpyneJS Grammar. |
| `spynejs-design-systems` | Add or change a component in an application made in Material Design 3, the Carbon-based design or Bootstrap 5. |
| `spynejs-deploy` | Build an application for deployment, and the serving rules a host must follow. |

Install them into a project:

```bash
npx skills add spynejs/skills
```

The installer asks which skills and which agents. To install all four for one agent without questions:

```bash
npx skills add spynejs/skills --skill '*' --agent claude-code --yes
```

## The MCP server

The skills name the tools of the SpyneJS MCP server, which is part of `spyne-cli` and starts with `npx -y spyne-cli mcp`. Each skill also gives the command to run where the server is not connected.

`setup/` has one file per agent, in the shape and at the path that agent reads. Copy the file into a project, or merge its `spynejs` entry into the file the project already has.

| Agent | File | Or the command |
|---|---|---|
| Claude Code | `setup/claude-code/.mcp.json` | `claude mcp add --transport stdio spynejs -- npx -y spyne-cli mcp` |
| Cursor | `setup/cursor/.cursor/mcp.json` | |
| VS Code | `setup/vscode/.vscode/mcp.json` | |
| Kiro | `setup/kiro/.kiro/settings/mcp.json` | |
| Gemini CLI | `setup/gemini-cli/.gemini/settings.json` | |
| Codex | `setup/codex/.codex/config.toml` | `codex mcp add spynejs -- npx -y spyne-cli mcp` |
| OpenCode | `setup/opencode/opencode.jsonc` | `opencode mcp add spynejs -- npx -y spyne-cli mcp` |

Add `--read-only` after `mcp` to leave out `create_app`, the one tool that makes a project.

Kiro starts the server from its file only in a folder it trusts and with MCP enabled; until then it loads nothing and reports no error.

## The Kiro power

This repository is also a Kiro power: `plugin.json`, `mcp.json`, `dev.kiro/` and `skills/`. In Kiro, open the Powers panel, choose "Add Custom Power", then "Import power from a repository URL", and give `https://github.com/spynejs/skills`.

## Tested

| Agent | Version | Date | What was run |
|---|---|---|---|
| Claude Code | 2.1.353 | 2026-12-19 | `skills` 1.11.0 installed the four skills into a project. With them and the MCP server, the agent created an application, added a page, and `run_checks` passed. |
| Kiro | not recorded | 2026-12-20 | The power was installed from this repository's URL, and a chat called a tool of the MCP server. Run by a maintainer; nothing more of it was recorded. |
| Kiro | 1.7.61 | 2026-12-21 | In a folder holding `setup/kiro/.kiro/settings/mcp.json` and the four files of `dev.kiro/steering/` copied to `.kiro/steering/`, Kiro connected to the server and listed its seven tools, and listed the four steering files under the workspace. No chat was run. |

Not tested: whether Kiro brings a steering file into a chat, whether the power installs its steering files, Cursor, VS Code, Gemini CLI, Codex, OpenCode, Windsurf. No setup file is given for Windsurf.

## Editing

Each topic is one file in `topics/`. `node scripts/build.mjs` writes `skills/`, `dev.kiro/`, `mcp.json` and `setup/` from them, and `node scripts/build.mjs --check` fails when a generated file is out of date. Do not edit a generated file.
