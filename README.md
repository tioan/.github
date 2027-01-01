# .github

Shared GitHub Actions workflows. Callers pin them to a commit SHA.

## release.yml

Reusable workflow that publishes the GitHub release for a pushed version tag, using the matching `CHANGELOG.md` section as the release notes. See the header of [`release.yml`](.github/workflows/release.yml) for the caller file.

Convention: annotated tags `vX.Y.Z`, and a `## vX.Y.Z – YYYY-MM-DD` heading per release in `CHANGELOG.md`, newest first.

## check.yml

Reusable workflow that runs a repository's checks on every push and pull request: `nix flake check -L` by default, or the command the caller names, on each runner the caller lists. See the header of [`check.yml`](.github/workflows/check.yml) for the caller file.
