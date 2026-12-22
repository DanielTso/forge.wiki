# Command Reference

Output of each command's `--help`, from forge v0.22.0 (32 project types, 16 components).

## `forge `

```text
forge generates new projects with a sensible, conventional layout:
README, LICENSE, .gitignore, .editorconfig, CHANGELOG, contributing guide,
docs/, CI workflows, a Makefile and starter code with tests.

Run "forge list" to see the available project types.

Usage:
  forge [command]

Available Commands:
  add         Add standard pieces (CI, Dockerfile, ...) to an existing project
  check       Report new file-size and import-rule violations
  completion  Generate the autocompletion script for the specified shell
  doctor      Audit the current project for missing components and outdated versions
  help        Help about any command
  init        Scaffold a project in the current directory
  list        List available project types and licenses
  mcp         Run forge as an MCP (Model Context Protocol) stdio server
  new         Create a new project in a new directory
  upgrade     Update an existing project's GitHub Actions, safe tool versions, and Dockerfile base images

Flags:
  -h, --help      help for forge
  -v, --version   version for forge

Use "forge [command] --help" for more information about a command.
```

## `forge new`

```text
Create a new project named <name> in ./<name> (or under --output).

Run "forge new" with no arguments in a terminal to be prompted for each option;
pass --guide for a beginner-friendly goal-based wizard with a tour of the
created files, --interactive to be prompted for whatever flags you left out,
or --yes to never be prompted.

Usage:
  forge new <name> [flags]

Examples:
  forge new                       # interactive
  forge new --guide               # goal-based wizard + file tour
  forge new my-tool
  forge new my-api --type go-service --module github.com/me/my-api
  forge new my-lib -t go-lib -l Apache-2.0 --dry-run

Flags:
  -a, --author string        author / copyright holder (default: git user.name)
  -d, --description string   one-line project description
      --dry-run              print what would be created without writing anything
  -f, --force                overwrite files that already exist
      --go-version string    Go version for go.mod (default: version forge was built with)
      --guide                run a beginner-friendly goal-based wizard with a tour of created files
  -h, --help                 help for new
  -i, --interactive          prompt for each option not given as a flag
  -l, --license string       license (Apache-2.0, BSD-3-Clause, MIT, none) (default "MIT")
  -m, --module string        Go module path; for java/kotlin/php, github.com/<user>/<repo> sets the package or Composer vendor (default: the project name)
      --no-git               do not run git init
  -o, --output string        parent directory in which to create the project (default ".")
  -t, --type string          project type (go-cli, go-service, go-lib, python, node, rust, typescript, deno, gleam, zig, bun, java, shell, elixir, csharp, cpp, ruby, php, kotlin, swift, opentofu, node-web, nextjs, fastapi, django, go-web, lua, haskell, ocaml, nim, odin, generic) (default "go-cli")
  -y, --yes                  never prompt; use flags and defaults
```

## `forge init`

```text
Scaffold a project into the current directory, using the directory name as the
project name unless --name is given. Existing files are never overwritten unless
--force is passed; if any would be, nothing is written.

Run "forge init" with no flags in a terminal to be prompted for each option.

Usage:
  forge init [flags]

Examples:
  mkdir my-tool && cd my-tool && forge init
  forge init --type generic --name acme-docs

Flags:
  -a, --author string        author / copyright holder (default: git user.name)
  -d, --description string   one-line project description
      --dry-run              print what would be created without writing anything
  -f, --force                overwrite files that already exist
      --go-version string    Go version for go.mod (default: version forge was built with)
  -h, --help                 help for init
  -i, --interactive          prompt for each option not given as a flag
  -l, --license string       license (Apache-2.0, BSD-3-Clause, MIT, none) (default "MIT")
  -m, --module string        Go module path; for java/kotlin/php, github.com/<user>/<repo> sets the package or Composer vendor (default: the project name)
      --name string          project name (default: current directory name)
      --no-git               do not run git init
  -t, --type string          project type (go-cli, go-service, go-lib, python, node, rust, typescript, deno, gleam, zig, bun, java, shell, elixir, csharp, cpp, ruby, php, kotlin, swift, opentofu, node-web, nextjs, fastapi, django, go-web, lua, haskell, ocaml, nim, odin, generic) (default "go-cli")
  -y, --yes                  never prompt; use flags and defaults
```

## `forge add`

```text
Add individual components to the project in the current directory. The project
type is detected from its files (go.mod, pyproject.toml, tsconfig.json, deno.json,
bun.lock, package.json, Cargo.toml, pom.xml, gleam.toml, build.zig, mix.exs, *.csproj,
CMakeLists.txt, Gemfile, composer.json, build.gradle.kts, Package.swift, *.cabal,
cabal.project, dune-project, *.nimble, *.rockspec, .luacheckrc, *.odin files in src/ or the
project folder, *.tf, *.tofu;
package.json with src/server.js and public/index.html is node-web, with next.config.*
or a next dependency nextjs; pyproject.toml with [tool.fastapi] or a fastapi
dependency is fastapi; a Django manage.py is django) unless --type is given, so each
component is tailored to it.

Existing files are never overwritten unless --force is passed; if any would be,
nothing is written. "agents" writes AGENTS.md and a CLAUDE.md that imports it; an
existing CLAUDE.md is always kept. "release" writes a tag-triggered release workflow
(GoReleaser for go-cli, go-service and go-web; a build matrix for rust) and is refused
for other types, and also with --force where a GoReleaser config already exists under
another name (.goreleaser.yml or .config/goreleaser.y[a]ml). "demo" writes per-OS VHS reels
(docs/demo/) and a hand-started workflow that records and checks them, for go-cli and rust. forge
add never edits an existing file, so it prints what you still do by hand (a README line, .gitignore).
Run "forge add" with no arguments to list the components.

Usage:
  forge add [component...] [flags]

Examples:
  forge add ci
  forge add -i
  forge add dockerfile docs --dry-run
  forge add release
  forge add demo
  forge add license --license Apache-2.0 --author "Jane Doe"

Flags:
  -a, --author string    author / copyright holder (default: git user.name)
      --dry-run          print what would be added without writing anything
  -f, --force            overwrite files that already exist
  -h, --help             help for add
  -i, --interactive      interactively choose missing components to add
  -l, --license string   license for the license component (default "MIT")
  -m, --module string    Go module path (default: read from go.mod)
      --name string      project name (default: detected, else the directory name)
  -t, --type string      project type (default: detected from the directory)
```

## `forge upgrade`

```text
Update the GitHub Actions pinned in .github/workflows/ and base images in Dockerfile
to the versions forge's templates use today (for example actions/checkout@v4 -> @v7 or
golang:1.22 -> golang:1.27).

Only the version on each "uses:" or "FROM" line changes; the rest of every file stays as
you wrote it. Pins that are already as new or newer, commit SHAs, branches, image digests
(@sha256:...), and :latest tags are never touched. Compatible tool and base image updates
(such as Go, Deno, Bun, or Gleam within the same major version) are applied automatically;
others (Node, Python, Java, Zig, Erlang/OTP) are reported as advisories since moving to
them can need code changes. It also points out missing pieces you can add with
"forge add" (such as Dependabot, which keeps these versions current from then on).

Usage:
  forge upgrade [flags]

Examples:
  forge upgrade --dry-run   # show what would change
  forge upgrade

Flags:
      --dry-run   show what would change without writing anything
  -h, --help      help for upgrade
```

## `forge doctor`

```text
Inspect the project in the current directory and report its detected type,
missing forge components that can be added with "forge add", and outdated GitHub Actions,
tool versions, or Dockerfile base images that can be updated with "forge upgrade".

This command is read-only and never modifies any files.

Usage:
  forge doctor [flags]

Examples:
  forge doctor
  forge doctor --type go-service
  forge doctor --json

Flags:
  -h, --help          help for doctor
      --json          output the audit report as JSON
  -t, --type string   override the detected project type
```

## `forge check`

```text
Inspect a project's structure against its .forge/check.json rules and report
violations that are new since a git ref. Existing debt is listed but never blocks.

By default only files changed since HEAD are checked; --all checks every file.
Exit status is 1 when there is at least one new violation.

With --hook, forge check reads a Claude Code PostToolUse event from stdin and
exits 2 with the message on stderr when the edit introduced a violation.

Usage:
  forge check [dir] [flags]

Examples:
  forge check
  forge check ./my-project --all
  forge check --base origin/main
  forge check --json

Flags:
      --all           check every file, not only the changed ones
      --base string   git ref to compare against (default HEAD)
  -h, --help          help for check
      --hook          run as a Claude Code PostToolUse hook (reads the event from stdin)
      --json          output the report as JSON
```

## `forge mcp`

```text
Run forge as a Model Context Protocol (MCP) server over stdin/stdout using
newline-delimited JSON-RPC 2.0 messages. Exposes forge's scaffolding,
component addition, diagnostics, and upgrade operations as MCP tools.

Usage:
  forge mcp [flags]

Flags:
  -h, --help   help for mcp
```

## `forge list`

Prints all 32 project types and supported licenses. No flags.

## `forge completion`

Prints a shell completion script: `forge completion bash|zsh|fish|powershell`. See [Installation](Installation#shell-completion-optional).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success (including `--dry-run`) |
| `1` | Any error: invalid name or type, file conflicts, unknown component, bad flags |
