# How forge Keeps You Safe

forge is designed so it's hard to lose work.

| Guarantee | Details |
|---|---|
| **Never overwrites** | If any file it wants to write already exists, `new`, `init` and `add` stop **before writing anything** and list the conflicts. Use `--force` only when you mean it. They also stop before writing anything when a file sits where forge needs a folder. |
| **Atomic & symlink-safe writes** | `new`, `init`, `add` and `upgrade` write via temporary files and refuse to write through symlinks or, on Windows, junctions. |
| **Read-only audit** | `forge doctor` never modifies any files. |
| **Preview everything** | `--dry-run` prints the full plan and marks files that already exist. |
| **No half-finished results** | Inputs are all checked first (name, type, license, component names), so a typo never leaves half a project behind. |
| **Careful with git** | `git init` runs only for a folder that isn't already inside a git repository (if it is, forge names that repository), and never commits for you. Skip it with `--no-git`. |
| **Works offline** | All templates are built into the program. forge never downloads anything or sends anything anywhere. |
| **Safe names** | Project names can't contain `/` or start with `.`, so a project can't be written outside its folder. |
| **Conservative upgrades** | `forge upgrade` never downgrades and never touches commit SHAs, `@sha256:` digests, `:latest`, branches, or mismatched image suffixes. |

## What the generated projects do for safety

- `.gitignore` excludes `.env` files and secrets, plus WSL/Windows `:Zone.Identifier` files.
- Dockerfiles (and forge's own `ghcr.io/danieltso/forge` container image) run as a **non-root** user (`65534:65534` in the forge image), and the Go service shuts down cleanly on SIGTERM.
- CI workflows run with read-only repository permissions (`contents: read`).
- Dependabot keeps dependencies patched.
