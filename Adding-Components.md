# Adding Components

`forge add` drops any of 16 individual pieces into a project that **already exists**, whether forge made it or not. Run it from the project folder.

```console
$ forge add
COMPONENT     DESCRIPTION
ci            GitHub Actions CI workflow
dockerfile    Dockerfile and .dockerignore
license       LICENSE file (see --license)
gitignore     .gitignore for the project's language
editorconfig  .editorconfig
changelog     CHANGELOG.md (Keep a Changelog format)
contributing  CONTRIBUTING.md
dependabot    Dependabot config: weekly dependency and CI action updates
github        GitHub issue and pull request templates
docs          docs/ index and architecture page
makefile      Makefile with standard developer tasks
lint          Linter / formatter configuration
agents        AGENTS.md guide for AI coding agents (+ CLAUDE.md importing it)
release       Tag-triggered release workflow (GoReleaser for Go, cross-built archives for Rust)
demo          Per-OS VHS demo reels recorded and checked by a hand-started workflow
check         Structure inspector: .forge/check.json rules and a CI workflow (forge check)

Usage: forge add <component>...
```

## How it tailors the files

forge looks at the folder to work out the language:

| Found | Treated as |
|---|---|
| `go.mod` and a `cmd/` folder (or root `main.go`) | `go-cli` (the project name comes from `cmd/<name>` if there's one, or module base) |
| `go.mod`, no `cmd/` or root `main.go` | `go-lib` |
| `manage.py` that sets `DJANGO_SETTINGS_MODULE` | `django` (name from `[project]` in `pyproject.toml`, else the settings package; forge also reads the settings package, such as `config`, for the Dockerfile) |
| `pyproject.toml` with `[tool.fastapi]` or a `fastapi` dependency | `fastapi` (name read from `[project]`) |
| `pyproject.toml` | `python` (name read from `[project]`) |
| `deno.json` or `deno.jsonc` | `deno` (name read from `"name"`) |
| `bun.lock`, `bun.lockb`, `bunfig.toml`, or `"packageManager": "bun@…"` / `@types/bun` in `package.json` | `bun` (name read from `"name"`) |
| `pom.xml` | `java` (name read from `<artifactId>`) |
| `gleam.toml` | `gleam` (name read from top-level `name`) |
| `build.zig` | `zig` (name read from `build.zig.zon`) |
| `*.gemspec`, or `Gemfile` with a `Rakefile` or `config.ru` | `ruby` (name read from `exe/` or the gemspec; wins over `package.json`) |
| `composer.json` | `php` (name read from `"name"`; wins over `package.json`) |
| `package.json` with a `next.config.*` file or a `next` dependency | `nextjs` (name read from `"name"`) |
| `package.json` and `tsconfig.json` | `typescript` (name read from `"name"`) |
| `package.json` with `src/server.js` and `public/index.html` | `node-web` (name read from `"name"`) |
| `package.json` | `node` (name read from `"name"`) |
| `Cargo.toml` | `rust` (name read from `[package]`) |
| `mix.exs` | `elixir` (app name read from `mix.exs`) |
| `*.csproj`, `*.sln` or `*.slnx` | `csharp` |
| `CMakeLists.txt` | `cpp` (name read from `project(...)`) |
| `build.gradle.kts` or `build.gradle` that applies the Kotlin plugin | `kotlin` (name read from `settings.gradle.kts`; `pom.xml` still wins and means `java`) |
| `Package.swift` | `swift` (name read from the manifest) |
| `Gemfile` alone | `ruby`, only when no other manifest matches (React Native and fastlane repos carry a root `Gemfile` too) |
| a top-level `*.cabal` or `cabal.project` | `haskell`, also beside a `Gemfile`. The name comes from the top-level cabal file's `name:` field (else its file name, else the first package `cabal.project` lists, else the folder name: pass `--name` to choose); the executable from the first `executable` section of the local packages `cabal.project` lists in `packages` and `optional-packages` (default: the top-level `*.cabal` files; remote packages, paths outside the project and entries with four or more `/` are ignored). A library gets no run step and no Dockerfile; `cabal check` runs in each package folder whose name uses only letters, digits, `.`, `_`, `-` and `/` (others are left out), except with `--license none`, which leaves it out |
| `dune-project` | `ocaml`, also beside a `Gemfile`. The name comes from dune-project's top-level `(name ...)`, else the first top-level `*.opam` file, else the folder name; the command from the first public executable (`public_name`, or the first entry of `public_names` that is not `-`; quoted names and indented stanzas count, comments do not; a stanza with `enabled_if` only when no other has a public name) in the top-level `dune` file, then the `dune` files one folder down in name order (at most 64). A library gets no run step and no Dockerfile |
| a top-level `*.nimble` file | `nim`, also beside a `Gemfile`. The name comes from the nimble file's name; the command from `namedBin` (its first output name), else the first `bin` entry, built into `binDir` (a plain folder inside the project; else the project folder). A library gets no run step and no Dockerfile |
| `.odin` files in `src/` (or the project folder) | `odin`, also beside a `Gemfile`. Odin has no manifest: the main package is `src/` (else the project folder), a `tests/` folder with `.odin` files is the test package, otherwise the tests run from the main package; the command is `bin/<folder name>`. Without a `main` proc the package is a library: nothing is built or run and no Dockerfile is offered. A top-level `*.tf` file keeps the folder `opentofu` |
| a top-level `*.rockspec`, `.luacheckrc` or `.busted` | `lua` (name read from the rockspec's file name, spelled like the command in `bin/`); beats a lone `Gemfile`, `CMakeLists.txt` and `.shellcheckrc` |
| `.shellcheckrc` | `shell` |
| a top-level `*.tf` or `*.tofu` file | `opentofu`, only when nothing above matches (`*.tfvars` alone does not count) |
| none of these | `generic` |

So `forge add ci` gives a Python project a workflow that runs ruff, mypy and pytest, and a Rust project one that runs rustfmt, clippy and cargo test. Override detection with `--type`, and the name with `--name`.

## Interactive picker (`forge add -i`)

Run `forge add -i` (or `--interactive`) to pick from the missing compatible components for the current project interactively:

```console
$ forge add -i
  1) dependabot    Dependabot config: weekly dependency and CI action updates
  2) agents        AGENTS.md guide for AI coding agents (+ CLAUDE.md importing it)
Choose components (comma-separated numbers, "all", or blank to cancel): 1,2
```

Accepts comma- or space-separated numbers, `all`, or blank to cancel. (`-i` cannot be combined with explicit component arguments.)

## Examples

```console
$ forge add dockerfile ci --dry-run          # preview
Would add dockerfile, ci to this python project:
  .dockerignore
  Dockerfile
  .github/workflows/ci.yml  (exists: would need --force)

$ forge add dockerfile
Added dockerfile to this python project:
  .dockerignore
  Dockerfile

$ forge add agents                           # tailored AGENTS.md for AI assistants
$ forge add license --license Apache-2.0 --author "Jane Doe"
$ forge add dependabot github                # keep deps current + issue/PR templates
```

## Rules

- **Nothing is overwritten** unless you pass `--force`. If even one file already exists, forge writes nothing and lists the conflicts.
- **All-or-nothing:** a typo in any component name (`forge add docs nope`) aborts before anything is written.
- **Some pieces don't fit some types:** `release` works only for `go-cli`, `go-service`, `go-web` and `rust` (GoReleaser for Go, a build matrix for Rust); `demo` works only for `go-cli` and `rust`; `dockerfile` is refused for `go-lib`, `gleam`, `zig`, `elixir`, `opentofu` and `generic` projects; `ci` and `makefile` need a language (not `generic`); `lint` applies to languages with a separate linter config (`go-*`, `rust`, `node`, `typescript`, `shell`, `cpp`, `ruby`, `php`, `swift`; `kotlin` runs ktlint from Gradle and has no separate file).
