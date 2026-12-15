# .github

Shared GitHub Actions workflows.

## release.yml

Reusable workflow that publishes the GitHub release for a pushed version tag, using the matching `CHANGELOG.md` section as the release notes. See the header of [`release.yml`](.github/workflows/release.yml) for the caller file.

Convention: annotated tags `vX.Y.Z`, and a `## vX.Y.Z – YYYY-MM-DD` heading per release in `CHANGELOG.md`, newest first.

Callers pin the workflow to a commit SHA.
