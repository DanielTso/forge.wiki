# Project Types

forge v0.22.0 supports 32 project types. Pick the type with `-t` / `--type` (default `go-cli`), choose from the menu in `forge new`, or run `forge new --guide` to pick by goal.

| Type | Best for |
|---|---|
| [`go-cli`](#go-cli) | A command-line program in Go. |
| [`go-web`](#go-web) | A web app in Go: pages rendered on the server, made interactive with htmx. |
| [`go-service`](#go-service) | An HTTP API / web service in Go. |
| [`go-lib`](#go-lib) | A reusable Go package for other programs to import. |
| [`python`](#python) | A Python package with a command-line entry point. |
| [`fastapi`](#fastapi) | A Python web API with FastAPI. |
| [`django`](#django) | A Django web app: server-rendered pages, the admin site and a JSON API. |
| [`node-web`](#node-web) | A web app: HTML/CSS/JS frontend plus a Node.js backend. |
| [`nextjs`](#nextjs) | A Next.js web app: React pages plus API routes, in TypeScript. |
| [`node`](#node) | A Node.js command-line tool or library (ES modules). |
| [`rust`](#rust) | A Rust program with its logic in a library crate. |
| [`typescript`](#typescript) | TypeScript on Node.js, for CLIs, APIs and libraries. |
| [`deno`](#deno) | TypeScript with Deno, the all-in-one runtime. |
| [`bun`](#bun) | TypeScript with Bun, the fast all-in-one runtime. |
| [`java`](#java) | Java 25 with Maven. |
| [`gleam`](#gleam) | Gleam, a friendly type-safe language that runs on the Erlang VM. |
| [`zig`](#zig) | Zig, a fast systems language and a modern alternative to C. |
| [`shell`](#shell) | A POSIX/Bash command-line script with tests and linting. |
| [`elixir`](#elixir) | An Elixir Mix project with ExUnit tests. |
| [`csharp`](#csharp) | A .NET 10 C# project with xUnit tests. |
| [`cpp`](#cpp) | A C++20 CMake project with CTest and clang-format. |
| [`ruby`](#ruby) | A Ruby gem with Bundler, Minitest and RuboCop. |
| [`php`](#php) | A PHP Composer package with PHPUnit and PHPStan. |
| [`kotlin`](#kotlin) | A Kotlin/JVM app with Gradle Kotlin DSL, JUnit and ktlint. |
| [`swift`](#swift) | A Swift package with an executable, a library, swift-testing and swift-format. |
| [`opentofu`](#opentofu) | An OpenTofu/Terraform module with tofu test. |
| [`lua`](#lua) | A Lua module and command, packaged with LuaRocks. |
| [`haskell`](#haskell) | A Haskell library and command in one Cabal package. |
| [`ocaml`](#ocaml) | An OCaml library and command built with dune. |
| [`nim`](#nim) | A Nim library and command in one module, packaged with nimble. |
| [`odin`](#odin) | An Odin command and its library code in one package. |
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

10 directories, 20 files
```

**Common commands:** make test · make run · make build · make lint · make check

## go-web

A web app in Go: pages rendered on the server, made interactive with htmx. `internal/web/web.go` registers the routes: `/` renders the whole page from `internal/web/templates/index.html` (`html/template` escapes what it inserts), `/greeting` renders just an HTML fragment, and htmx (bundled in `internal/web/static/`, no JavaScript build step) fetches that fragment when the form is sent and swaps it into the page. Without JavaScript the same form loads the whole page, so it still works. Templates, CSS and htmx are embedded in the binary; a strict Content-Security-Policy allows scripts and styles only from the app. Logic without HTTP lives in `internal/greeting/`. Tests use `httptest`. The distroless Dockerfile serves on port 8080 as a non-root user. `make run`, then open http://localhost:8080.

```sh
forge new my-go-web -t go-web
```

```text
my-go-web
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
│   └── my-go-web
│       └── main.go
├── docs
│   ├── README.md
│   └── architecture.md
├── internal
│   ├── greeting
│   │   ├── greeting.go
│   │   └── greeting_test.go
│   └── web
│       ├── static
│       │   ├── favicon.svg
│       │   ├── htmx-2.0.11.min.js
│       │   └── style.css
│       ├── templates
│       │   ├── greeting.html
│       │   └── index.html
│       ├── web.go
│       └── web_test.go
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

13 directories, 29 files
```

**Common commands:** make test · make run · make lint · make check · make docker

## go-service

An HTTP API / web service in Go. `internal/server/server.go` holds the routes; `GET /healthz` returns `{"status":"ok"}`. The server logs JSON, reads `ADDR` (default `:8080`) and shuts down cleanly on Ctrl-C or SIGTERM. Includes a Dockerfile that builds a non-root image of about 9 MB.

```sh
forge new my-go-service -t go-service
```

```text
my-go-service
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

10 directories, 22 files
```

**Common commands:** make test · make run · make docker · make check

## go-lib

A reusable Go package for other programs to import. The package lives at the project root; `example_test.go` doubles as documentation on pkg.go.dev, and `examples/basic` is a runnable demo.

```sh
forge new my-go-lib -t go-lib
```

```text
my-go-lib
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

8 directories, 21 files
```

**Common commands:** make test · make lint · make check

## python

A Python package with a command-line entry point. Code lives in `src/<name>/` (the *src layout*, which makes tests run against the installed package). Tests use pytest, style uses ruff, types use mypy (strict). Run `make install` first; it creates a private `.venv`.

```sh
forge new my-python -t python
```

```text
my-python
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

9 directories, 20 files
```

**Common commands:** make install · make test · make run · make check

## fastapi

A Python web API with FastAPI. `src/<name>/main.py` holds the FastAPI `app`: each route has typed parameters and returns a pydantic model, so FastAPI validates requests and publishes interactive docs at `/docs`. Logic without HTTP lives in `greeting.py`. `tests/test_api.py` calls the app through `TestClient` (no server needed). `[tool.fastapi]` in `pyproject.toml` tells `fastapi dev` and `fastapi run` where the app is. ruff and strict mypy (with the pydantic plugin) check the code. The Dockerfile serves it on port 8000 as `nobody`. Run `make install`, then `make dev` and open http://localhost:8000/docs.

```sh
forge new my-fastapi -t fastapi
```

```text
my-fastapi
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── my_fastapi
│       ├── __init__.py
│       ├── greeting.py
│       └── main.py
├── tests
│   └── test_api.py
├── .dockerignore
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Dockerfile
├── LICENSE
├── Makefile
├── README.md
└── pyproject.toml

9 directories, 22 files
```

**Common commands:** make install · make dev · make test · make check · make run · make docker

## django

A Django web app: server-rendered pages, the admin site and a JSON API. `manage.py` is Django's command-line tool. `<name>/settings.py` reads what differs in production from `DJANGO_*` environment variables (secret key, debug, allowed hosts); `urls.py` maps `/`, `/api/greeting`, `/healthz` and `/admin/` to the views in `views.py`, and the page is a template in `<name>/templates/`. Logic without HTTP lives in `greeting.py`. WhiteNoise serves the CSS in `<name>/static/`. `tests/test_app.py` uses pytest-django's test client; ruff and strict mypy (django-stubs) check the code, and `make check` also runs Django's system check and fails on missing migrations. The Dockerfile collects static files, migrates the SQLite database and serves with gunicorn on port 8000 as `nobody`; it needs `DJANGO_SECRET_KEY`. Run `make install`, then `make dev` and open http://localhost:8000 (`make superuser` creates an admin login).

```sh
forge new my-django -t django
```

```text
my-django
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
├── docs
│   ├── README.md
│   └── architecture.md
├── my_django
│   ├── static
│   │   └── my_django
│   │       └── style.css
│   ├── templates
│   │   └── my_django
│   │       └── index.html
│   ├── __init__.py
│   ├── asgi.py
│   ├── greeting.py
│   ├── middleware.py
│   ├── settings.py
│   ├── urls.py
│   ├── views.py
│   └── wsgi.py
├── tests
│   ├── conftest.py
│   └── test_app.py
├── .dockerignore
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Dockerfile
├── LICENSE
├── Makefile
├── README.md
├── manage.py
└── pyproject.toml

12 directories, 31 files
```

**Common commands:** make install · make dev · make test · make check · make migrations · make migrate · make superuser · make docker

## node-web

A web app: HTML/CSS/JS frontend plus a Node.js backend. `public/` holds the page the browser loads (`index.html`, `css/styles.css`, `js/app.js`, no build step). `src/server.js` is a zero-dependency `node:http` server that serves `public/`, answers `/healthz` and a JSON API under `/api/`, refuses paths that leave `public/`, and shuts down cleanly. Logic without HTTP lives in `src/lib/`. `test/server.test.js` starts the real server and checks the page, the API and the path-traversal guard. A Dockerfile (port 3000, non-root) is included. `make run`, then open http://localhost:3000.

```sh
forge new my-node-web -t node-web
```

```text
my-node-web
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
├── docs
│   ├── README.md
│   └── architecture.md
├── public
│   ├── css
│   │   └── styles.css
│   ├── js
│   │   └── app.js
│   └── index.html
├── src
│   ├── lib
│   │   └── greeting.js
│   └── server.js
├── test
│   ├── greeting.test.js
│   └── server.test.js
├── .dockerignore
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Dockerfile
├── LICENSE
├── Makefile
├── README.md
├── eslint.config.js
└── package.json

12 directories, 26 files
```

**Common commands:** make install · make run · make dev · make test · make check · make docker

## nextjs

A Next.js web app: React pages plus API routes, in TypeScript. `app/` is the App Router: `layout.tsx` and `page.tsx` are React Server Components rendered on the server, `greeter.tsx` is a Client Component (`"use client"`) with the interactive form, and `app/api/greeting/route.ts` and `app/healthz/route.ts` are route handlers that answer JSON. Logic without React lives in `lib/`. `tests/` runs Vitest with jsdom and Testing Library. ESLint uses Next.js's rules, `make typecheck` runs `next typegen` then `tsc`, and TypeScript is pinned to 6.x for language-server support. The Dockerfile builds Next's standalone server (port 3000, non-root). Run `make install`, then `make dev` and open http://localhost:3000.

```sh
forge new my-nextjs -t nextjs
```

```text
my-nextjs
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
├── app
│   ├── api
│   │   └── greeting
│   │       └── route.ts
│   ├── healthz
│   │   └── route.ts
│   ├── globals.css
│   ├── greeter.tsx
│   ├── layout.tsx
│   └── page.tsx
├── docs
│   ├── README.md
│   └── architecture.md
├── lib
│   └── greeting.ts
├── public
│   └── robots.txt
├── tests
│   ├── api.test.ts
│   ├── greeter.test.tsx
│   └── greeting.test.ts
├── .dockerignore
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Dockerfile
├── LICENSE
├── Makefile
├── README.md
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
├── tsconfig.json
└── vitest.config.mts

13 directories, 34 files
```

**Common commands:** make install · make dev · make check · make build · make run · make docker

## node

A Node.js command-line tool or library (ES modules). `src/index.js` is the library, `bin/<name>.js` the command. Tests use Node's built-in runner, so `npm test` works with no downloads; ESLint checks style after `npm install`.

```sh
forge new my-node -t node
```

```text
my-node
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

9 directories, 20 files
```

**Common commands:** make install · make test · make lint · make run

## rust

A Rust program with its logic in a library crate. `src/lib.rs` holds the logic (easy to unit-test); `src/main.rs` is a thin binary; `tests/cli.rs` runs the real compiled program. `make check` runs rustfmt, clippy (warnings are errors) and the tests.

```sh
forge new my-rust -t rust
```

```text
my-rust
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

8 directories, 20 files
```

**Common commands:** make test · make run · make check

## typescript

TypeScript on Node.js, for CLIs, APIs and libraries. `src/` holds the code and `test/` the tests; `tsc` compiles both into `dist/` and Node's built-in test runner runs them. Strict compiler settings catch mistakes early, and ESLint uses typescript-eslint. TypeScript is pinned to 6.x because TypeScript 7 removed `tsserver`, which code-intelligence tools (including Claude's language server) still need. Run `make install` first.

```sh
forge new my-typescript -t typescript
```

```text
my-typescript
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── cli.ts
│   └── index.ts
├── test
│   └── index.test.ts
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── eslint.config.js
├── package.json
└── tsconfig.json

8 directories, 21 files
```

**Common commands:** make install · make test · make check · make run

## deno

TypeScript with Deno, the all-in-one runtime. No config to maintain: Deno has its own formatter, linter, type checker and test runner (`make check` runs all four). `main.ts` is the entry point and `src/` holds the code, with `*_test.ts` files beside it. `make build` compiles a single standalone binary.

```sh
forge new my-deno -t deno
```

```text
my-deno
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── greet.ts
│   └── greet_test.ts
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── deno.json
├── main.ts
└── main_test.ts

7 directories, 20 files
```

**Common commands:** make run · make test · make check · make build

## bun

TypeScript with Bun, the fast all-in-one runtime. Bun runs TypeScript directly, so there is no build step: `src/cli.ts` is the program and `src/index.ts` the library, with `bun:test` tests beside them. Type-checking is built in (`bun check`), and `make build` compiles a single standalone binary. The Bun version is pinned in `package.json` (`packageManager`), which CI installs.

```sh
forge new my-bun -t bun
```

```text
my-bun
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── cli.ts
│   ├── index.test.ts
│   └── index.ts
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── package.json
└── tsconfig.json

7 directories, 20 files
```

**Common commands:** make install · make test · make check · make run · make build

## java

Java 25 with Maven. `App.java` holds the program and JUnit 6 tests live under `src/test/java`. `make run` builds a runnable jar. The Java package comes from the module path: `-m github.com/<user>/<repo>` gives `io.github.<user>.<name>`, otherwise `com.example.<name>`.

```sh
forge new my-java -t java
```

```text
my-java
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── main
│   │   └── java
│   │       └── io
│   │           └── github
│   │               └── you
│   │                   └── myjava
│   │                       └── App.java
│   └── test
│       └── java
│           └── io
│               └── github
│                   └── you
│                       └── myjava
│                           └── AppTest.java
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
└── pom.xml

19 directories, 18 files
```

**Common commands:** make test · make check · make run

## gleam

Gleam, a friendly type-safe language that runs on the Erlang VM. `src/<name>.gleam` holds the code, and tests in `test/` use gleeunit (public functions ending in `_test`). The formatter is part of the compiler, and dependencies come from Hex. Needs Gleam and Erlang/OTP installed.

```sh
forge new my-gleam -t gleam
```

```text
my-gleam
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── my_gleam.gleam
├── test
│   └── my_gleam_test.gleam
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
└── gleam.toml

8 directories, 18 files
```

**Common commands:** make run · make test · make check

## zig

Zig, a fast systems language and a modern alternative to C. `src/root.zig` is the library (with its tests inline) and `src/main.zig` is the program. `build.zig` defines `zig build`, `zig build run` and `zig build test`. `build.zig.zon` holds the package name and a generated fingerprint that Zig requires. Targets Zig 0.17.1; Zig is pre-1.0, so expect template updates as it changes.

```sh
forge new my-zig -t zig
```

```text
my-zig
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── main.zig
│   └── root.zig
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── build.zig
└── build.zig.zon

7 directories, 19 files
```

**Common commands:** make run · make test · make check · make build

## shell

A POSIX/Bash command-line script with tests and linting. `bin/<name>` is the CLI script (strict mode with `set -euo pipefail` applies only when it is executed, so tests can source it); `tests/<name>.bats` runs automated Bats tests. `make lint` runs ShellCheck and `shfmt -d`.

```sh
forge new my-shell -t shell
```

```text
my-shell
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
├── bin
│   └── my-shell
├── docs
│   ├── README.md
│   └── architecture.md
├── tests
│   └── my-shell.bats
├── .editorconfig
├── .gitignore
├── .shellcheckrc
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
└── README.md

8 directories, 18 files
```

**Common commands:** make run · make test · make lint · make fmt · make check

## elixir

An Elixir Mix project with ExUnit tests. `lib/<snake>.ex` defines the `<Pascal>` module and `test/<snake>_test.exs` runs ExUnit tests. `mix format` checks formatting, and CI runs via `erlef/setup-beam`.

```sh
forge new my-elixir -t elixir
```

```text
my-elixir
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
├── docs
│   ├── README.md
│   └── architecture.md
├── lib
│   └── my_elixir.ex
├── test
│   ├── my_elixir_test.exs
│   └── test_helper.exs
├── .editorconfig
├── .formatter.exs
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
└── mix.exs

8 directories, 20 files
```

**Common commands:** make run · make test · make fmt · make check

## csharp

A .NET 10 C# project with xUnit tests. `src/<Pascal>/` holds `Program.cs` and `Greeter.cs`, `tests/<Pascal>.Tests/` runs xUnit tests, and `<Pascal>.slnx` ties the solution together. Includes NuGet Dependabot; `make check` runs `dotnet format --verify-no-changes` and then the tests.

```sh
forge new my-csharp -t csharp
```

```text
my-csharp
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── MyCsharp
│       ├── Greeter.cs
│       ├── MyCsharp.csproj
│       └── Program.cs
├── tests
│   └── MyCsharp.Tests
│       ├── GreeterTests.cs
│       └── MyCsharp.Tests.csproj
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── MyCsharp.slnx
└── README.md

10 directories, 21 files
```

**Common commands:** make build · make run · make test · make fmt · make check

## cpp

A C++20 CMake project with CTest and clang-format. `include/<snake>/greeter.hpp` and `src/` hold the library and executable, `tests/greeter_test.cpp` runs via CTest, and `CMakePresets.json` configures the `default` (Debug) preset. `make check` verifies formatting with `clang-format` and then runs the tests.

```sh
forge new my-cpp -t cpp
```

```text
my-cpp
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
├── docs
│   ├── README.md
│   └── architecture.md
├── include
│   └── my_cpp
│       └── greeter.hpp
├── src
│   ├── greeter.cpp
│   └── main.cpp
├── tests
│   └── greeter_test.cpp
├── .clang-format
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CMakeLists.txt
├── CMakePresets.json
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
└── README.md

10 directories, 22 files
```

**Common commands:** make build · make run · make test · make fmt · make check

## ruby

A Ruby gem with Bundler, Minitest and RuboCop. `lib/<snake>.rb` defines the `<Pascal>` module, `exe/<name>` is the command, and `test/<snake>_test.rb` runs Minitest through `bundle exec rake test`. RuboCop (`.rubocop.yml`) checks style. Targets Ruby 4.0 (the gemspec allows 3.2+). Run `make install` first. Names that clash with Ruby core or its tooling (`array`, `kernel`, `bundler`, `minitest`, `rake`, `rubocop`) are refused when creating a project.

```sh
forge new my-ruby -t ruby
```

```text
my-ruby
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
├── docs
│   ├── README.md
│   └── architecture.md
├── exe
│   └── my-ruby
├── lib
│   ├── my_ruby
│   │   └── version.rb
│   └── my_ruby.rb
├── test
│   ├── my_ruby_test.rb
│   └── test_helper.rb
├── .editorconfig
├── .gitignore
├── .rubocop.yml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Gemfile
├── LICENSE
├── Makefile
├── README.md
├── Rakefile
└── my_ruby.gemspec

10 directories, 24 files
```

**Common commands:** make install · make run · make test · make lint · make fmt · make check

## php

A PHP Composer package with PHPUnit and PHPStan. `src/Greeter.php` is the library (PSR-4 autoloaded), `bin/<name>` is the command, and `tests/GreeterTest.php` runs PHPUnit 13. PHPStan runs at level max, and `composer validate --strict` checks `composer.json`. CI uses PHP 8.5; the package requires 8.4 or newer. The namespace is `<Vendor>\<Pascal>`: the vendor comes from a `github.com` module path (`-m github.com/you/x` gives `You\X`), otherwise it is `App`. Run `make install` first.

```sh
forge new my-php -t php
```

```text
my-php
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
├── bin
│   └── my-php
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── Greeter.php
├── tests
│   └── GreeterTest.php
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── composer.json
├── phpstan.dist.neon
└── phpunit.xml.dist

9 directories, 21 files
```

**Common commands:** make install · make run · make test · make lint · make check

## kotlin

A Kotlin/JVM app with Gradle Kotlin DSL, JUnit and ktlint. `src/main/kotlin/<package>/App.kt` holds the code and `src/test/kotlin/<package>/AppTest.kt` the JUnit 6 tests. `build.gradle.kts` uses Kotlin 2.4 on JDK 25 with the `application` plugin and ktlint, and `make check` runs `gradle check`. forge does not generate a Gradle wrapper (Gradle 9.9 must be installed, or run `gradle wrapper`). The package comes from the module path like `java`: `-m github.com/<user>/<repo>` gives `io.github.<user>.<name>`, otherwise `com.example.<name>`. Package segments that are Kotlin keywords (`fun`, `object`, …) are refused when creating a project.

```sh
forge new my-kotlin -t kotlin
```

```text
my-kotlin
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── main
│   │   └── kotlin
│   │       └── io
│   │           └── github
│   │               └── you
│   │                   └── mykotlin
│   │                       └── App.kt
│   └── test
│       └── kotlin
│           └── io
│               └── github
│                   └── you
│                       └── mykotlin
│                           └── AppTest.kt
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── build.gradle.kts
├── gradle.properties
└── settings.gradle.kts

19 directories, 20 files
```

**Common commands:** make build · make run · make test · make fmt · make lint · make check

## swift

A Swift package with an executable, a library, swift-testing and swift-format. `Sources/<Pascal>/` is the library, `Sources/<Pascal>CLI/main.swift` the executable, and `Tests/<Pascal>Tests/` runs swift-testing. `.swift-format` configures the formatter, and `make lint` fails on any warning. Targets Swift 6.4; CI runs inside the `swift:6.4` container. Module names that clash with the toolchain (`Swift`, `Foundation`, `XCTest`, `Testing`, `Dispatch`) are refused when creating a project.

```sh
forge new my-swift -t swift
```

```text
my-swift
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
├── Sources
│   ├── MySwift
│   │   └── Greeting.swift
│   └── MySwiftCLI
│       └── main.swift
├── Tests
│   └── MySwiftTests
│       └── GreetingTests.swift
├── docs
│   ├── README.md
│   └── architecture.md
├── .editorconfig
├── .gitignore
├── .swift-format
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── Package.swift
└── README.md

11 directories, 20 files
```

**Common commands:** make build · make run · make test · make fmt · make lint · make check

## opentofu

An OpenTofu/Terraform module with tofu test. `variables.tf` declares the inputs (with validation), `main.tf` holds the logic, `outputs.tf` the outputs and `versions.tf` the required OpenTofu version. `tests/greeting.tftest.hcl` runs plan-only `tofu test` checks, so no providers or cloud account are needed. `make check` runs `tofu fmt -check`, `tofu validate` and the tests. With Terraform instead of OpenTofu, run `make check TOFU=terraform`. Careful: `tofu test` applies (creates real resources for) any run without `command = plan`, so keep test runs plan-only unless you mean it. There is no Dockerfile for this type.

```sh
forge new my-opentofu -t opentofu
```

```text
my-opentofu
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
├── docs
│   ├── README.md
│   └── architecture.md
├── tests
│   └── greeting.tftest.hcl
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── main.tf
├── outputs.tf
├── variables.tf
└── versions.tf

7 directories, 20 files
```

**Common commands:** make init · make fmt · make lint · make test · make check

## lua

A Lua module and command, packaged with LuaRocks. `src/<snake>.lua` is the module, `bin/<name>.lua` the command, and `spec/` holds the busted specs (`.busted` puts `src/` on the module path). `<name>-dev-1.rockspec` (lowercase, as LuaRocks requires) lists the module, the command and the dependencies, so `luarocks make` installs both. luacheck uses the `min` standard, so the code keeps running on Lua 5.1 through 5.5 and LuaJIT; CI tests 5.4, 5.5 and LuaJIT, and lints on 5.4 (luacheck 1.2 does not run on 5.5 yet; on 5.5 `make install` takes luacheck's development version, which does). StyLua formats the code. `forge add dockerfile` builds the rock on Alpine into a ~10 MB image.

```sh
forge new my-lua -t lua
```

```text
my-lua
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
├── bin
│   └── my-lua.lua
├── docs
│   ├── README.md
│   └── architecture.md
├── spec
│   └── my_lua_spec.lua
├── src
│   └── my_lua.lua
├── .busted
├── .editorconfig
├── .gitignore
├── .luacheckrc
├── .stylua.toml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
└── my-lua-dev-1.rockspec

9 directories, 22 files
```

**Common commands:** `make install`, `make test`, `make run`, `make check`, `make rock`

## haskell

A Haskell library and command in one Cabal package. `src/<Pascal>.hs` is the library module, `app/Main.hs` the command and `test/Main.hs` the hspec tests. `<name>.cabal` (with `.`/`_` turned into `-`, as Cabal requires) describes all three, uses the GHC2021 language edition and turns on `-Wall` and `-Wunused-packages`; `cabal.project` builds the tests too. HLint (CI fails on any hint) and Ormolu check the code, `cabal check` the package description. CI builds and tests on GHC 9.10, 9.12 and 9.14 and caches the cabal store. `forge add dockerfile` builds with the official `haskell` image and runs the binary on `debian:13-slim`.

```sh
forge new my-haskell -t haskell
```

```text
my-haskell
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
├── app
│   └── Main.hs
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── MyHaskell.hs
├── test
│   └── Main.hs
├── .editorconfig
├── .gitignore
├── .hlint.yaml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── cabal.project
└── my-haskell.cabal

9 directories, 21 files
```

**Common commands:** `make install`, `make test`, `make run`, `make check`

## ocaml

An OCaml library and command built with dune. `lib/<snake>.ml` is the library (dune wraps it as module `<Snake>`), `lib/<snake>.mli` its interface, `bin/main.ml` the command and `test/test_<snake>.ml` the alcotest tests. `<name>.opam` (lowercase, with `.` turned into `-`, as opam requires) lists the dependencies; `dune-project` sets the dune version and formats only OCaml code. dune's default dev profile turns warnings into errors, ocamlformat (version in `.ocamlformat`) checks the formatting and `opam lint` the opam file. CI builds and tests on OCaml 4.14, 5.4 and 5.5 and lints with setup-ocaml's lint-fmt and lint-opam. `forge add dockerfile` builds with `ocaml/opam` and runs the binary on `debian:13-slim`.

```sh
forge new my-ocaml -t ocaml
```

```text
my-ocaml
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
├── bin
│   ├── dune
│   └── main.ml
├── docs
│   ├── README.md
│   └── architecture.md
├── lib
│   ├── dune
│   ├── my_ocaml.ml
│   └── my_ocaml.mli
├── test
│   ├── dune
│   └── test_my_ocaml.ml
├── .editorconfig
├── .gitignore
├── .ocamlformat
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── dune-project
└── my-ocaml.opam

9 directories, 25 files
```

**Common commands:** `make install`, `make test`, `make run`, `make check`

## nim

A Nim library and command in one module, packaged with nimble. `src/<snake>.nim` holds the library (exported procs end in `*`) and, under `when isMainModule`, the command; `tests/test_<snake>.nim` has the `std/unittest` tests (`tests/config.nims` puts `src/` on the path) and `<snake>.nimble` describes the package (Nim modules are identifiers, so the package, module and command use the snake_case name). `nim check --styleCheck:error` checks every module and refuses an identifier spelled two ways; nimpretty checks the formatting. CI builds and tests on Nim 2.2 and 2.4. `forge add dockerfile` builds with `nimlang/nim` and runs the binary on `debian:13-slim`.

```sh
forge new my-nim -t nim
```

```text
my-nim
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   └── my_nim.nim
├── tests
│   ├── config.nims
│   └── test_my_nim.nim
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
├── config.nims
└── my_nim.nimble

8 directories, 20 files
```

**Common commands:** `make test`, `make run`, `make check`

## odin

An Odin command and its library code in one package. `src/greeting.odin` holds the library code and `src/main.odin` the command, one package named after the snake_case name (an Odin package is a folder); the command is built to `bin/<name>`. `tests/greeting_test.odin` is a `core:testing` package of its own that imports `src` as `lib`. `make lint` runs `odin check -vet -strict-style` (an unused import or variable is an error) and compares every file with odinfmt's output. Odin has no package manager and tags a release every month (`dev-YYYY-MM`): CI installs the pinned release with `laytan/setup-odin`. `forge add dockerfile` downloads that release (checksum-verified), builds with clang on `debian:13-slim` and runs the binary as a non-root user.

```sh
forge new my-odin -t odin
```

```text
my-odin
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
├── docs
│   ├── README.md
│   └── architecture.md
├── src
│   ├── greeting.odin
│   └── main.odin
├── tests
│   └── greeting_test.odin
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
└── README.md

8 directories, 18 files
```

**Common commands:** `make test`, `make run`, `make check`

## generic

Any language, or docs-only projects. Only the shared, language-neutral files. Use it for documentation repos, or languages forge has no template for yet.

```sh
forge new my-generic -t generic
```

```text
my-generic
├── .forge
│   └── check.json
├── .github
│   ├── ISSUE_TEMPLATE
│   │   └── bug_report.md
│   ├── workflows
│   │   └── forge-check.yml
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

6 directories, 13 files
```

**Common commands:** (no Makefile)

To add a Dockerfile to `go-cli`, `python`, `node`, `typescript`, `deno`, `bun`, `java`, `rust`, `shell`, `csharp`, `cpp`, `ruby`, `php`, `kotlin`, `swift`, `haskell`, `ocaml`, `nim`, `odin` or `lua` projects: `forge add dockerfile` (`go-service`, `go-web`, `node-web`, `nextjs`, `fastapi` and `django` already include one). See [Adding Components](Adding-Components).
