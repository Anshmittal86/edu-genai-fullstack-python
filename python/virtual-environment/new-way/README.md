# UV - Python Package & Project Manager

UV is a very fast tool to install packages and manage Python projects. It is written in Rust. You can use it in place of `pip`, `venv`, `pyenv` and more.

---

## 1. Installation

```bash
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Using pip
pip install uv
```

After installing, check it:

```bash
uv --version
```

If you see a version number, uv is installed and ready to use.

---

## 2. Start a New Project

```bash
uv init my-project
cd my-project
```

This makes these files for you:

- `pyproject.toml` — project details and list of packages
- `main.py` — a sample Python file
- `.python-version` — the Python version for this project
- `README.md` — an empty readme
- `.gitignore` — `.venv` is already added here

To start a project in the current folder:

```bash
uv init
```

---

## 3. Creating a Virtual Environment

```bash
# Create a virtual environment (makes the .venv folder)
uv venv

# Create with a specific Python version
uv venv --python 3.12
```

Same work as `python -m venv .venv`, just faster. If that Python version is not on your computer, uv downloads it.

---

## 4. Activating the Virtual Environment

```bash
# Windows (PowerShell)
.venv\Scripts\activate

# Windows (CMD)
.venv\Scripts\activate.bat

# macOS / Linux
source .venv/bin/activate
```

With uv, activation is optional. You need it only if you want to type normal `python` / `pip` commands in the terminal.

---

## 5. Installing Packages

```bash
# Add a package to the project (updates pyproject.toml + installs it)
uv add requests

# Add many packages together
uv add flask fastapi uvicorn

# Add a dev package
uv add --dev pytest

# Install all packages from pyproject.toml
uv sync

# Remove a package
uv remove requests
```

- `uv add` does 3 things in one go: installs the package, adds it to `pyproject.toml`, and updates `uv.lock`.
- `uv.lock` saves the exact version of every package (also the packages they need). So every machine gets the same setup.
- `uv sync` is the uv way of doing `pip install -r requirements.txt`.

---

## 6. Running Python Files

```bash
# Run a Python file with uv (it uses the project's venv by itself)
uv run main.py

# Run with arguments
uv run app.py --port 8000

# Run a module
uv run -m pytest
```

> `uv run` makes the venv and installs packages by itself if needed. No need to activate anything.

---

## 7. Managing Python Versions

```bash
# See available Python versions
uv python list

# Install a specific Python version
uv python install 3.12

# Install many versions together
uv python install 3.10 3.11 3.12

# Fix a Python version for the project
uv python pin 3.12

# Use a specific version while making a venv
uv venv --python 3.11
```

`uv python pin` writes the version in `.python-version`, so everyone in the project uses the same Python.

---

## 8. Deactivating the Virtual Environment

```bash
deactivate
```

Same on every OS. Just type `deactivate` in the terminal where the venv is active.

---

## Quick Reference

| Task                     | Command                    |
| ------------------------ | -------------------------- |
| Install uv               | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Start project            | `uv init`                  |
| Create venv              | `uv venv`                  |
| Activate venv            | `source .venv/bin/activate` |
| Add package              | `uv add <package>`         |
| Remove package           | `uv remove <package>`      |
| Install all packages     | `uv sync`                  |
| Run a file               | `uv run <file.py>`         |
| Install Python version   | `uv python install 3.12`   |
| Fix Python version       | `uv python pin 3.12`       |
| Deactivate venv          | `deactivate`               |

> See [../README.md](../README.md) to understand what a virtual environment is, and how uv is different from the old `pip` + `venv` way.
