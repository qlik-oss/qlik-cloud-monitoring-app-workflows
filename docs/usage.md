# Usage

This repository publishes reusable GitHub Actions workflows for monitoring app repositories.

Consumer repositories should reference workflow files in this repository by tag. For example:

```yaml
uses: qlik-oss/qlik-cloud-monitoring-app-workflows/.github/workflows/comment_checklist_pr.yml@workflows-v1.0.0
```

## Common requirements

- The caller repository should contain `release.json` at the repository root.
- The caller repository should store `.qvf` files in `assets/`.
- The `unbuild_app` workflow writes generated output to `diff/` and pushes changes back to the checked out branch.
- Consumer repositories should enable Dependabot updates for `github-actions` so workflow tag bumps are proposed automatically.
- Both `comment_checklist_pr` and `unbuild_app` run a `changes` job that checks whether any file under `assets/**` or `diff/**` changed, and skip their main job when nothing did. Callers do not need their own `paths` filter for this. Watching `diff/**` as well means a PR whose net `assets/` change is zero (a file added and removed again) still regenerates `diff/` and updates its comments.

## Workflow: comment_checklist_pr

Posts a pull request checklist comment using the app name from `release.json`. It also posts a warning comment when a PR adds a new `.qvf` without modifying, deleting or renaming any existing one, which usually means a file was uploaded under the wrong name. The warning updates to resolved once fixed, and never fails the check.

### Caller example

```yaml
name: Comment on PR

on:
  pull_request:
    types: [opened, synchronize]
    branches: ["main"]

jobs:
  verify:
    uses: qlik-oss/qlik-cloud-monitoring-app-workflows/.github/workflows/comment_checklist_pr.yml@workflows-v1.0.0
```

### Notes

- This workflow is intended for pull request events.
- The caller job must run in a repository that has a `release.json` file with a `name` property.
- The reusable workflow skips runs triggered by `dependabot[bot]` and `renovate[bot]`.
- The `verify` job only runs when a file under `assets/**` or `diff/**` changed; the workflow's `changes` job checks this automatically.
- The new-qvf warning runs in its own job on every pull request, not gated by `changes`, so it can always update to resolved. It only creates a comment when there is something to warn about.
- The caller job needs `pull-requests: write` permission to post comments.

## Workflow: draft_release_on_main

Creates a draft GitHub release using the app name from `release.json`, all files in `assets/`, and any URLs listed in `release.json.externalAssets`.

### Caller example

```yaml
name: Build a draft release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: Release tag (for example `v1.0.0`)
        required: true
        type: string

jobs:
  create-release:
    permissions:
      contents: write
    uses: qlik-oss/qlik-cloud-monitoring-app-workflows/.github/workflows/draft_release_on_main.yml@workflows-v1.0.0
    with:
      tag: ${{ inputs.tag }}
```

### Notes

- The caller repository should ensure `assets/` exists.
- `release.json.externalAssets` is optional. If present, each URL is downloaded into `assets/` before the release is drafted.
- The caller job needs `contents: write` permission.

## Workflow: unbuild_app

Imports each `.qvf` file from `assets/`, unbuilds it into `diff/`, downloads image assets, and pushes any generated diff changes back to the source branch. Master measures, dimensions and variables are split into one file per item (`diff/<app>.qvf/measures/<Title>-<qId>.json`, and the same for `dimensions/` and `variables/`), so diffs stay small and stable. `config.yml` (qlik-cli's own build file) and `connections.yml` (data connections) are removed and never committed.

### Caller example

```yaml
name: Unbuild app

on:
  pull_request:
    types: [opened, synchronize]
    branches: ["main"]

jobs:
  unbuild:
    permissions:
      contents: write
    uses: qlik-oss/qlik-cloud-monitoring-app-workflows/.github/workflows/unbuild_app.yml@workflows-v1.0.0
    secrets:
      QLIK_CLOUD_MONITORING_OAUTH_SECRET: ${{ secrets.QLIK_CLOUD_MONITORING_OAUTH_SECRET }}
```

### Optional manual caller example

Use this only if you want a manual run and you know which branch should receive the generated `diff/` commit.

```yaml
name: Unbuild app manually

on:
  workflow_dispatch:
    inputs:
      checkout_ref:
        description: Branch to update with generated diff content
        required: true
        type: string

jobs:
  unbuild:
    permissions:
      contents: write
    uses: qlik-oss/qlik-cloud-monitoring-app-workflows/.github/workflows/unbuild_app.yml@workflows-v1.0.0
    with:
      checkout_ref: ${{ inputs.checkout_ref }}
    secrets:
      QLIK_CLOUD_MONITORING_OAUTH_SECRET: ${{ secrets.QLIK_CLOUD_MONITORING_OAUTH_SECRET }}
```

### Notes

- Required secret:
  - `QLIK_CLOUD_MONITORING_OAUTH_SECRET`
- Required repository/organization variables (`vars`, not secrets):
  - `QLIK_CLOUD_MONITORING_TENANT` (must be a full URL including `https://`, e.g. `https://example.us.qlikcloud.com`; a bare hostname makes the app import fail)
  - `QLIK_CLOUD_MONITORING_OAUTH_ID`
- The caller job needs `contents: write` permission because the workflow commits and pushes the generated `diff/` output.
- The `unbuild` job only runs when a file under `assets/**` or `diff/**` changed; the workflow's `changes` job checks this automatically, so the caller does not need its own `paths` filter.
- The workflow runs one unbuild per branch at a time (concurrency group `unbuild-app-<branch>`), so two pushes close together can't race to push `diff/`. A later run waits for the earlier one. Callers don't need their own `concurrency` setting. If a caller already sets one, it must use a different group name.

## Versioning

- Publish releases from this repository using tags.
- Pin consumer repositories to a released tag such as `workflows-v1.0.0`.
- Update consumers by releasing a new tag here and allowing Dependabot to open version bump pull requests in downstream repositories.