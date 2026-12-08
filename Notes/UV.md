# UV

- `--no-workspace` if you want an independent project inside of an existing workspace
- `uv run` runs stuff in the current environment. `uvx` runs stuff in isolated environments.

## Environment Variables

uv has a huge number of [environment variables](https://docs.astral.sh/uv/reference/environment/).

I'm currently using these:

```conf
# "clone" is either hardlink or copy
# don't symlink! that makes venv's dependent on the cache!
UV_LINK_MODE=clone
# compile the bytecode of downloads and scripts to improve runtime performance
UV_COMPILE_BYTECODE=1
# never link against the system Python, always isolate the environment
UV_MANAGED_PYTHON=1
```

## Python Versions

When creating a project and virtual environment, uv will use the latest Python version available and link against it.
uv won't download the current system version by default and instead just link to it.
That means when creating a new virtual environment, you may accidentally drag in system packages.
To prevent this, either

- run `uv python download <version>`, then create the virtual environment
- specify `--managed-python` to force uv to download the version

> [!NOTE]
> This adds `python<version>` to `.local/bin`. `python` and `python3` are not affected.

## Creation Modes

| mode           | explanation                                                                                         |
| -------------- | --------------------------------------------------------------------------------------------------- |
| `--app`        | A simple app with a flat structure. Imports are done via `import filename` only.                    |
| `--no-package` | Same project layout as app. I don't know the use over `--app`, since all the files are identical.   |
| `--package`    | A full package with a `main` function in the `__init__.py`. Intended to host code and be run.       |
| `--lib`        | A bare Python package designed to host code and nothing else. Has a `py.typed` by default.          |
| `--bare`       | Basically nothing. Just a `pyproject.toml` with 3 lines. Don't use unless you know why you need it. |

The last mode decides what is used, e.g. `uv init --app --package` creates a package.

More recent versions need `--app --no-package` for an app layout.

## \_\_main\_\_.py

Using a package with a `__main__.py` works.
The initial run script wants the main function to be in the `__init__.py`, though changing it is easy.
Doing `from __main__ import main` in the `__init__.py` is not recommended.
Even Python will complain about this.

In the `pyproject.toml` edit the script to:

```toml
[project.scripts]
# project = project:main - main has to be in the __init__.py
project = project.__main__:main
```

This is the equivalent of `uv run -m project`.
