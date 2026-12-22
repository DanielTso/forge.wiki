# Using forge with AI (vibe coding)

AI assistants write better code into a good structure. Without one, an AI invents a new layout every time, skips tests, and nothing catches it when a change breaks something. Starting with forge gives the AI:

- **A known layout** to follow, described in `docs/architecture.md` and `AGENTS.md`.
- **A working test to copy**, so new code comes with tests in the same style.
- **One command to check everything**, `make check`, which the AI can run after each change.
- **CI on GitHub** as a safety net for anything that slips through.

## Generate `AGENTS.md` for an existing project

Run `forge add agents` inside any project to write a project-tailored `AGENTS.md` (the exact build, test, lint and format commands, the layout and the conventions), read by Codex, OpenCode, Antigravity, Copilot and Cursor. It also writes a `CLAUDE.md` containing `@AGENTS.md`, because Claude Code reads `CLAUDE.md` (and skips `AGENTS.md` when one exists). If you already have a `CLAUDE.md`, forge keeps it, also with `--force`, and tells you to add the `@AGENTS.md` line. Gemini CLI reads `AGENTS.md` after you add `"context": {"fileName": ["AGENTS.md", "GEMINI.md"]}` to `.gemini/settings.json`.

## Run as an MCP server (`forge mcp`)

`forge mcp` runs `forge` as a zero-dependency stdio [Model Context Protocol](https://modelcontextprotocol.io) server (JSON-RPC 2.0) exposing six native tools:

| Tool | What it does |
|---|---|
| `list_types` | Lists all 32 project types, descriptions, and supported licenses |
| `doctor` | Audits a project directory for missing components and outdated CI/Docker pins |
| `new_project` | Scaffolds a new project with the same validation and safety checks as `forge new` |
| `add_components` | Adds components (e.g. `ci`, `dockerfile`, `agents`, `release`, `demo`, `check`) to an existing directory |
| `upgrade` | Checks or upgrades GitHub Actions, workflow tool versions, and Dockerfile base images |
| `check` | Runs the `.forge/check.json` structure rules and reports new violations (`dir`, `base`, `all`) |

Register it once in your agent:

| Agent | Command |
|---|---|
| Claude Code | `claude mcp add --scope project forge -- forge mcp` (writes `.mcp.json`; `--scope user` for all projects) |
| OpenAI Codex CLI | `codex mcp add forge -- forge mcp` |
| OpenCode | `opencode mcp add forge -- forge mcp` (`--global` for all projects) |
| Google Antigravity | `agy mcp add forge -- forge mcp` |
| Gemini CLI | `gemini mcp add forge forge mcp` (`-s user` for all projects) |
| GitHub Copilot CLI | `copilot mcp add forge -- forge mcp` |
| Cursor | put the JSON below in `.cursor/mcp.json` (or `~/.cursor/mcp.json`) |

Or add it to a config file. JSON (Claude Code `.mcp.json`, Cursor `.cursor/mcp.json`, Antigravity `.agents/mcp_config.json`, Gemini CLI `.gemini/settings.json`):

```json
{
  "mcpServers": {
    "forge": { "command": "forge", "args": ["mcp"] }
  }
}
```

Codex (`~/.codex/config.toml`, or `.codex/config.toml` in a trusted project):

```toml
[mcp_servers.forge]
command = "forge"
args = ["mcp"]
```

## Install the forge skill

[`skills/forge/`](https://github.com/DanielTso/forge/tree/main/skills/forge) teaches an agent forge's flags and habits (preview with `--dry-run`, never `--force` without asking). Copy or symlink it to `.agents/skills/forge` (Codex, OpenCode, Antigravity, Gemini CLI, Copilot CLI, Cursor) or `.claude/skills/forge` (Claude Code). For every project, use the same folders under your home directory (`~/.agents/skills/forge`, `~/.claude/skills/forge`), except Antigravity, whose global folder is `~/.gemini/config/skills/forge`.

## Prompts you can paste into Claude Code

Replace the words in CAPITALS.

**Start a new project**

> Use forge to create a new python project called MY-APP with the description "WHAT IT DOES". Read docs/architecture.md, then build that feature inside src/, add tests in tests/ for every function you write, and run make check until it passes.

**Fix up an existing folder**

> In this folder, run `forge add --dry-run` with ci, gitignore, license, dependabot and docs, show me what it would create, then add the ones that don't already exist.

**Add a feature safely**

> Add FEATURE. Follow the existing layout, write tests next to the existing ones, and run make check. Don't change files outside the source and test folders unless you tell me why.

**Ship it**

> Run make check. If anything fails, fix it. Then update CHANGELOG.md under "Unreleased" with what we built, commit everything, and show me the command to push to GitHub.

## Keep it clean while you build

`forge check` reads `.forge/check.json` and fails only on new problems: a file over 1000 lines that grew, code that imports a feature by a side door, or an import you forbade. Each feature folder (like `src/modules/trips`) exposes one entry file (`index.ts`, or `__init__.py` in Python), and code outside the folder should import only that file. By default only the files you changed are checked, and old problems show only with `forge check --all` and never block. `forge add check` adds the rules and a CI workflow.

In Claude Code, a plugin runs the check after each file edit Claude makes (Edit, Write, MultiEdit), so Claude hears about a new problem while it is small:

```text
/plugin marketplace add DanielTso/forge
/plugin install forge@forge
```

On Windows the hook runs in Git Bash, so `forge` must be on Git Bash's `PATH`. For a winget install, add `%LOCALAPPDATA%\Microsoft\WinGet\Links` to your Windows user `PATH` (Settings, then "Edit environment variables for your account"), then reopen Git Bash. If forge is not on Git Bash's `PATH`, the hook does nothing and says nothing. The 1000-line rule comes from [pstack](https://github.com/michael-denyer/pstack-claude)'s thermo-nuclear code-quality rubric (MIT, Lauren Tan and Michael Denyer).

## Tips

- **Keep `make check` green.** Ask the AI to run it after every change; it's the fastest way to catch a broken edit.
- **Let CI be the referee.** If CI fails on GitHub, paste the failing log into the chat and ask for a fix.
- **Read the Dependabot PRs.** Each one updates a single dependency; if CI passes on the PR, it's usually safe to merge.
- **Use `--dry-run`** whenever you're unsure what a forge command will do, or run **`forge doctor --json`** for a structured audit of a repo.
