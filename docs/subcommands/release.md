# `tamci release`

Calculate the next version (semver or calver) and create a tag/release
via git-cliff. Two release modes:

- **`direct`** (default): tag and release immediately.
- **`pr`**: open a release PR; on merge, create the tag and release.

Replaces `action-releaser` (which will be renamed to `action-release`).

## Flags

| Flag                | Default    | Description                                                         |
|---------------------|------------|---------------------------------------------------------------------|
| `--version-strategy`| `semver`   | `semver` \| `calver`.                                               |
| `--cliff-config`    | _(empty)_  | Path to custom `cliff.toml` (auto-detect if empty).                 |
| `--tag-prefix`      | _(empty)_  | Prefix for git tags (e.g. `v`).                                     |
| `--release-mode`    | `direct`   | `direct` \| `pr`.                                                   |
| `--draft`           | `false`    | Create release as draft.                                            |
| `--prerelease`      | `false`    | Mark release as prerelease.                                         |
| `--include-path`    | _(empty)_  | Globs to scope commits for monorepos, separated by spaces or newlines (e.g. `services/api/** libs/shared/**`). |
| `--dry-run`         | `false`    | Calculate version + changelog without creating tag/release.         |
| `--github-token`    | env        | Falls back to `GITHUB_TOKEN`.                                       |

With `semver`, the previous version is the highest tag without a pre-release
or build suffix: `v1.3.0-rc.1` and `v1.3.0+build.5` are ignored, both as the
base for the next version and as changelog boundaries. `--prerelease` only
marks the GitHub Release; the tag carries no suffix.

## Outputs

`version`, `changelog`, `tag`, `release-url`, `previous-version`,
`skipped`, `dry-run`, `release-mode`, `release-published`,
`release-pr-url`, `release-pr-number`, `pr-created`.

## Configuration file

A `.release.yml` (or `.release.yaml`) at the repo root can set defaults:

```yaml
version-strategy: semver
tag-prefix: v
release-mode: pr
draft: false
prerelease: false

# Monorepo: separate scopes
packages:
  - name: api
    path: services/api
    tag-pattern: api-v
  - name: worker
    path: services/worker
    tag-pattern: worker-v
```

CLI flags / `INPUT_*` env vars override the file.
