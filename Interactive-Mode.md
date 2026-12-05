# Interactive Mode

forge can ask you questions instead of making you remember flags.

## When it asks

| You run | What happens |
|---|---|
| `forge new` or `forge init` in a terminal, with no project name and no value flags | Asks for **every** option |
| `forge new --guide` | Beginner goal-based wizard ("What are you building?") + file tour after creation |
| any `new` / `init` command with `-i` / `--interactive` | Asks only for what you **didn't** give as a flag |
| `forge add -i` / `--interactive` | Numbered multi-select picker over missing compatible components |
| any command with `-y` / `--yes` | Never asks; uses flags and defaults (use this in scripts) |
| input piped from a file or another program | Never asks unless you pass `-i` |

Behaviour-only flags like `--no-git`, `--force` and `--dry-run` don't stop it asking; flags that set values (`-t`, `-m`, `-d`, `-a`, `-l`, `--name`, `-o`) do. (`--guide` and `-y` are mutually exclusive.)

## The questions

1. **Project name**: letters, digits, `.`, `_`, `-`; must start with a letter. (`forge init` suggests the folder name.)
2. **Project type**: type the number or the name.
3. **Description**: one line; goes into the README, package metadata and code comments.
4. **Module path** (Go, Java, Kotlin and PHP types only), e.g. `github.com/you/my-app`.
5. **Author**: defaults to your `git config user.name`.
6. **License**: `MIT`, `Apache-2.0`, `BSD-3-Clause` or `none` (not case-sensitive).

Wrong answers are explained and asked again:

```console
Project name: 1bad
  invalid project name "1bad": must start with a letter and contain only letters, digits, '.', '_' or '-'
Project name: good-name
Choose [1]: 99
  enter a number between 1 and 22, or a type name
```

## Example: mix flags and questions

```sh
forge new my-api -t go-service -i
```

Asks only for the description, module path, author and license.
