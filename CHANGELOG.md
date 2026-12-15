# Changelog

## v0.1.0 – 2026-12-15

First release.

- Reusable workflow `release.yml`: creates the GitHub release for a pushed annotated `vX.Y.Z` tag from the matching `CHANGELOG.md` section. Leaves an existing release alone and fails when the tag is lightweight or the section is missing.
