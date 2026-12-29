# Contributing to ndev-kit

Thank you for your interest in contributing! This applies to every [ndev-kit](https://github.com/ndev-kit) package. If a repository has its own `CONTRIBUTING.md`, that one comes first.

Bug reports, ideas and questions are welcome as issues in the package's repository. For anything bigger than a small fix, please open an issue before you start, so we can agree on the approach.

## Set up

Fork and clone the repository, then install it with [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/<your-name>/<package>.git
cd <package>
uv sync -p 3.13
```

We don't commit a lockfile, because we want to test the versions a new user would get. To update yours to the newest versions, use `uv sync --upgrade`.

## Test

```bash
uv run pytest
```

Tests that open a napari viewer need a real display. In some packages, tests marked `network` download sample data. Leave them out with `uv run pytest -m "not network"`.

Please add a test for a bug you fix or a feature you add.

## Lint

[pre-commit.ci](https://pre-commit.ci) checks every pull request and pushes the fixes it can make to your branch, so `git pull` afterwards. To run the same checks yourself:

```bash
uvx prek run --all-files
```

To run them on every commit, use `uvx prek install` once.

If you change a workflow, check it with `uvx jactionlint --profile correctness` and `uvx zizmor .github`.

## Design

- **Everything works without the user interface.** Put the logic in plain functions and keep widgets as thin wrappers around them. Core modules don't import Qt or napari, except for type hints.
- **Import slow things late,** such as Qt and napari widgets, so that napari starts fast.
- **Settings are napari plugin preferences,** declared in `napari.yaml` under `contributions.configurations`.

## Using AI

This is an interim policy, until we write our own. We follow [napari's AI policy](https://napari.org/stable/developers/contributing/ai.html). In short: use any tools you like, but read, understand and test what you submit, talk to us yourself, not through a chatbot, and don't let an AI agent open pull requests for you.

There is one exception: a maintainer may have an AI agent open a pull request, if the pull request says so and a maintainer reviews it before it is merged.

## Pull requests

Say what the change does and why, and link the issue it closes. A screenshot helps for anything visible. CI tests Linux, Windows and usually macOS. If a macOS job is cancelled after 15 minutes without running, GitHub had no machine free and it isn't your change.
