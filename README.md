# ndev-kit/.github

Files shared by the [ndev-kit](https://github.com/ndev-kit) packages.

| What | How a repo gets it |
|---|---|
| Issue and pull request templates, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` | Automatically, unless it has its own. One file in a repo's own `.github/ISSUE_TEMPLATE/` turns off all of the shared issue templates |
| The workflows | By calling them, as below |

Dependabot and pre-commit configuration can't be shared, so each repo has its own.

## Workflows

| Workflow | What it does |
|---|---|
| `lint_workflows.yml` | Checks the repo's workflows with jactionlint and zizmor. Skipped on release tags |
| `test.yml` | Runs the tests on Linux, Windows and macOS. Release tags skip macOS, because a release can't wait for a runner |
| `build.yml` | Builds the package and checks it |
| `typing.yml` | Checks types with [pyrefly](https://pyrefly.org), in repos that turn it on. Skipped on release tags |
| **`ci.yml`** | All of the above |
| **`cron.yml`** | `test.yml` and `typing.yml` with napari pre-releases, and an issue when one fails |
| `self_check.yml` | Checks this repo only |

Each repo has three files of its own, which call the two in bold.

`.github/workflows/ci.yml`:

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions: {}

jobs:
  ci:
    uses: ndev-kit/.github/.github/workflows/ci.yml@v1 # zizmor: ignore[unpinned-uses]
    permissions:
      contents: read
      id-token: write # codecov OIDC
    with:
      package: ndevio
      python-versions: '["3.11", "3.12", "3.13"]'
      markers: not network
```

`.github/workflows/release.yml`. Publishing stays in each repo, because PyPI's trusted publishing doesn't support shared workflows. PyPI knows this file by name, so add `release.yml` as a trusted publisher there before the first release with it.

```yaml
name: release

on:
  push:
    tags: ["v*"]

permissions: {}

jobs:
  ci:
    uses: ndev-kit/.github/.github/workflows/ci.yml@v1 # zizmor: ignore[unpinned-uses]
    permissions:
      contents: read
      id-token: write # codecov OIDC
    with:
      package: ndevio
      python-versions: '["3.11", "3.12", "3.13"]'
      markers: not network

  publish:
    needs: ci
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      id-token: write # PyPI trusted publishing
    steps:
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: Packages
          path: dist
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086 # v1.14.3
```

`.github/workflows/cron.yml`. Keep this name: the workflow uses it to stop GitHub from turning the schedule off.

```yaml
name: cron

on:
  schedule:
    - cron: "23 9 * * *"
  workflow_dispatch:
  pull_request:
    paths: [.github/workflows/cron.yml]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions: {}

jobs:
  cron:
    if: github.repository_owner == 'ndev-kit' || github.event_name == 'workflow_dispatch'
    uses: ndev-kit/.github/.github/workflows/cron.yml@v1 # zizmor: ignore[unpinned-uses]
    permissions:
      contents: read
      id-token: write # asked for by the shared test workflow
      actions: write # keep the schedule enabled
      issues: write # report failures
    with:
      package: ndevio
```

| Input | Default | |
|---|---|---|
| `package` | required | Import name, for coverage |
| `python-versions` | 3.11 to 3.14 | JSON list for Linux; must include 3.13 (`ci.yml` only) |
| `markers` | all tests | pytest `-m` expression |
| `napari` | `true` | `false` for a package whose tests need no Qt, display or napari |
| `macos` | `true` | `false` if the tests can't run on GitHub's Macs |
| `lowest-direct` | `false` | `true` to also test the oldest versions `pyproject.toml` allows, on the first of `python-versions` (`ci.yml` only). Every requirement needs a minimum first, in the dev group too |
| `typing` | `false` | `true` to check types. Needs `pyrefly` in the dev group and a `[tool.pyrefly]` table in `pyproject.toml` |

## pre-commit.ci

[pre-commit.ci](https://pre-commit.ci) runs each repo's pre-commit hooks on pull requests and pushes the fixes. It is a GitHub app, so it has no workflow file here. It has to be installed once, by an owner of the organization:

1. Open [github.com/apps/pre-commit-ci](https://github.com/apps/pre-commit-ci) and choose **Install** (or **Configure**, if it is installed already).
2. Choose **ndev-kit**, then **All repositories**, or pick the ones that use it. A new repo has to be added here if you pick them.
3. Push to a pull request. A check named `pre-commit.ci - pr` should appear. Results are also on [results.pre-commit.ci](https://results.pre-commit.ci).

Each repo's `.pre-commit-config.yaml` needs only this, so that hook updates arrive every three months instead of every week:

```yaml
ci:
  autoupdate_schedule: quarterly
```

On a pull request, comment `pre-commit.ci run` to run it again. After it pushes a fix, `git pull` before you continue.

## Changing a workflow

Repos follow the `v1` tag, so merging here changes nothing for them. Point one repo's `uses:` at your branch to try a change, merge, then move the tag:

```bash
git fetch origin && git tag -f v1 origin/main && git push -f origin v1
```

A change that needs edits in the calling repos gets a new tag, `v2`.
