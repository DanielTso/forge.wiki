# Command Reference

Output of each command's `--help`, from forge v0.4.0.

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
  completion  Generate the autocompletion script for the specified shell
  help        Help about any command
  init        Scaffold a project in the current directory
  list        List available project types and licenses
  new         Create a new project in a new directory
  upgrade     Update an existing project's GitHub Actions (and safe tool versions) to forge's current ones

Flags:
  -h, --help      help for forge
  -v, --version   version for forge

Use "forge [command] --help" for more information about a command.
```

## `forge new`

```text
Create a new project named <name> in ./<name> (or under --output).

Run "forge new" with no arguments in a terminal to be prompted for each option;
pass --interactive to be prompted for whatever flags you left out, or --yes to
never be prompted.

Usage:
  forge new <name> [flags]

Examples:
  forge new                       # interactive
  forge new my-tool
  forge new my-api --type go-service --module github.com/me/my-api
  forge new my-lib -t go-lib -l Apache-2.0 --dry-run

Flags:
  -a, --author string        author / copyright holder (default: git user.name)
  -d, --description string   one-line project description
      --dry-run              print what would be created without writing anything
  -f, --force                overwrite files that already exist
      --go-version string    Go version for go.mod (default: version forge was built with)
  -h, --help                 help for new
  -i, --interactive          prompt for each option not given as a flag
  -l, --license string       license (Apache-2.0, BSD-3-Clause, MIT, none) (default "MIT")
  -m, --module string        Go module path (default: the project name)
      --no-git               do not run git init
  -o, --output string        parent directory in which to create the project (default ".")
  -t, --type string          project type (go-cli, go-service, go-lib, python, node, rust, typescript, deno, gleam, zig, bun, java, generic) (default "go-cli")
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
  -m, --module string        Go module path (default: the project name)
      --name string          project name (default: current directory name)
      --no-git               do not run git init
  -t, --type string          project type (go-cli, go-service, go-lib, python, node, rust, typescript, deno, gleam, zig, bun, java, generic) (default "go-cli")
  -y, --yes                  never prompt; use flags and defaults
```

## `forge add`

```text
Add individual components to the project in the current directory. The project
type is detected from its files (go.mod, pyproject.toml, package.json, Cargo.toml)
unless --type is given, so each component is tailored to the language.

Existing files are never overwritten unless --force is passed; if any would be,
nothing is written. Run "forge add" with no arguments to list the components.

Usage:
  forge add [component...] [flags]

Examples:
  forge add ci
  forge add dockerfile docs --dry-run
  forge add license --license Apache-2.0 --author "Jane Doe"

Flags:
  -a, --author string    author / copyright holder (default: git user.name)
      --dry-run          print what would be added without writing anything
  -f, --force            overwrite files that already exist
  -h, --help             help for add
  -l, --license string   license for the license component (default "MIT")
  -m, --module string    Go module path (default: read from go.mod)
      --name string      project name (default: detected, else the directory name)
  -t, --type string      project type (default: detected from the directory)
```

## `forge upgrade`

```text
Update the GitHub Actions pinned in the current project's .github/workflows/ to the
versions forge's templates use today (for example actions/checkout@v4 -> @v7).

Only the version on each "uses:" line changes; the rest of every workflow stays as you
wrote it. A pin that is already as new or newer is left alone, and pins to a commit SHA
or a branch are never touched. Tool versions set for an action are updated when the
update is compatible (gleam-version within 1.x); otherwise (Zig, Erlang/OTP, Java)
upgrade only reports the newer version, since moving to it can need code changes.
It also points out missing pieces you can add with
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

## `forge list`

Prints project types and licenses. No flags.

## `forge completion`

Prints a shell completion script: `forge completion bash|zsh|fish|powershell`. See [Installation](Installation#shell-completion-optional).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success (including `--dry-run`) |
| `1` | Any error: invalid name or type, file conflicts, unknown component, bad flags |
