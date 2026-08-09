# DJ Assistant

![PyPI version](https://img.shields.io/pypi/v/dj-assistant.svg)

DJ Tools for music analysis

* [GitHub](https://github.com/bjorn-kw/dj-assistant/) | [PyPI](https://pypi.org/project/dj-assistant/) | [Documentation](https://bjorn-kw.github.io/dj-assistant/)
* Created by Bjorn Kwok | GitHub [@bjorn-kw](https://github.com/bjorn-kw) | PyPI [@bjorn-kw](https://pypi.org/user/bjorn-kw/)
* MIT License

## Features

* TODO

## Documentation

Documentation is built with [Zensical](https://zensical.org/) and deployed to GitHub Pages.

* **Live site:** https://bjorn-kw.github.io/dj-assistant/
* **Preview locally:** `just docs-serve` (serves at http://localhost:8000)
* **Build:** `just docs-build`

API documentation is auto-generated from docstrings using [mkdocstrings](https://mkdocstrings.github.io/).

Docs deploy automatically on push to `main` after GitHub Pages is enabled. If
the generator did not enable it, review the visibility implications first:
[Pages sites can be public even when their repositories are private](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site),
and the feature may require a paid GitHub plan for private repositories. Then
go to Settings > Pages, set the source to **GitHub Actions**, and enable the
deployment workflow:

```bash
gh variable set DOCS_DEPLOYMENT_ENABLED \
    --repo bjorn-kw/dj-assistant \
    --body true
```

Until then, deployment stays paused and local preview and builds still work.

## Development

To set up for local development:

```bash
# Clone your fork
git clone git@github.com:your_username/dj-assistant.git
cd dj-assistant

# Install in editable mode with live updates
uv tool install --editable .
```

This installs the CLI globally but with live updates - any changes you make to the source code are immediately available when you run `dj_assistant`.

Run tests:

```bash
uv run pytest
```

Use the quality commands:

```bash
just fix             # apply Ruff formatting and safe lint fixes
just check           # verify formatting, linting, types, and Python 3.14 tests
just fix-and-check   # apply fixes, then verify
```

Use `just testall` to run tests on Python 3.12, 3.13, and 3.14. GitHub CI runs that test matrix on every push and pull request.

## Author

DJ Assistant was created in 2026 by Bjorn Kwok.

Built with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) and the [audreyfeldroy/cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage) project template.
