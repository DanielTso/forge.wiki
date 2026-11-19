# Troubleshooting and FAQ

### `forge: command not found`
Go installs programs into `~/go/bin`. Add it to your PATH (`export PATH="$PATH:$HOME/go/bin"` in `~/.bashrc`), then open a new terminal.

### `Error: N file(s) already exist: … (use --force to overwrite)`
forge refused to overwrite your files, and nothing was written. Either pick a new project name or folder, remove or rename those files, or re-run with `--force` if you really want forge's versions.

### `invalid project name "…"`
Names must start with a letter and use only letters, digits, `.`, `_`, `-`. Rust projects can't use `.`. With `forge init` or `forge add`, the folder name is used by default; pass `--name` if the folder name isn't valid (e.g. `001`).

### `component "dockerfile" does not apply to project type "go-lib"`
Libraries aren't run on their own, so they don't get a Dockerfile. If forge guessed the type wrong (e.g. a Go program without a `cmd/` folder), pass `--type go-cli`.

### `a project name is required`
You ran `forge new` without a name somewhere it can't ask questions (a script or a pipe). Give a name (`forge new my-app`) or force questions with `-i`.

### `make: command not found` (Windows)
Use WSL, or install make (e.g. `winget install GnuWin32.Make`), or run the underlying commands shown in the Makefile directly.

### Python: `No module named pytest`
Run `make install` first; it creates `.venv` and installs the dev tools there.

### `forge --version` shows no commit
Builds from `go install` include the version but not the commit. Release downloads show both, e.g. `forge 0.1.3 (b877ce6)`.

### Can I use forge on an existing project?
Yes: `forge init` fills the current folder (never overwriting), and `forge add` adds single pieces.

### Does forge need internet?
No. The generated projects' tools (npm, pip, cargo, Docker) may download dependencies when you use them.
