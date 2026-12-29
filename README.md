# ndev-kit/.github

Files shared by the [ndev-kit](https://github.com/ndev-kit) packages.

| What | How a repo gets it |
|---|---|
| Issue and pull request templates, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` | Automatically, unless it has its own. One file in a repo's own `.github/ISSUE_TEMPLATE/` turns off all of the shared issue templates |
| Tests, lint, package build and workflow checks with jactionlint and zizmor (`test.yml`), daily tests (`scheduled.yml`) | By calling them, as below |

Dependabot and pre-commit configuration can't be shared, so each repo has its own.

## Using the workflows

`.github/workflows/test_and_deploy.yml`. PyPI's trusted publisher is tied to this file name, and publishing can't move to a shared workflow.

```yaml
name: tests

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions: {}

jobs:
  ci:
    uses: ndev-kit/.github/.github/workflows/test.yml@v1
    permissions:
      contents: read
      id-token: write # codecov OIDC
    with:
      package: ndevio
      python-versions: '["3.11", "3.12", "3.13"]'
      markers: not network

  deploy:
    needs: ci
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && startsWith(github.ref, 'refs/tags/v')
    permissions:
      id-token: write # PyPI trusted publishing
    steps:
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: Packages
          path: dist
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086 # v1.14.3
```

`.github/workflows/test_scheduled.yml`. Keep this file name too: the workflow uses it to stop GitHub from turning the schedule off.

```yaml
name: scheduled tests

on:
  schedule:
    - cron: "23 9 * * *"
  workflow_dispatch:
  pull_request:
    paths: [.github/workflows/test_scheduled.yml]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions: {}

jobs:
  ci:
    if: github.repository_owner == 'ndev-kit' || github.event_name == 'workflow_dispatch'
    uses: ndev-kit/.github/.github/workflows/scheduled.yml@v1
    permissions:
      contents: read
      actions: write # keep the schedule enabled
      issues: write # report failures
```

| Input | Default | |
|---|---|---|
| `package` | required | Import name, for coverage (`test.yml` only) |
| `python-versions` | 3.11 to 3.14 | JSON list for Linux; must include 3.13 (`test.yml` only) |
| `markers` | all tests | pytest `-m` expression |
| `napari` | `true` | `false` for a package whose tests need no Qt, display or napari |
| `macos` | `true` | `false` if the tests can't run on GitHub's Macs. Release tags never test macOS |

## Changing a workflow

Repos follow the `v1` tag, so merging here changes nothing for them. Point one repo's `uses:` at your branch to try a change, merge, then move the tag:

```bash
git tag -f v1 && git push -f origin v1
```

A change that needs edits in the calling repos gets a new tag, `v2`.
