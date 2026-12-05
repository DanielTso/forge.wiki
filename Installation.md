# Installation

## Option 1: with Go (recommended)

If you have [Go](https://go.dev/dl/) 1.27 or newer:

```sh
go install github.com/DanielTso/forge@latest
forge --version
```

`go install` puts the program in `~/go/bin` (Windows: `%USERPROFILE%\go\bin`). If your shell says `forge: command not found`, add that folder to your `PATH`, or open a new terminal.

## Option 2: Homebrew (macOS or Linux)

```sh
brew tap DanielTso/forge https://github.com/DanielTso/forge
brew install --cask DanielTso/forge/forge
```

Update later with `brew upgrade --cask DanielTso/forge/forge`.

## Option 3: download a ready-made binary (no Go needed)

1. Open the [latest release](https://github.com/DanielTso/forge/releases/latest).
2. Download the file for your system:

   | System | File |
   |---|---|
   | Windows (most PCs) | `forge_<version>_windows_amd64.zip` |
   | Mac with Apple chip (M1–M4) | `forge_<version>_darwin_arm64.tar.gz` |
   | Mac with Intel chip | `forge_<version>_darwin_amd64.tar.gz` |
   | Linux / WSL | `forge_<version>_linux_amd64.tar.gz` |

3. Unpack it and move `forge` (or `forge.exe`) into a folder on your `PATH`, e.g. `~/.local/bin` or `/usr/local/bin`.

To check the download wasn't corrupted, compare it against `checksums.txt` from the same release:

```sh
sha256sum -c --ignore-missing checksums.txt
```

## Option 4: Docker (no local install needed)

Run the multi-arch container image (`ghcr.io/danieltso/forge`, Alpine + `git`, non-root `65534:65534`) directly against your current folder:

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/work" -w /work ghcr.io/danieltso/forge new my-app -t python
```

## Shell completion (optional)

Lets you press <kbd>Tab</kbd> to complete commands, project types and licenses.

```sh
forge completion bash > ~/.local/share/bash-completion/completions/forge   # bash
forge completion zsh  > "${fpath[1]}/_forge"                               # zsh
forge completion fish > ~/.config/fish/completions/forge.fish              # fish
```

Open a new terminal, then try `forge new --type <Tab>`.

## Tools for the projects you generate

forge itself needs nothing else. To *run* the projects it creates you need that language's tools:

| Project type | Needs |
|---|---|
| `go-cli`, `go-service`, `go-lib` | Go; optionally [golangci-lint](https://golangci-lint.run) for `make lint` |
| `python` | Python 3.10+ (the Makefile creates a private `.venv`) |
| `node` | Node.js 20+ |
| `typescript` | Node.js 22+ |
| `deno` | [Deno](https://deno.com) 2.x |
| `bun` | [Bun](https://bun.sh) 1.4 |
| `java` | a JDK 25 (e.g. [Temurin](https://adoptium.net)) and [Maven](https://maven.apache.org) |
| `rust` | Rust via [rustup](https://rustup.rs) |
| `gleam` | [Gleam](https://gleam.run) and Erlang/OTP |
| `zig` | [Zig](https://ziglang.org) 0.17.1 |
| `shell` | Bash, [ShellCheck](https://www.shellcheck.net), [shfmt](https://github.com/mvdan/sh), and [bats-core](https://github.com/bats-core/bats-core) |
| `elixir` | [Elixir](https://elixir-lang.org) 1.20+ and Erlang/OTP 28 |
| `csharp` | [.NET 10 SDK](https://dotnet.microsoft.com) |
| `cpp` | C++20 compiler, [CMake](https://cmake.org) (with CTest), and `clang-format` |
| `ruby` | [Ruby](https://www.ruby-lang.org) 3.2+ (CI uses 4.0) and Bundler |
| `php` | [PHP](https://www.php.net) 8.4+ (CI uses 8.5) and [Composer](https://getcomposer.org) |
| `kotlin` | a JDK 25 and [Gradle](https://gradle.org) 9.9 (forge does not generate a Gradle wrapper; install Gradle or run `gradle wrapper`) |
| `swift` | [Swift](https://www.swift.org) 6.4 (includes SwiftPM, swift-testing and `swift-format`) |
| Any `Dockerfile` | Docker |

Next: [Quick Start](Quick-Start)
