# .github
Enterprise Knowledge Graph Foundation

## Shared release workflow

[`.github/workflows/release.yml`](.github/workflows/release.yml) releases a
repository automatically: after its CI passes on a push to the default branch,
that commit becomes the next **patch** version (highest `X.Y.Z` tag plus one),
with a tag and a GitHub release. Repositories opt in with a small caller
workflow; see the comment at the top of the file for the inputs.

- `version-file: cargo` also writes the version to `Cargo.toml`/`Cargo.lock` and
  dates `CHANGELOG.md`'s `## Unreleased`, in a GitHub-signed commit.
- Otherwise the release is the tag alone, which works under any branch rules.
- `publish-crates: true` publishes to crates.io with trusted publishing.
- `dispatch-workflow` runs the repository's own publish pipeline on the new tag.
