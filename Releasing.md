# Releasing

Releases are automated with [GoReleaser](https://goreleaser.com) and GitHub Actions.

1. Make sure `main` is green: `make check` locally, CI on GitHub.
2. In `CHANGELOG.md`, rename `## [Unreleased]` entries to `## [X.Y.Z] - YYYY-MM-DD`, keep an empty `[Unreleased]` heading, and update the compare links at the bottom.
3. Commit, then tag and push:

```sh
git commit -am "Prepare vX.Y.Z changelog"
git push origin main
git tag -a vX.Y.Z -m "forge vX.Y.Z"
git push origin vX.Y.Z
```

The **Release** workflow builds archives for Linux, macOS and Windows (amd64 and arm64) and `.deb`/`.rpm`/`.apk` packages for Linux, writes `checksums.txt`, publishes the GitHub release and the multi-arch Docker image, and commits the Homebrew cask (`Casks/forge.rb`) and Scoop manifest (`bucket/forge.json`) to `main` (so `git pull` before more work). `go install github.com/DanielTso/forge@vX.Y.Z` works as soon as the tag is pushed.

## Checking a release

```sh
go install github.com/DanielTso/forge@vX.Y.Z && forge --version     # forge vX.Y.Z
gh release download vX.Y.Z -p 'forge_X.Y.Z_linux_amd64.tar.gz' -p checksums.txt
sha256sum -c --ignore-missing checksums.txt
```

## Dry run

`make snapshot` builds the full set of archives and packages locally into `dist/` without publishing anything.

## Versioning

[Semantic Versioning](https://semver.org): bug fixes bump the patch (`0.1.2 → 0.1.3`); new features bump the minor; breaking changes to commands or flags bump the major (minor while below 1.0).
