# Upgrading Projects

GitHub Actions, workflow runtimes, and Docker base images publish new versions regularly (`actions/checkout@v4` → `@v7`, `golang:1.22` → `golang:1.27`). Old pins keep working for a while, then start printing deprecation warnings or miss security fixes. `forge upgrade` moves an existing project's workflows and `Dockerfile` to the versions forge's templates use today, and `forge doctor` audits the whole project read-only.

```console
$ forge upgrade --dry-run
Would update 3 version(s):
  .github/workflows/ci.yml:18  actions/checkout  v4 -> v7
  .github/workflows/ci.yml:19  actions/setup-python  v5 -> v7
  Dockerfile:2  python  3.11-slim -> 3.13-slim (advisory)

Suggested: forge add dependabot

$ forge upgrade
Updated 2 version(s):
  ...
```

## What it changes, and what it never touches

| Changes | Leaves alone |
|---|---|
| The version after `@` on a `uses:` line, when it's an older major version (`@v4`, `@v5.0.1`) of an action forge's templates use | Everything else in the file: steps, comments, quotes, indentation, `--platform`, `AS` stage names |
| Compatible workflow tool versions (`deno-version`, `bun-version`, `gleam-version`) within the same major version | Pins that are already as new or newer (it never downgrades) |
| Compatible `Dockerfile` `FROM` base images (`golang`, `denoland/deno`, `oven/bun`) within the same major version | Pins to a commit SHA (`@0123abc…`), `@sha256:` digest, `:latest`, a branch, or mismatched image suffixes |
| | Unknown actions and base images, local actions (`./my-action`) |

It works on **any** project with `.github/workflows/` or a `Dockerfile`, whether or not forge made it. Run it twice and the second run reports *Everything in N file(s) is up to date.*

## Tool versions

Some actions take a tool version in their `with:` block (or a strategy `matrix`). `forge upgrade` treats them by how safe the update is:

| Setting | Action | What upgrade does |
|---|---|---|
| `gleam-version` | `erlef/setup-beam` | Updates within the same major version (1.x) |
| `deno-version` | `denoland/setup-deno` | Updates within the same major version |
| `bun-version` | `oven-sh/setup-bun` | Updates within the same major version |
| `go-version` | `actions/setup-go` | Reports the newer version as an advisory only |
| `node-version` | `actions/setup-node` | Reports the newer version as an advisory only |
| `python-version` | `actions/setup-python` | Reports the newer version as an advisory only |
| `otp-version` | `erlef/setup-beam` | Reports the newer version as an advisory only |
| `elixir-version` | `erlef/setup-beam` | Reports the newer version as an advisory only |
| `dotnet-version` | `actions/setup-dotnet` | Reports the newer version as an advisory only (wildcards such as `10.0.x` are understood and keep their `.x`) |
| `version` | `mlugg/setup-zig` | Reports the newer version as an advisory only: Zig's stdlib changes every release |
| `java-version` | `actions/setup-java` | Reports the newer version as an advisory only |
| `ruby-version` | `ruby/setup-ruby` | Reports the newer version as an advisory only |
| `php-version` | `shivammathur/setup-php` | Reports the newer version as an advisory only |
| `gradle-version` | `gradle/actions/setup-gradle` | Reports the newer version as an advisory only |
| `tofu_version` | `opentofu/setup-opentofu` | Reports the newer version as an advisory only (wildcards like `1.13.x` keep their `.x`) |
| `luaVersion` | `leafo/gh-actions-lua` | Reports the newer version as an advisory only (a matrix expression is left alone) |
| `version` | `JohnnyMorganz/stylua-action` | Reports the newer version as an advisory only: a new StyLua can reformat code |
| `version` | `haskell-actions/hlint-setup` | Reports the newer version as an advisory only: a new HLint can add hints |
| `version` | `haskell-actions/run-ormolu` | Reports the newer version as an advisory only: a new Ormolu can format differently |
| `ocaml-compiler` | `ocaml/setup-ocaml` | Reports the newer version as an advisory only: a new OCaml can need code changes |
| `nim-version` | `jiro4989/setup-nim-action` | Reports the newer version as an advisory only: a new Nim can change or deprecate APIs |

```console
Newer versions available (not changed):
  .github/workflows/ci.yml:12  mlugg/setup-zig version 0.16.0 -> 0.17.1 is available; update it by hand (it can need code changes)
```

## Dockerfile base images

`forge upgrade` applies the same safe-update policy to `FROM` lines in `Dockerfile`:

| Image | Policy |
|---|---|
| `golang`, `denoland/deno`, `oven/bun` | Updated within the same major version |
| `python`, `node`, `eclipse-temurin`, `maven` | Reported as advisories only (major/minor bumps can need code or dependency changes) |
| `alpine`, `debian` (`-slim`; codenames such as `bookworm` and `trixie` are understood), `mcr.microsoft.com/dotnet/sdk`, `mcr.microsoft.com/dotnet/runtime` | Reported as advisories only |
| `ruby` (`-slim`), `php` (`-cli`), `swift` (with or without `-slim`), `haskell` (`-slim-bookworm`), `nimlang/nim`, `ocaml/opam` (the distro part, as in `debian-13-ocaml-`, is kept) | Reported as advisories only |
| `gradle` (tags like `9.9.3-jdk25`: the Gradle version is tracked and the `-jdkNN` part is kept) | Reported as advisories only |

`composer:2`, `rust:1` and `gcr.io/distroless/*` are not tracked (floating major tag, or the Debian version is in the image name).

Digests (`@sha256:...`), `:latest`, non-numeric tags, and mismatched suffixes (such as `-alpine` when forge uses `-slim`) are never modified.

## Auditing with `forge doctor`

Before upgrading or adding components, run `forge doctor` for a read-only report of the current directory:

```console
$ forge doctor
Project type: go-cli
Name:         my-tool
Module:       github.com/you/my-tool
Go version:   1.27

Components (11/12 present):
  Missing: agents
  Run:     forge add agents
```

- Pass `--type <type>` (`-t`) to override project detection.
- Pass `--json` for machine-readable output (suitable for scripts and AI tools).
- `forge doctor` never modifies any files.

## Keeping current afterwards

If the project has no `.github/dependabot.yml`, `forge upgrade` suggests `forge add dependabot` (and `ci` for non-generic projects with no workflows). Dependabot then opens a pull request whenever an action (or a dependency) has a new version, so you rarely need `forge upgrade` again. Each forge release also updates its own templates, so `forge upgrade` with a newer forge brings newer pins.
