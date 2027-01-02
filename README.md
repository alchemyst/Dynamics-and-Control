# Dynamics and Control notebooks

The `tbcontrol` package collects functions useful for the kinds of problems encountered in undergraduate process control
textbooks. It is the distributable part of this larger collection of Jupyter notebooks for CPN321 (Process Dynamics) and
CPB421 (Process Control) at the University of Pretoria.

There is also a [Dynamics and Control YouTube channel](https://www.youtube.com/channel/UCOf3CPrYPMG4BrgkVPupPqA) with
videos related to the notebooks.

## Environment setup

The supported notebook environment is managed by [uv](https://docs.astral.sh/uv/), locked for Python 3.13 and newer,
and pinned to Python 3.13 through `.python-version`. The published `tbcontrol` library is intentionally less restrictive:
it supports Python 3.10 and newer, has no upper bounds on its runtime dependencies, and is tested separately across Python 3.10–3.14.

On macOS, install uv with Homebrew:

```shell
brew install uv
```

Other platforms can use the [official uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/).

A plain sync installs the notebook environment, JupyterLab, and notebook diff and merge tools:

```shell
uv sync --locked
uv run --locked jupyter lab
```

Use a separate environment for each narrower workflow so an exact sync preserves the interactive
environment and its Git drivers. The library job in CI resolves the package independently on each
supported Python version.

```shell
UV_PROJECT_ENVIRONMENT=.direnv/test uv run --locked --no-default-groups --group test pytest tests
UV_PROJECT_ENVIRONMENT=.direnv/notebook-test uv run --locked --no-default-groups --group notebook-test pytest -n 2 --verbose test_all_notebooks.py
```

- `default` adds JupyterLab and nbdime to `notebooks`.
- `notebooks` provides the Python kernel and the scientific, control, spreadsheet, and widget
  packages. Use `--no-default-groups --group notebooks` for a kernel with an editor-provided frontend.
- `test` adds pytest for the library suite. `notebook-test` includes both groups and adds nbclient,
  nbformat, and pytest-xdist for headless execution.
- `docs` provides Sphinx and nbsphinx for rendering the committed results. It needs Pandoc on
  `PATH`. The PDF build also needs XeLaTeX, latexmk, and the Sphinx LaTeX packages.

Use the same docs-only dependency selection as Read the Docs:

```shell
UV_PROJECT_ENVIRONMENT=.direnv/docs uv run --locked --only-group docs sphinx-build -M html . _build
```

Use `epub` or `latexpdf` in place of `html` for the other published formats.

### Direnv

The repository's `.envrc` uses `layout uv`. Install direnv, add its shell hook, and install the
[uv layout from the direnv wiki](https://github.com/direnv/direnv/wiki/Python#uv), then run:

```shell
direnv allow
```

Configure editors and notebook clients to use `.venv/bin/python`.

## Notebook hygiene

This repository commits notebook output on purpose — nbviewer and Read the Docs both serve the
stored results, and `conf.py` sets `nbsphinx_execute = 'never'`. Tools that strip output, such as a
default `nbstripout` setup, are therefore the wrong thing to install here.

What does get normalised is metadata. Editors and Jupyter clients write their own kernel labels and
ipywidgets state into notebooks, which otherwise shows up as noise in every diff. A git *clean*
filter handles this on the way into the index, so the working tree is never modified and editors are
left to do as they please. `tools/nbclean.py` drops `anaconda-cloud` and `widgets`, and settles
`kernelspec.display_name` on `Python 3`. Cell output is not touched.

Alongside it, [nbdime](https://nbdime.readthedocs.io/) provides readable notebook diffs and merges.

`.gitattributes` is committed, but the drivers it names are defined in `.git/config` and are **not**
cloned. Run this once per checkout, or the attributes silently do nothing:

```shell
make setup-git
```

Two consequences worth knowing. Metadata that the filter removes lives only in your working copy, so
a `git checkout` or `git stash` round-trip drops it — that is the intent, but it means the file on
disk is not always what you last saved. And because git compares the *filtered* content, a notebook
whose only change is stripped metadata correctly shows up as unmodified.

## Dependency review

Review notebook source before running it. Notebook CI executes code from the checkout on a
hosted runner with read-only repository permissions and without persisted checkout credentials.
Sphinx renders stored output without launching kernels, but it still processes notebook content
and executes the repository's Sphinx configuration. Build unfamiliar changes in a disposable
environment without secrets or write access to other projects, and keep JupyterLab bound to
localhost for local use. If you only use bundled extensions, you can pass
`--LabApp.extension_manager=readonly` to JupyterLab.

Dependabot opens monthly dependency updates. When reviewing a lockfile change, run
`uv audit --locked` with a version of uv that supports audit, and cross-check recent upstream
advisories. New advisories can reach individual projects before the audit database. The lock
contains separate security floors for the repository tooling. JupyterLab and nbdime bring in
nbconvert through jupyter-server, and Sphinx brings it in through nbsphinx. The headless notebook
test environment uses nbclient directly.

The Python 3.10 library environment currently resolves Pillow 12.3.0, which is in the affected
range for an ImageMath crash. Pillow 13.1.0 contains the fix and requires Python 3.11 or
newer. The repository notebook lock uses the fixed release.
[Advisory and fix](https://github.com/advisories/GHSA-rr9w-vmjp-9cg9).

## Notebook and documentation links

- [Notebook table of contents](https://nbviewer.org/github/alchemyst/Dynamics-and-Control/blob/master/TOC.ipynb)
- [Repository on GitHub](https://github.com/alchemyst/Dynamics-and-Control)
- [Published documentation](https://dynamics-and-control.readthedocs.io/)

[![Tests](https://github.com/alchemyst/Dynamics-and-Control/actions/workflows/test.yml/badge.svg)](https://github.com/alchemyst/Dynamics-and-Control/actions/workflows/test.yml)
[![Documentation Status](https://readthedocs.org/projects/dynamics-and-control/badge/?version=latest)](https://dynamics-and-control.readthedocs.io/en/latest/?badge=latest)
