# Quick Start

This walkthrough builds a small to-do app skeleton. Every block of output below was recorded from a real run.

## 1. See what you can make

```console
$ forge list
TYPE        DESCRIPTION
go-cli      Go command-line application (cmd/, internal/, Makefile, CI)
go-service  Go HTTP service with health check, graceful shutdown, Dockerfile
go-lib      Go library with examples and CI
python      Python package (src layout, pyproject.toml, pytest, ruff, mypy, CI)
node        Node.js CLI/library (ESM, node:test, ESLint, CI)
rust        Rust binary + library crate (cargo, rustfmt, clippy, CI)
typescript  TypeScript on Node (strict tsconfig, node:test, typescript-eslint, CI)
deno        Deno + TypeScript (built-in fmt, lint, check and test; no config)
gleam       Gleam on the Erlang VM (gleeunit tests, formatter, CI)
zig         Zig 0.17 executable + library module (zig build, tests, fmt, CI)
bun         Bun + TypeScript (bun:test, built-in type-check, single-binary build)
java        Java 25 with Maven (JUnit 6, runnable jar, CI)
shell       Bash CLI with shellcheck, shfmt and bats tests
elixir      Elixir Mix project with ExUnit and mix format
csharp      .NET 10 C# project with xUnit and dotnet format
cpp         C++20 CMake project with CTest and clang-format
ruby        Ruby gem with Bundler, Minitest and RuboCop
php         PHP Composer package (PSR-4, PHPUnit, PHPStan)
kotlin      Kotlin/JVM app with Gradle Kotlin DSL, JUnit and ktlint
swift       Swift package: executable + library, swift-testing, swift-format
opentofu    OpenTofu/Terraform module: variables, outputs, tofu test, tofu fmt
node-web    Node.js web app: HTML/CSS/JS frontend + zero-dependency node:http backend, Dockerfile
nextjs      Next.js app (App Router, React, TypeScript, route handlers, Vitest, ESLint, Dockerfile)
fastapi     FastAPI web API (src layout, pydantic models, pytest TestClient, ruff, mypy, Dockerfile)
django      Django web app (templates, admin, JSON API, pytest-django, ruff, mypy, Dockerfile)
go-web      Go web app: html/template pages + htmx, embedded assets, Dockerfile
lua         Lua module and command (LuaRocks rockspec, busted, luacheck, StyLua, CI)
haskell     Haskell library and command (Cabal, hspec, HLint, Ormolu, CI on GHC 9.10-9.14)
ocaml       OCaml library and command (dune, opam, alcotest, ocamlformat, CI on OCaml 4.14-5.5)
nim         Nim library and command (nimble, unittest, nimpretty, styleCheck, CI on Nim 2.2-2.4)
odin        Odin command and package (odin build, core:testing, odin check -vet, odinfmt, CI)
generic     Language-agnostic project: README, LICENSE, docs/, contributing guides

Licenses: Apache-2.0, BSD-3-Clause, MIT, none
```

## 2. Preview first (optional)

`--dry-run` shows what would be created without writing anything:

```console
$ forge new todo-app --dry-run
Would create go-cli project "todo-app" in ./todo-app:
  .editorconfig
  .github/ISSUE_TEMPLATE/bug_report.md
  .github/dependabot.yml
  ...
```

## 3. Create it

Run `forge new` with no arguments and answer the questions. Press <kbd>Enter</kbd> to accept the default shown in `[brackets]`.

```console
$ forge new
Let's set up your project (press Enter to accept the default).
Project name: todo-app
Project type:
  1) go-cli      Go command-line application (cmd/, internal/, Makefile, CI)
  2) go-service  Go HTTP service with health check, graceful shutdown, Dockerfile
  ...
Choose [1]: 1
Description: A tiny to-do list app
Go module path [todo-app]: github.com/you/todo-app
Author [Your Name]:
License (Apache-2.0, BSD-3-Clause, MIT, none) [MIT]:

Created go-cli project "todo-app" in ./todo-app
  ...
Initialized a git repository (branch: main).

Next steps:
  cd todo-app
  make test
  make run

Using an AI coding agent (Claude Code, Codex, Gemini CLI, ...)? In the project, run
  forge add agents -t go-cli --name todo-app -m github.com/you/todo-app
for an AGENTS.md (and a CLAUDE.md that imports it) describing its commands and layout.
```

Prefer one line? This does the same with defaults:

```sh
forge new todo-app -d "A tiny to-do list app" -m github.com/you/todo-app
```

Not sure which language or stack to pick? Run `forge new --guide` for a goal-based beginner wizard ("What are you building?" → matching stack → scaffold) followed by a tour of the files it created.

## 4. Look around

```text
todo-app
├── .forge
│   └── check.json
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   ├── ci.yml
│   │   └── forge-check.yml
│   ├── dependabot.yml
│   └── pull_request_template.md
├── cmd
│   └── todo-app
│       └── main.go
├── docs
│   ├── README.md
│   └── architecture.md
├── internal
│   └── app
│       ├── app.go
│       └── app_test.go
├── .editorconfig
├── .gitignore
├── .golangci.yml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
└── go.mod

10 directories, 20 files
```

The file you'll edit first is `internal/app/app.go`. The rest is scaffolding that keeps the project healthy; see [Project Types](Project-Types) for what each file does.

## 5. Run it

```console
$ cd todo-app
$ make test
go test -race -cover ./...
ok   github.com/you/todo-app/internal/app   1.023s   coverage: 100.0% of statements
$ make run
Hello from todo-app!
$ make help        # lists every shortcut
```

## 6. Publish it (optional)

forge already ran `git init`. To put the project on GitHub with the [GitHub CLI](https://cli.github.com):

```sh
git add -A && git commit -m "Initial scaffold from forge"
gh repo create todo-app --public --source . --push
```

The included CI workflow runs your tests on GitHub straight away. You can also run `forge doctor` anytime to check for missing components or outdated CI/Dockerfile versions.

Next: [Adding Components](Adding-Components) · [Using forge with AI](Using-forge-with-AI)
