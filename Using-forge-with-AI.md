# Using forge with AI (vibe coding)

AI assistants write better code into a good structure. Without one, an AI invents a new layout every time, skips tests, and nothing catches it when a change breaks something. Starting with forge gives the AI:

- **A known layout** to follow, described in `docs/architecture.md`.
- **A working test to copy**, so new code comes with tests in the same style.
- **One command to check everything**, `make check`, which the AI can run after each change.
- **CI on GitHub** as a safety net for anything that slips through.

## Prompts you can paste into Claude Code

Replace the words in CAPITALS.

**Start a new project**

> Use forge to create a new python project called MY-APP with the description "WHAT IT DOES". Read docs/architecture.md, then build that feature inside src/, add tests in tests/ for every function you write, and run make check until it passes.

**Fix up an existing folder**

> In this folder, run `forge add --dry-run` with ci, gitignore, license, dependabot and docs, show me what it would create, then add the ones that don't already exist.

**Add a feature safely**

> Add FEATURE. Follow the existing layout, write tests next to the existing ones, and run make check. Don't change files outside the source and test folders unless you tell me why.

**Ship it**

> Run make check. If anything fails, fix it. Then update CHANGELOG.md under "Unreleased" with what we built, commit everything, and show me the command to push to GitHub.

## Tips

- **Keep `make check` green.** Ask the AI to run it after every change; it's the fastest way to catch a broken edit.
- **Let CI be the referee.** If CI fails on GitHub, paste the failing log into the chat and ask for a fix.
- **Read the Dependabot PRs.** Each one updates a single dependency; if CI passes on the PR, it's usually safe to merge.
- **Use `--dry-run`** whenever you're unsure what a forge command will do.
