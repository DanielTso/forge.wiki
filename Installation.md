# Installation

## Option 1: with Go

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

Use the full name `DanielTso/forge/forge`: Homebrew's own `forge` is an unrelated program.

Update later with `brew upgrade --cask DanielTso/forge/forge`.

## Option 3: Scoop (Windows)

```powershell
scoop bucket add forge https://github.com/DanielTso/forge
scoop install forge/forge
```

Update later with `scoop update forge`.

## Option 4: Linux package (.deb, .rpm, .apk)

Each release has packages for amd64 and arm64; the commands below pick the right one. They put `forge` in `/usr/bin` and install bash, zsh and fish completions, so you can skip the shell-completion step below. Each recipe checks the download against `checksums.txt`, and every step runs only if the one before it worked, so nothing is installed from a corrupted or tampered download.

### Debian, Ubuntu, Linux Mint, Pop!_OS

```sh
U=https://github.com/DanielTso/forge/releases/latest/download
F=forge_linux_$(dpkg --print-architecture).deb    # amd64 or arm64
curl -fsSLO "$U/$F" && curl -fsSLO "$U/checksums.txt" &&
  grep " $F\$" checksums.txt | sha256sum -c - &&
  sudo apt install -y "./$F"
```

### Fedora, RHEL, Rocky, AlmaLinux, openSUSE

The `.rpm` is signed: the first command trusts forge's signing key (once). The install only runs if `rpm -K` reports `signatures OK` (older rpm versions, as on RHEL 9, would otherwise also pass a package that has no signature).

```sh
U=https://github.com/DanielTso/forge/releases/latest/download
F=forge_linux_$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/').rpm
sudo rpm --import https://raw.githubusercontent.com/DanielTso/forge/main/keys/forge-packages.asc
curl -fsSLO "$U/$F" && curl -fsSLO "$U/checksums.txt" &&
  grep " $F\$" checksums.txt | sha256sum -c - &&
  rpm -K "$F" | grep "signatures OK" && sudo rpm -Uvh "$F"
```

### Alpine

Run as root. The `.apk` is signed: the first command trusts forge's signing key (once), so `apk` verifies it.

```sh
U=https://github.com/DanielTso/forge/releases/latest/download
F=forge_linux_$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/').apk
wget -qO /etc/apk/keys/forge-packages.rsa.pub https://raw.githubusercontent.com/DanielTso/forge/main/keys/forge-packages.rsa.pub
wget -qO "$F" "$U/$F" && wget -qO checksums.txt "$U/checksums.txt" &&
  grep " $F\$" checksums.txt | sha256sum -c - &&
  apk add "./$F"
```

The key fingerprints are in [keys/README.md](https://github.com/DanielTso/forge/blob/main/keys/README.md).

To update, run the same commands again: `apt install`, `rpm -U` and `apk add` upgrade in place.

### Any Linux, without root

Puts the prebuilt binary in `~/.local/bin` (no `sudo`, any distribution):

```sh
U=https://github.com/DanielTso/forge/releases/latest/download
V=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/DanielTso/forge/releases/latest); V=${V##*/v}
F=forge_${V}_linux_$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/').tar.gz
curl -fsSLO "$U/$F" && curl -fsSLO "$U/checksums.txt" &&
  grep " $F\$" checksums.txt | sha256sum -c - &&
  mkdir -p ~/.local/bin && tar -xzf "$F" -C ~/.local/bin forge &&
  ~/.local/bin/forge --version
```

Then check that `command -v forge` prints the new `~/.local/bin/forge`. If it prints nothing (or an older copy elsewhere), put the folder first on your `PATH` by adding `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` (bash) or `~/.zshrc` (zsh), and open a new terminal.

## Option 5: download a ready-made binary (no Go needed)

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

## Option 6: Docker (no local install needed)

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
| `go-cli`, `go-service`, `go-web`, `go-lib` | Go; optionally [golangci-lint](https://golangci-lint.run) for `make lint` |
| `python` | Python 3.10+ (the Makefile creates a private `.venv`) |
| `fastapi` | Python 3.11+ (the Makefile creates a private `.venv`) |
| `django` | Python 3.12+ (the Makefile creates a private `.venv`) |
| `node`, `node-web` | Node.js 22+ |
| `typescript`, `nextjs` | Node.js 22+ |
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
| `opentofu` | [OpenTofu](https://opentofu.org) 1.6+ (CI uses 1.13), or Terraform |
| `haskell` | [GHC](https://www.haskell.org/ghc/) 9.10+ and [cabal](https://www.haskell.org/cabal/) (both from [GHCup](https://www.haskell.org/ghcup/)); [HLint](https://github.com/ndmitchell/hlint) and [Ormolu](https://github.com/tweag/ormolu) for `make check` |
| `ocaml` | OCaml 4.14+ and [opam](https://opam.ocaml.org/doc/Install.html) with an active switch (`eval $(opam env)`); `make install` adds dune, alcotest and ocamlformat |
| `nim` | [Nim](https://nim-lang.org/install.html) 2.2+ with nimble (nimpretty comes with Nim) |
| `odin` | The [Odin compiler](https://odin-lang.org/docs/install/) and clang (its linker); `make lint` also needs `odinfmt` from [ols](https://github.com/DanielGavin/ols) |
| `lua` | [Lua](https://www.lua.org) 5.1+ or LuaJIT, [LuaRocks](https://luarocks.org) (`make install` adds busted and luacheck) and [StyLua](https://github.com/JohnnyMorganz/StyLua) |
| Any `Dockerfile` | Docker |

Next: [Quick Start](Quick-Start)
