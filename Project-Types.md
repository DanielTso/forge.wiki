# Project Types

Pick the type with `-t` / `--type` (default `go-cli`), or choose from the menu in `forge new`.

| Type | Best for |
|---|---|
| [`go-cli`](#go-cli) | A command-line program in Go. |
| [`go-service`](#go-service) | An HTTP API / web service in Go. |
| [`go-lib`](#go-lib) | A reusable Go package for other programs to import. |
| [`python`](#python) | A Python package with a command-line entry point. |
| [`node`](#node) | A Node.js command-line tool or library (ES modules). |
| [`rust`](#rust) | A Rust program with its logic in a library crate. |
| [`generic`](#generic) | Any language, or docs-only projects. |

## Files every type gets

| File | What it's for |
|---|---|
| `README.md` | The project's front page, with how-to-run instructions for its language |
| `LICENSE` | MIT, Apache-2.0 or BSD-3-Clause (or none), with your name and the year |
| `CHANGELOG.md` | What changed in each version ([Keep a Changelog](https://keepachangelog.com) format) |
| `CONTRIBUTING.md` | How others can help |
| `.gitignore` | Files git should never save: OS junk, secrets (`.env`), and the language's build output |
| `.editorconfig` | Consistent spacing and line endings in any editor |
| `docs/README.md`, `docs/architecture.md` | Documentation index and a map of the code layout |
| `.github/workflows/ci.yml` | GitHub runs your tests and linters on every push and pull request |
| `.github/dependabot.yml` | Weekly pull requests that update dependencies and CI actions |
| `.github/ISSUE_TEMPLATE/`, `pull_request_template.md` | Structured bug reports and PR checklists |

## go-cli

A command-line program in Go. `internal/app/app.go` is your code; `cmd/<name>/main.go` only wires it up (flags, exit codes, version info). Smallest Docker image: about 3.6 MB.

```sh
forge new my-go-cli -t go-cli
```

```text
my-go-cli
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   └── ci.yml
│   ├── dependabot.yml
│   └── pull_request_template.md
├── cmd
│   └── my-go-cli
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

9 directories, 18 files
```

**Common commands:** make test · make run · make build · make lint · make check

## go-service

An HTTP API / web service in Go. `internal/server/server.go` holds the routes; `GET /healthz` returns `{"status":"ok"}`. The server logs JSON, reads `ADDR` (default `:8080`) and shuts down cleanly on Ctrl-C or SIGTERM. Includes a Dockerfile that builds a non-root image of about 9 MB.

```sh
forge new my-go-service -t go-service
```

```text
my-go-service
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   └── ci.yml
│   ├── dependabot.yml
│   └── pull_request_template.md
├── cmd
│   └── my-go-service
│       └── main.go
├── docs
│   ├── README.md
│   └── architecture.md
├── internal
│   └── server
│       ├── server.go
│       └── server_test.go
├── .dockerignore
├── .editorconfig
├── .gitignore
├── .golangci.yml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Dockerfile
├── LICENSE
├── Makefile
├── README.md
└── go.mod

9 directories, 20 files
```

**Common commands:** make test · make run · make docker · make check

## go-lib

A reusable Go package for other programs to import. The package lives at the project root; `example_test.go` doubles as documentation on pkg.go.dev, and `examples/basic` is a runnable demo.

```sh
forge new my-go-lib -t go-lib
```

```text
my-go-lib
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   └── ci.yml
│   ├── dependabot.yml
│   └── pull_request_template.md
├── docs
│   ├── README.md
│   └── architecture.md
├── examples
│   └── basic
│       └── main.go
├── .editorconfig
├── .gitignore
├── .golangci.yml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── example_test.go
├── go.mod
├── mygolib.go
└── mygolib_test.go

7 directories, 19 files
```

**Common commands:** make test · make lint · make check

## python

A Python package with a command-line entry point. Code lives in `src/<name>/` (the *src layout*, which makes tests run against the installed package). Tests use pytest, style uses ruff, types use mypy (strict). Run `make install` first; it creates a private `.venv`.

```sh
forge new my-python -t python
```

```text
my-python
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   └── ci.yml
│   ├── dependabot.yml
│   └── pull_request_template.md
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── my_python
│       ├── __init__.py
│       ├── __main__.py
│       └── cli.py
├── tests
│   └── test_cli.py
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
└── pyproject.toml

8 directories, 18 files
```

**Common commands:** make install · make test · make run · make check

## node

A Node.js command-line tool or library (ES modules). `src/index.js` is the library, `bin/<name>.js` the command. Tests use Node's built-in runner, so `npm test` works with no downloads; ESLint checks style after `npm install`.

```sh
forge new my-node -t node
```

```text
my-node
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   └── ci.yml
│   ├── dependabot.yml
│   └── pull_request_template.md
├── bin
│   └── my-node.js
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── index.js
├── test
│   └── index.test.js
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── eslint.config.js
└── package.json

8 directories, 18 files
```

**Common commands:** make install · make test · make lint · make run

## rust

A Rust program with its logic in a library crate. `src/lib.rs` holds the logic (easy to unit-test); `src/main.rs` is a thin binary; `tests/cli.rs` runs the real compiled program. `make check` runs rustfmt, clippy (warnings are errors) and the tests.

```sh
forge new my-rust -t rust
```

```text
my-rust
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   └── ci.yml
│   ├── dependabot.yml
│   └── pull_request_template.md
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── lib.rs
│   └── main.rs
├── tests
│   └── cli.rs
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Cargo.toml
├── LICENSE
├── Makefile
├── README.md
└── rustfmt.toml

7 directories, 18 files
```

**Common commands:** make test · make run · make check

## generic

Any language, or docs-only projects. Only the shared, language-neutral files. Use it for documentation repos, or languages forge has no template for yet.

```sh
forge new my-generic -t generic
```

```text
my-generic
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── dependabot.yml
│   └── pull_request_template.md
├── docs
│   ├── README.md
│   └── architecture.md
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md

4 directories, 11 files
```

**Common commands:** (no Makefile)

To add a Dockerfile to `go-cli`, `python`, `node` or `rust` projects: `forge add dockerfile`. See [Adding Components](Adding-Components).
