# forge wiki

**forge** builds the skeleton of a new software project in about a second: folder layout, starter code with a passing test, README, LICENSE, CHANGELOG, docs, a Makefile and GitHub CI. Every project starts from the same professional baseline, whether you write the code yourself or an AI writes it for you.

```console
$ forge new todo-app
Created go-cli project "todo-app" in ./todo-app
$ cd todo-app && make test
ok   github.com/you/todo-app/internal/app   coverage: 100.0% of statements
```

## Start here

| If you want to… | Read |
|---|---|
| Install forge | [Installation](Installation) |
| Make your first project in 5 minutes | [Quick Start](Quick-Start) |
| Choose between 32 project types (Go, Go web apps with htmx, Python, FastAPI, Django, TypeScript, Next.js, Node web apps, Deno, Bun, Java, Rust, Gleam, Zig, Shell, Elixir, C#, C++, Ruby, PHP, Kotlin, Swift, Haskell, OCaml, Nim, Odin, Lua, OpenTofu…) | [Project Types](Project-Types) |
| Add CI, Dockerfile, `AGENTS.md` or a license to an existing project | [Adding Components](Adding-Components) |
| Check structure rules (`forge check`) or the Claude Code plugin | [Using forge with AI](Using-forge-with-AI) |
| Audit a project (`forge doctor`) or update CI and Dockerfiles (`forge upgrade`) | [Upgrading Projects](Upgrading-Projects) |
| Build with Claude Code, Codex, OpenCode, Antigravity, Gemini CLI, Copilot or Cursor (`forge mcp`, `AGENTS.md`) | [Using forge with AI](Using-forge-with-AI) |
| Look up a flag | [Command Reference](Command-Reference) |
| Understand what forge will and won't touch | [How forge Keeps You Safe](How-forge-Keeps-You-Safe) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Add your own templates or contribute | [Customizing Templates](Customizing-Templates) |

## What you get, every time

- **Starter code with a passing test**, so you have a working baseline before writing anything.
- **A Makefile** with the same commands in every language: `make test`, `make run`, `make check`, `make help`.
- **GitHub CI** that runs your tests and linters on every push.
- **Dependabot**, which opens weekly pull requests to keep dependencies and CI up to date.
- **Docs and housekeeping**: README, LICENSE (MIT, Apache-2.0 or BSD-3-Clause), CHANGELOG, CONTRIBUTING, `.gitignore`, `.editorconfig`, issue and PR templates.

All of this is tested: forge's test suite generates all 32 project types and runs each language's real tools on it (golangci-lint, ruff, mypy, pytest, `node --test`, cargo fmt, clippy, shellcheck, bats, mix test, dotnet test, ctest, `bundle exec rake test`, RuboCop, PHPUnit, PHPStan, `gradle check` (ktlint), `swift test`, `swift format`, busted, luacheck, StyLua, `cabal test` (hspec), HLint, Ormolu, `dune test` (alcotest), ocamlformat, `opam lint`, `nimble test`, nimpretty, `odin test`, odinfmt, `tofu test`, and more). A separate Docker test builds and runs every generated Dockerfile.
