# Changelog

## v0.1.1 – 2026-12-15

- Refuses repositories named `techo5-*`: TECHO5 add-ons release through their own CI (the add-on catalog pins the release files).
- New input `changelog`: path of the changelog file, default `CHANGELOG.md`.
- The section heading may name the version with or without a leading `v` (`## v1.2.3 – date`, `## 1.2.3 (date)`).

## v0.1.0 – 2026-12-15

First release.

- Reusable workflow `release.yml`: creates the GitHub release for a pushed annotated `vX.Y.Z` tag from the matching `CHANGELOG.md` section. Leaves an existing release alone and fails when the tag is lightweight or the section is missing.
