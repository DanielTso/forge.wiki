# Troubleshooting and FAQ

### `forge: command not found`
Go installs programs into `~/go/bin`. Add it to your PATH (`export PATH="$PATH:$HOME/go/bin"` in `~/.bashrc`), then open a new terminal.

### `Error: N file(s) already exist: … (use --force to overwrite)`
forge refused to overwrite your files, and nothing was written. Either pick a new project name or folder, remove or rename those files, or re-run with `--force` if you really want forge's versions.

### `Error: docs exists and is not a directory`
forge needs a folder there (here `docs/`, for `docs/README.md`), but your project has a file with that name, so forge stopped before writing anything. Rename or move that file, or pick another folder. `--force` doesn't help: forge never replaces a file with a folder.

### `Error: refusing to write through symlink or junction "…"`
A folder or file forge would write is a symbolic link, or on Windows a junction (`mklink /J`), so writing there could land outside your project. forge stopped before writing anything. Replace the link with a real folder or file, or pick another folder.

### `Error: README.md exists and is not a regular file`
forge writes a file at that path, but your project has a folder (or another special file) there, so forge stopped before writing anything, also with `--force`. Rename or move it.

### `invalid project name "…"`
Names must start with a letter and use only letters, digits, `.`, `_`, `-`. Rust projects can't use `.`. With `forge init` or `forge add`, the folder name is used by default; pass `--name` if the folder name isn't valid (e.g. `001`).

### `component "dockerfile" does not apply to project type "go-lib"`
Libraries and certain runtimes (`go-lib`, `gleam`, `zig`, `elixir`, `generic`) don't get a Dockerfile. If forge guessed the type wrong (e.g. a Go program without a `cmd/` folder), pass `--type go-cli`.

### `a project name is required`
You ran `forge new` without a name somewhere it can't ask questions (a script or a pipe). Give a name (`forge new my-app`) or force questions with `-i`.

### `make: command not found` (Windows)
Use WSL, or install make (e.g. `winget install GnuWin32.Make`), or run the underlying commands shown in the Makefile directly.

### Python: `No module named pytest`
Run `make install` first; it creates `.venv` and installs the dev tools there.

### `forge --version` shows no commit
Builds from `go install` include the version but not the commit. Release downloads show both, e.g. `forge v0.13.0 (b877ce6)`.

### Can I use forge on an existing project?
Yes: `forge doctor` audits what's missing or outdated, `forge init` fills the current folder (never overwriting), and `forge add` (or `forge add -i`) adds single pieces.

### Can I run forge without installing Go or Homebrew?
Yes: use Scoop on Windows, a `.deb`/`.rpm`/`.apk` package on Linux (see [Installation](Installation)), the official Docker image (`docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/work" -w /work ghcr.io/danieltso/forge ...`) or download a prebuilt binary from [Releases](https://github.com/DanielTso/forge/releases/latest).

### Does forge need internet?
No. The generated projects' tools (npm, pip, cargo, Docker) may download dependencies when you use them.
