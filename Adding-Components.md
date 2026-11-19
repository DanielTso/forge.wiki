# Adding Components

`forge add` drops individual pieces into a project that **already exists**, whether forge made it or not. Run it from the project folder.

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

Usage: forge add <component>...
```

## How it tailors the files

forge looks at the folder to work out the language:

| Found | Treated as |
|---|---|
| `go.mod` and a `cmd/` folder | `go-cli` (the project name comes from `cmd/<name>` if there's exactly one) |
| `go.mod`, no `cmd/` | `go-lib` |
| `pyproject.toml` | `python` (name read from `[project]`) |
| `package.json` | `node` (name read from `"name"`) |
| `Cargo.toml` | `rust` (name read from `[package]`) |
| `deno.json` | `deno` |
| `bun.lock`, `bunfig.toml`, or `"packageManager": "bun@…"` in package.json | `bun` |
| `pom.xml` | `java` |
| `gleam.toml` | `gleam` (name read from the top-level `name`) |
| `build.zig` | `zig` (name read from `build.zig.zon`) |
| `package.json` and `tsconfig.json` | `typescript` (name read from `"name"`) |
| none of these | `generic` |

So `forge add ci` gives a Python project a workflow that runs ruff, mypy and pytest, and a Rust project one that runs rustfmt, clippy and cargo test. Override detection with `--type`, and the name with `--name`.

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

$ forge add license --license Apache-2.0 --author "Jane Doe"
$ forge add dependabot github                # keep deps current + issue/PR templates
```

## Rules

- **Nothing is overwritten** unless you pass `--force`. If even one file already exists, forge writes nothing and lists the conflicts.
- **All-or-nothing:** a typo in any component name (`forge add docs nope`) aborts before anything is written.
- **Some pieces don't fit some types:** `dockerfile` is refused for libraries, `gleam`, `zig` and `generic` projects; `ci` needs a language.
