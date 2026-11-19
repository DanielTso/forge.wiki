# Upgrading Projects

GitHub Actions publish new major versions regularly (`actions/checkout@v4`, `@v5`, … `@v7`). Old pins
keep working for a while, then start printing deprecation warnings, and eventually break. `forge upgrade`
moves an existing project's workflows to the versions forge's templates use today.

```console
$ forge upgrade --dry-run
Would update 2 action pin(s):
  .github/workflows/ci.yml:18  actions/checkout  v4 -> v7
  .github/workflows/ci.yml:19  actions/setup-python  v5 -> v7

Suggested: forge add dependabot

$ forge upgrade
Updated 2 action pin(s):
  ...
```

*(Real output from a project made by forge v0.1.2.)*

## What it changes, and what it never touches

| Changes | Leaves alone |
|---|---|
| The version after `@` on a `uses:` line, when it's an older major version (`@v4`, `@v5.0.1`) of an action forge's templates use | Everything else in the file: steps, comments, quotes, indentation |
| | Pins that are already as new or newer (it never downgrades) |
| | Pins to a commit SHA (`@0123abc…`) or a branch (`@main`) |
| | Actions forge's templates don't use, local actions (`./my-action`) |

It works on **any** project with `.github/workflows/`, whether or not forge made it. Run it twice and the
second run reports *up to date*.

## Tool versions

Some actions take a tool version in their `with:` block. `forge upgrade` treats them by how safe the update is:

| Setting | What upgrade does |
|---|---|
| `gleam-version` (erlef/setup-beam) | Updates it within the same major version (1.x), which Gleam keeps compatible |
| `otp-version` (erlef/setup-beam) | Reports the newer version only |
| `version` (mlugg/setup-zig) | Reports the newer version only: Zig's standard library changes every release |
| `java-version` (actions/setup-java) | Reports the newer version only |

```console
Newer versions available (not changed):
  .github/workflows/ci.yml:12  mlugg/setup-zig version 0.16.0 -> 0.17.1 is available; update it by hand (it can need code changes)
```

## Keeping current afterwards

If the project has no `.github/dependabot.yml`, `forge upgrade` suggests `forge add dependabot`. Dependabot then
opens a pull request whenever an action (or a dependency) has a new version, so you rarely need `forge upgrade`
again. Each forge release also updates its own templates, so `forge upgrade` with a newer forge brings newer pins.
